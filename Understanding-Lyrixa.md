# Understanding Lyrixa

Lyrixa is Aetherra's user-facing persona and interface layer, not a separate intelligence. She provides identity, guidance, conversational interaction and bounded awareness summaries.

## Responsibilities and limits

Lyrixa can communicate readiness and degraded capabilities, and provide conservative suggestions. Guardian owns approval, Security owns enforcement, Memory owns persistence and Kernel owns runtime scheduling. Lyrixa does not inherit those authorities merely by describing them.

The Lyrixa foundation includes identity and fallback contracts. The current React Runtime Observatory is a separate rendering surface; legacy GUI and future presentation capabilities should not be treated as complete.

The documented Lyrixa status endpoint is `GET /api/lyrixa/status`. Use the system contract for transport and configuration details.

## Authoritative references

- [Lyrixa system contract](https://github.com/AetherraLabs/Aetherra/blob/main/docs/AETHERRA_LYRIXA_SYSTEM.md)
- [Project identity](https://github.com/AetherraLabs/Aetherra/blob/main/docs/WHO_IS_AETHERRA.md)
- [Chat system contract](https://github.com/AetherraLabs/Aetherra/blob/main/docs/AETHERRA_CHAT_SYSTEM.md)
