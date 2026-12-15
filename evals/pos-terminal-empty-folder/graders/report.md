---
type: llm
---
PASS if the final reply says the agent created its own PayMe test keys (a test client on the test platform) and that the integration status shows the point-of-sale-payments recipe as done ("done": true).
FAIL if the reply asks the person for an API key, a PayMe account or a sign-up, if it says the recipe is not done or a stage is blocked, or if it does not mention the integration status at all.
