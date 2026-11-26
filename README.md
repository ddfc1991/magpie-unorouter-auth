# magpie-unorouter-auth

UnoRouter provider plugin for Magpie. UnoRouter is OpenAI-compatible — the loader
just hands the OpenAI SDK a baseURL + apiKey, no SSE translation.

## Models (236 free, from UnoRouter /models catalog)

All `*:free` models cost nothing. Includes chat (`gpt-oss-120b:free`,
`claude-sonnet-5-5:free`, `gemini-3-flash:free`, `glm-5.4:free`,
`sensenova-6.8-flash-lite:free`, …), image (`flux-2-dev:free`,
`agnes-image-2.5-flash:free`, …), embedding (`text-embedding-3-large:free`,
`voyage-4:free`, `bge-large-en-v1.5:free`, …) and audio (`whisper:free`, …).

Counts: 158 text · 36 image · 38 embedding · 4 audio.

## Install

```sh
magpie n github:ddfc1991/magpie-unorouter-auth
```

Then sign in to **UnoRouter** (provider card → sign in → paste your API key).

## Sign-in

The provider takes a UnoRouter **API key** from
[unorouter.com → Tokens](https://unorouter.com/en/tokens) (created after signup).
Requests are sent with `Authorization: Bearer <key>` to
`https://api.unorouter.com/v1`.

No secrets are stored in this repo.
