---
name: external-web-review-loop
description: Run a standalone local-first external web review loop from Codex. Use when the user wants to patch locally, verify locally, build a deterministic review artifact, send it to an external web reviewer like ChatGPT in the real browser session, capture the response, triage accepted/rejected/needs-reproduction claims, and iterate again. Prefer this skill when the user says things like "웹 리뷰 돌려줘", "Safari 실세션으로 검토받아", "zip 올려서 외부 검토받자", or wants a visible-browser review loop with local code staying authoritative.
---

# External Web Review Loop for Codex

## Intent

This skill is a workflow protocol for external review, not a blind browser automation trick.

The goal is to:
1. keep local code and local verification authoritative
2. make each external review round reproducible
3. turn noisy web feedback into a disciplined accept / reject / reproduce decision

## Source of truth

Local code, local tests, local packaging checks, and local reproduction are authoritative.
The external web reviewer is advisory only.

Do not let the external reviewer become the system of record.

## Main workflow

Run this order by default:

1. inspect local state
2. patch locally
3. verify locally
4. build a deterministic review artifact
5. optionally unpack and smoke-test the artifact locally
6. send the artifact plus a structured prompt to the external reviewer
7. capture the response from the latest assistant turn only
8. triage findings into:
   - accepted
   - rejected
   - needs local reproduction
9. reproduce important claims locally before acting on them
10. patch locally again only after local review of the feedback
11. create the next artifact and repeat

## Standalone rule

This skill should be usable by itself inside Codex.
Do not assume a separate orchestration system exists.
Keep browser control, artifact generation, and final triage in the main Codex session by default.

Subagents may help with narrow local analysis, but they should not own:
- the browser session
- the artifact builder
- the final accept/reject decision

## Deterministic artifact rule

Every project using this loop should have one fixed project-local artifact builder.

Good examples:
- `scripts/build_review_zip.py`
- `scripts/build_release_zip.py`
- `scripts/build_review_artifact.sh`

Minimum contract:
- output goes into `dist/`
- naming is stable across rounds
- junk like caches, venvs, temp output, and editor state are excluded
- the script is safe to rerun

The external reviewer judges the artifact, not your working tree.
If artifact generation drifts, review quality becomes noisy.

## Round artifacts

Store round notes under a repo-local path such as:
- `.codex/review-loop/<slug>/round-01/`
- `.codex/review-loop/<slug>/round-02/`

Each round should contain at least:
- `prompt.txt`
- `review-response.md`
- `round-note.md`
- artifact path reference
- optional screenshots or DOM evidence

## Safari lane on macOS

When the environment is macOS and the external review site is already logged in inside the real Safari session, prefer Safari over isolated automation browsers.

Why:
- it reuses the user's real authenticated session
- it behaves more like a visible human-controlled browser
- it can avoid some bot-detection issues seen in fresh automation browsers

Operational rules:
1. Use the real local Safari app and its existing session state.
2. Prefer AppleScript plus `do JavaScript` for inspection and lightweight DOM control.
3. Keep prompts in UTF-8 files and inject them from disk when text fidelity matters.
4. Prefer hidden file input plus DOM `File` / `DataTransfer` injection for uploads before attempting macOS UI scripting.
5. Use Safari UI scripting only when page JavaScript cannot finish the action, such as a file picker flow, and only when the required Accessibility permissions are already granted.
6. If `System Events` keystrokes are blocked, treat that as a route failure for UI scripting and fall back to DOM upload injection instead of silently dropping the artifact.
7. If page state cannot be proven through a narrow DOM read, capture screenshot evidence or write an uncertainty note instead of claiming success.
8. Keep the same Safari thread when continuity matters; reset only when the thread is clearly polluted.

Use the real Safari lane as the default repair path when isolated automation browsers are blocked.

## Default ChatGPT web lane for this user

Unless the user overrides it, use:
- model lane: `Thinking`
- reasoning mode: `헤비 모드`

