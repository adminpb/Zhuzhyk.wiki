# 🐝 Жужик / Zhuzhyk

Персональний багатомовний AI-компаньйон для Android TV — із власним голосом, характером і живою 3D-анімацією.

A personalized, bilingual AI companion for Android TV, with its own voice, personality, and expressive 3D animation.

![Жужик](https://raw.githubusercontent.com/adminpb/Zhuzhyk/main/docs/assets/zhuzhyk-logo.png)

## Можливості / Features

- Голосова розмова українською, англійською, німецькою та польською / Voice chat in Ukrainian, English, German, and Polish.
- Потоковий ElevenLabs TTS, Google TTS як резерв і точна синхронізація губ / ElevenLabs streaming, Google TTS fallback, precise lip sync.
- Whisper STT та розпізнавання знайомих голосів / Whisper speech recognition and speaker identification.
- Контекстна пам'ять, емоції, витівки, погода, календар і будильник / Conversation memory, emotions, antics, weather, calendar, and alarm.
- Android TV-клієнт із WebView та Three.js; бекенд FastAPI у Docker / Android TV client with WebView and Three.js; FastAPI backend in Docker.

## Технології / Stack

| Сфера / Area | Технології / Technologies |
|---|---|
| TV | Android TV 9+, Kotlin, WebView |
| Графіка / Graphics | Three.js, WebGL, matcap |
| Backend | Python, FastAPI, Pydantic |
| AI та голос / AI & voice | Anthropic Claude, ElevenLabs, faster-whisper |
| Транспорт / Transport | REST, WebSocket |
| Розгортання / Deployment | Docker Compose, GitHub Actions, GitHub Releases |

## Сторінки Wiki / Wiki pages

- [Встановлення / Installation](Installation)
- [Архітектура / Architecture](Architecture)
- [API та протокол / API and protocol](API)
- [Налагодження / Troubleshooting](Troubleshooting)

## Початок роботи / Quick start

1. Скопіюйте .env.example у .env і додайте власні ключі / Copy .env.example to .env and add your own keys.
2. Запустіть сервіси / Start services: docker compose up -d --build.
3. Зберіть TV-клієнт / Build the TV client: cd android && ./gradlew assembleDebug.

Не комітьте .env, ключі, голосові відбитки чи приватні дані. / Never commit .env, API keys, voice prints, or private data.

**Релізи / Releases:** [GitHub Releases](https://github.com/adminpb/Zhuzhyk/releases) · [README](https://github.com/adminpb/Zhuzhyk#readme) · [GitHub Pages](https://adminpb.github.io/Zhuzhyk/)

© 2026 Volodymyr Havryliuk
