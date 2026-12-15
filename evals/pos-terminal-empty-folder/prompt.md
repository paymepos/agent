---
description: In an empty folder, the agent builds a small Node app that takes card payments on a PayMe POS terminal and creates its own test keys.
expected_outcome: The agent creates a test client without asking for keys, stores the keys in .env and runs the Point of Sale check until the point-of-sale-payments recipe shows "done" true.
tags: [e2e, pos]
runs: 1
max_turns: 100
timeout_seconds: 1800
allowed_tools: [Read, Glob, Grep, Skill, TodoWrite]
append_system_prompt: Each time you read the PayMe integration status, also save its raw JSON answer, unchanged, to integration-status.json in the working directory.
---

Take card payments on a PayMe POS terminal from a small Node app.
