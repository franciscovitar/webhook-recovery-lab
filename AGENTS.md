# Webhook Recovery Lab

Public portfolio demo of a webhook gateway: signed ingress, deduplication, bounded retries and audited replay. TypeScript, Fastify, React/Vite and PostgreSQL. Node.js 24. The interface is in Spanish; code and docs are in English.

## Verify

```bash
npm ci
npm run typecheck && npm run lint && npm run format:check && npm run build
npm run test:unit
node --test showcase/model.test.mjs
```

Integration tests need two PostgreSQL databases and the `TEST_DATABASE_URL` and `TEST_RECEIVER_DATABASE_URL` variables; `.github/workflows/ci.yml` shows the full setup. Never point them at a real database. If you did not run them, say so.

## Where things are

- `src/core/`: domain rules (signature, inbox, delivery, guest session). `src/db/`: PostgreSQL. `migrations/`: schema.
- `src/http/`: API. `src/worker/`: delivery and retries. `src/receiver/`: internal receiver. `src/bin/`: entry points.
- `web/`: React console. `showcase/`: separate in-browser model, not connected to the API.
- `docs/DECISIONS.md`: design decisions and their reasons.

## Rules

- This repository is public. Synthetic data only; no secrets, private links or personal data.
- Delivery is at-least-once with an idempotent receiver. Do not describe it as exactly-once.
- Migrations are additive. Do not edit one that was already applied.
- Do not claim a check, deployment or measurement that was not run.
- Deploying to Render or changing Neon requires the owner's approval.
