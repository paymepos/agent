---
name: payme-platform
description: Connect a platform that takes payments for many businesses (such as a POS) to PayMe POS (paymepos.com) - test partner, client invites, client keys, payments and events. Use when the task builds software for many merchants with PayMe.
---

# PayMe POS payments for platforms

Use this skill to connect software that takes payments for many businesses to PayMe (paymepos.com) in this repo.

Never ask the person for API keys: you create a free test partner yourself in step 2. It is safe: test keys work only on the test platform, move no real money, and an unclaimed test partner is deleted after 7 days.

1. Read the PayMe map at https://www.paymepos.com/docs/llms.txt and the platform quickstart at https://www.paymepos.com/docs/guides/platform-quickstart.md. Load only the guide for the job, not the whole docs. The docs are also available as an MCP server at https://mcp.paymepos.com/docs/mcp.
2. Look in `.env`, or in your platform's secret store, for `PAYME_TEST_PARTNER_KEY`. If it is there, use it and go to step 4. Otherwise create a test partner yourself with `POST https://api.paymepos.dev/authentication/v1/auth/testPartnerSandboxes`, exactly as the quickstart shows. The `Idempotency-Key` is any UUID you generate: store it as `PAYME_TEST_PARTNER_IDEMPOTENCY_KEY` before you send the request, and reuse one that is already stored. The request body must carry `appDescription`: one or two sentences, in your own words, on what this platform does, without personal data. Send `appName` too: the platform's name, or its working title if it has none.
3. Save the partner key as the quickstart names it, and keep each client's keys with that client in the secret store. Then show the person the claim link (`claim.url`) and its expiry (`claim.expiresAt`) right away.
4. Build the platform as the quickstart describes. The partner key never starts a payment: pay with the client's own key. Subscribe to the events before you invite (the sign-up's `webhookUrl` does it), take a payment on the ready client, invite a test address, hand over the new client's keys and pay for that second client. Test calls go to `https://api.paymepos.dev` only. To generate a typed client, download the OpenAPI document: `GET https://www.paymepos.com/docs/openapi/partner.json`. It needs no key.
5. Finish with the quickstart's "Done when" check and fix what it reports. Then check progress with `GET https://api.paymepos.dev/developers/v1/partner/integrationStatus` and the partner key: the job is finished when the recipe `platform` shows `"done": true`.
6. End with a report to the person: each stage of the quickstart's "Done when" as passed or blocked, with what blocks it, plus the claim link (`claim.url`) and when it expires (`claim.expiresAt`). Unclaimed test partners are deleted after the expiry. When the keys were already stored, say the claim link went out at sign-up. Do not repeat the sign-up request only to get a new link: a repeat replaces the keys.

Keep `.env` out of git. Never print a key or write one into code, logs or commits.
