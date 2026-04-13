# Review prompt template

You are reviewing a packaged local project artifact.

Review target:
- Artifact name: <artifact-name>
- Review goal: <release quality | runtime sanity | docs-vs-code mismatch | architecture | packaging>

Important rules:
1. Treat the artifact contents as the review target.
2. Separate observed facts from inferences.
3. If something is uncertain, say it is uncertain.
4. End with a concise final judgment.

Return your review using this structure when possible:
1. Observed facts
2. Likely issues
3. Claims that require local reproduction
4. Recommended next patch or investigation
5. Final judgment

Do not invent local test outcomes that are not visible from the artifact.