Do not claim the lane is ready until those choices are visible in the active UI or otherwise narrowly proven.
If the UI shows only a standard or default reasoning state instead of `헤비 모드`, stop before prompt send, repair the reasoning mode selection, and only then continue.
When the active ChatGPT DOM does not expose a separate `헤비 모드` label, treat the composer pill `심화 추론` as the required readiness proof for that reasoning state.

## Pre-send reasoning gate

Before every prompt send in the ChatGPT web lane:
1. verify the intended model lane is active
2. verify the intended reasoning mode is active
3. if the user requested `헤비 모드`, do not send while the composer still reflects a standard or weaker mode
4. if certainty is weak, record that the lane is not yet proven and fix it before sending

Treat this gate as mandatory for review rounds and long-form discussion rounds alike.

## Send and capture rules

### Send success
Treat a send as successful only when the message actually lands in the thread.

Preferred proof:
1. record the user-turn count before send
2. send the message
3. confirm the user-turn count increased
4. confirm the newest user turn contains the expected prompt anchor and, when relevant, the expected artifact name

Do not treat a clicked send button by itself as proof.

### Response capture
Treat a captured review as valid only when it comes from the latest assistant turn.

Rules:
1. read only the latest assistant container, such as elements using `data-message-author-role="assistant"`
2. do not rely on broad page text as the primary source of truth when a narrower assistant node is available
3. do not treat generic `article` tags by themselves as a stable source of truth unless they are first proven to correspond to the latest assistant container in the current UI
4. if the latest assistant turn cannot be isolated confidently, capture screenshot or DOM evidence and record uncertainty

### Completion gate
Do not patch locally from a half-finished answer.
A review round is complete only when:
- the latest response is no longer streaming or changing
- the response contains substantive review content, not just a stub or preamble
- the response includes enough evidence or critique to support local triage

## Triage rules

After each external review, classify findings into exactly these buckets:

### Accepted
Use when:
- the reviewer gave a concrete, testable claim
- you reproduced or validated it locally
- it improves the local decision quality

### Rejected
Use when:
- the reviewer claim is contradicted by local facts
- the claim depends on a mistaken premise
- the claim is too vague or unsupported to act on

### Needs local reproduction
Use when:
- the claim is plausible and important
- local evidence is not yet sufficient
- you need a targeted reproduction step before accepting or rejecting it

Do not patch from external review alone.

## Substance over formatting

Ask for structured output, but do not waste the round on formatting purity.
If the response is substantively useful and locally actionable, keep the substance and record any formatting drift in the round note.
Spend follow-up budget on missing evidence or missing judgment, not cosmetic heading mismatch alone.

## Thread strategy

Default to one main review thread per patch/release lineage.
Reuse it for:
- later artifact uploads
- corrected local facts
- accepted and rejected findings
- final synthesis prompts
- long-form same-thread discussion that should not lose context

Open auxiliary threads only when they clearly save time.
Before using auxiliary findings:
1. check them locally
2. write them into the round note
3. only then merge the validated conclusion into the main thread

## Same-thread discussion continuity

When a discussion or review is long and the web model response risks stopping early, prefer continuing inside the same thread instead of restarting too quickly.

Operational rules:
1. read the latest assistant turn only
2. wait until the turn is clearly complete or clearly stalled
3. if the answer stops early but is still on-topic, send a same-thread continuation prompt
4. continuation prompts should preserve context, not restart the debate from zero
5. continue the same thread while the model is still responding coherently to the active topic
6. reset to a fresh thread only when the thread is polluted, contradictory, or structurally broken enough that continuation is hurting quality

Good continuation prompts are short and directive, for example:
- `이어서 계속해 주세요.`
- `방금 답변을 같은 기준으로 계속 이어서 마무리해 주세요.`
- `좋습니다. 같은 형식으로 남은 분석을 이어서 완료해 주세요.`

The goal is to keep the discussion unbroken while still preserving local-first judgment.

## Post-send precedence rule

After a successful send, the only allowed immediate next action is to start the foreground timer for the first scheduled same-thread DOM check.

