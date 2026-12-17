# API і протокол / API Protocol

The full source of truth is the [API Contract in the main repository](https://github.com/adminpb/Zhuzhyk/blob/main/docs/api-contract.md).

## Authentication

REST requests use:

```text
Authorization: Bearer <ZHUZHYK_TOKEN>
```

WebSocket connections use `?token=<ZHUZHYK_TOKEN>`.

## Core endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/api/config` | Public client configuration |
| POST | `/api/chat` | Text chat |
| POST | `/api/stt` | Speech-to-text |
| POST | `/api/speak` | ElevenLabs streaming speech |
| GET | `/api/session/{id}` | Session data |
| GET | `/api/usage` | Service usage |
| GET/POST | `/api/alarm` | Alarm state and control |
| GET | `/api/weather` | Weather state |
| GET | `/api/time` | Synchronized home time |
| GET | `/api/voices` | Known speaker profiles |
| GET | `/api/update` | Update information |
| WS | `/ws` | Real-time events |

## Compatibility

`LUMPI_TOKEN` is temporarily accepted as an alias. New deployments should use
`ZHUZHYK_TOKEN`.
