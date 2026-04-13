# Safari tested selectors

These selectors were validated in the real local Safari session during Codex-oriented testing.
Re-check them if the site UI changes.

## Selectors

- New chat button: `[data-testid="create-new-chat-button"]`
- Model picker: `[data-testid="model-switcher-dropdown-button"]`
- Composer plus button: `[data-testid="composer-plus-btn"]`
- Hidden file input for uploads: `#upload-files`
- Active editable composer: `div[contenteditable="true"][aria-label="ChatGPT와 채팅"]`
- Send button when composer has content: `[data-testid="send-button"]`
- Latest user and assistant turns: `[data-message-author-role="user"]`, `[data-message-author-role="assistant"]`

## Validated behaviors

1. Safari real-session access can reach ChatGPT without the isolated-browser bot-detection block.
2. UTF-8 Korean prompt text can be injected safely from disk.
3. `#upload-files` can be triggered and completed through macOS UI interaction.
4. Send success can be validated by user-turn count increase and newest user-turn text.
5. Response capture can be done from the latest assistant turn only.
6. For this user's default lane, prompt send should wait until `Thinking` plus `헤비 모드` are actually confirmed in the live UI.
7. Long responses should prefer same-thread continuation before a fresh-thread reset.
