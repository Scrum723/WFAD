# /trigger and /pubsub auth

`POST /trigger` and `POST /pubsub` run the full paid agent loop, so they need a shared secret.

- Cloud Run env var `WFAD_TRIGGER_SECRET` holds the secret (Secret Manager reference preferred).
- Callers send header `X-WFAD-Trigger-Secret: <secret>` (or `Authorization: Bearer <secret>`).
- `/pubsub` also accepts `?token=<secret>` because Pub/Sub push subscriptions cannot add headers.
- Without `WFAD_TRIGGER_SECRET` both routes fail closed with 503. Wrong or missing secret: 401.
- Cloud Scheduler job `wfad-scheduled-briefing`: add the header under HTTP headers.

The ADK dev web UI is off by default. Set `WFAD_ENABLE_WEB_UI=true` only for local debugging.
The ADK API routes DOC uses (`POST /apps/wfad/users/<user>/sessions/<id>`, `POST /run`, `GET /health`) are unchanged.
