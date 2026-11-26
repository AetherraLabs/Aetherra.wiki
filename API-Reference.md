# API Reference

The [Hub](https://github.com/AetherraLabs/Aetherra/wiki/Hub) is the HTTP integration boundary. The default local Hub is on port 3001; configuration can change it. This table identifies common routes, not every request schema or authorization requirement.

| Method and path | Purpose |
| --- | --- |
| `GET /health` | Basic health observation |
| `GET /api/hub/readiness` | Hub readiness |
| `GET /api/kernel/readiness` | Kernel readiness |
| `GET /api/ai/status` | Engine/provider readiness |
| `POST /api/ai/ask` | JSON generation request through the Engine |
| `POST /api/ai/stream` | Server-sent generation events |
| `GET /api/lyrixa/status` | Persona service status |
| `GET /api/consciousness/state` | Owned observer state |
| `GET /api/runtime-ui/status` | Runtime UI contract status |
| `GET /api/runtime-ui/bootstrap` | Observatory first-load projection |
| `GET /api/runtime-ui/subsystems/consciousness` | Bounded continuity and observer projection |

After [First Launch](https://github.com/AetherraLabs/Aetherra/wiki/First-Launch), a read-only probe is:

```powershell
Invoke-RestMethod http://127.0.0.1:3001/api/hub/readiness
```

Require JSON and inspect readiness fields. HTTP 200 alone does not establish dependency readiness; unknown paths may return the SPA's HTML. Blocked, degraded, disabled and unavailable states have different meanings.

## Authentication and failure semantics

The supervised profile enables chat token requirements. AI requests use the configured `AETHERRA_AI_API_TOKEN`, with the control token as the implementation's fallback configuration. Supported token headers include bearer authorization and Aetherra token headers; the runbook uses `X-Aetherra-Token`. Privileged control operations use the separate control authorization policy and remain subject to Guardian and Security.

When configured, a control token is required for every caller. Production without a configured control token is rejected. Do not rely on the non-production loopback fallback as an authentication plan, put tokens in URLs, or disable policy to obtain a response.

AI admission rejects expired requests before dispatch and rechecks deadlines after potentially blocking admission work. Missing or invalid authentication and missing server token configuration have distinct responses. Follow the actual route contract rather than assuming all errors share a status code.

The full-launcher compatibility server has bounded concurrency. A competing request can receive `503 hub_busy` with `Retry-After: 1`; retry advice does not prove a mutation is safe to replay. Preserve uncertain outcomes and use the documented idempotency/receipt contract.

The separate Lyrixa bridge is not the verified personal-continuity route. The Observatory's read-only endpoints do not grant checkpoint save, stop or privileged execution authority.

## Source references

- [Hub API contract](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_HUB_API_REFERENCE.md)
- [Chat contract](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_CHAT_SYSTEM.md)
- [Personal continuity](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/PERSONAL_CONTINUITY.md)
- [AI request handler](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/aetherra_hub/blueprints/ai_ask.py)
- [Control authentication](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/aetherra_hub/services/control_auth.py)
- [Runtime UI routes](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/aetherra_hub/blueprints/runtime_ui.py)