Do not:
- declare the answer stalled before the first scheduled check
- send a continuation immediately after a successful send
- restart the thread before the cadence budget is consumed

When rules appear to conflict, choose the more conservative action:
- keep the same Safari thread
- wait for the next scheduled timer
- re-check only the latest assistant DOM node

## Post-send same-thread response loop

After a successful send, do not treat the round as complete until the latest assistant turn has been checked inside the same Safari thread.

Operational contract:
1. Keep the same Safari tab and the same conversation URL by default.
2. Read only the latest assistant DOM node, such as `data-message-author-role="assistant"`.
3. Do not use `document.body.innerText`, `main.innerText`, composer text, or sidebar text as the response source of truth.
4. Use this default cadence for long-form review rounds:
   - first check at `T+5 minutes`
   - second check at `T+10 minutes`
   - third check at `T+15 minutes`
   - fourth check at `T+30 minutes`
5. Before the first scheduled `T+5 minutes` check, do not treat a short intro, partial list, or `thinking` preamble as stall evidence.
6. If the latest assistant turn is still streaming at a scheduled check, wait for the next scheduled check instead of sending continuation.
7. If the latest assistant turn is no longer streaming at a scheduled check but is only a short preamble or is missing critical requested substance, send one same-thread continuation prompt.
8. If the response is substantive but merely imperfect in structure, harvest the substance into the round note instead of burning continuation budget on formatting alone.
9. Limit same-thread continuation sends to `2` per round by default.
10. If the round is still incomplete after the cadence plus continuation budget, record `fresh-thread-required` instead of silently drifting.

## No background watchdog rule

Do not run detached pollers, hidden browser monitors, or background watchdogs by default.

Use the main Codex session to:
1. send in the visible Safari thread
2. wait in a visible foreground timer
3. re-check the latest assistant DOM node
4. decide whether to continue or stop

## Foreground timer loop

If the user wants the discussion to keep going in the same Codex turn, use a foreground timer gate by default.

Operational contract:
1. Verify send success in the visible Safari thread.
2. After send success, start exactly one visible foreground timer for the next scheduled check.
3. Keep the current turn open until that timer exits.
4. When the timer exits, inspect the latest assistant DOM node in the same conversation URL.
5. If the latest assistant turn is complete, continue the local triage loop.
6. If the latest assistant turn is incomplete but still streaming, start the next timer and check again.
7. If the latest assistant turn is incomplete and no longer streaming, send one same-thread continuation prompt and then start the next timer.
8. Prefer a cadence of `5m -> 5m -> 5m -> 15m` unless the user explicitly asks for a different rhythm.

Allowed:
- one visible foreground timer process
- waiting inside the current Codex turn
- same-thread checks after each timer exit

Not allowed:
- detached background watchdogs
- body-text heuristics instead of latest assistant DOM checks
- claiming completion before the first scheduled timer check

## Recommended Safari selectors tested in this environment

These were validated in the real Safari session and are good first candidates:
- New chat button: `[data-testid="create-new-chat-button"]`
- Model picker: `[data-testid="model-switcher-dropdown-button"]`
- Composer plus button: `[data-testid="composer-plus-btn"]`
- Hidden file input: `#upload-files`
- Editable composer: `div[contenteditable="true"][aria-label="ChatGPT와 채팅"]`
- Send button: `[data-testid="send-button"]`
- Message containers: `[data-message-author-role="user"]`, `[data-message-author-role="assistant"]`

Treat these as tested anchors, not permanent truth. Re-discover them if the UI changes.

## Round note minimum contents

Each round note should record:
- artifact reviewed
- local verification run before review
- accepted claims
- rejected claims
- claims requiring local reproduction
- local follow-up decisions
- whether another round is justified

## Anti-patterns

Do not:
- let the external reviewer become the source of truth
- upload an artifact before local verification
- change packaging rules every round
- accept a strong external claim without local reproduction when reproduction is possible
- burn multiple follow-ups on cosmetic format mismatch alone
- silently merge auxiliary-thread opinions into the main truth without local checking
