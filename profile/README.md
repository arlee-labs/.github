# Arlee Labs — Unified Multi-Protocol AI API (`api.arleelabs.com`)

**Arlee Labs** ([arleelabs.com](https://arleelabs.com)) provides unified programmatic access to **138 live models** across text, reasoning, multimodal, image, video, and speech — including **Claude 5.5**, **GPT 6.1 Sol**, **Gemini 3.8 Flash**, **Nano Banana 2 (`gemini-3.1-flash-image`)**, **Nano Banana 3 (`gemini-nano-banana-3`)**, **Lancelot Video (`lancelot-video`)**, and **ElevenLabs v4 (`eleven_v4`)** — through one API key (`ARLEE_API_KEY`) and one prepaid USD balance.

Customers pay by card in USD. Arlee Labs is operated by **Arlee, LLC**, a Delaware limited liability company (`2810 N Church St, STE 91730, Wilmington, DE 19802, USA`).

---

## Supported Wire Contracts

| Protocol / Capability | Method & Endpoint | Auth Header / Base URL Rule |
|---|---|---|
| **Live Model Discovery** | `GET https://api.arleelabs.com/v1/models` | `Authorization: Bearer $ARLEE_API_KEY` (key-scoped availability) |
| **OpenAI Chat Completions** | `POST https://api.arleelabs.com/v1/chat/completions` | `Authorization: Bearer $ARLEE_API_KEY` (`base_url="https://api.arleelabs.com/v1"`) |
| **OpenAI Responses API** | `POST https://api.arleelabs.com/v1/responses` | `Authorization: Bearer $ARLEE_API_KEY` (`base_url="https://api.arleelabs.com/v1"`) |
| **Anthropic Messages API** | `POST https://api.arleelabs.com/v1/messages` | `x-api-key: $ARLEE_API_KEY` (`ANTHROPIC_BASE_URL="https://api.arleelabs.com"`, omit `/v1`) |
| **Google GenerateContent API** | `POST https://api.arleelabs.com/v1beta/models/{model}:generateContent` | `x-goog-api-key: $ARLEE_API_KEY` |
| **Image Generation** | `POST https://api.arleelabs.com/v1/images/generations` | `Authorization: Bearer $ARLEE_API_KEY` |
| **Video Generation** | `POST https://api.arleelabs.com/v1/videos/generations` | `Authorization: Bearer $ARLEE_API_KEY` (async job polling via `GET /v1/videos/generations/{id}`) |
| **Text-to-Speech (TTS)** | `POST https://api.arleelabs.com/v1/audio/speech` | `Authorization: Bearer $ARLEE_API_KEY` |
| **Account Balance** | `GET https://api.arleelabs.com/api/client/balance` | `Authorization: Bearer $ARLEE_API_KEY` |

---

## Highlighted Live Models & Published USD Rates (138 Total)

| Model | Exact Model ID | Modality | Published Arlee Labs Rate (USD) |
|---|---|---|---|
| **Claude 5.5 Sonnet** | `claude-sonnet-5-5` | Text & Coding | `$0.60` input / `$3.00` output per 1M tokens (`POST /v1/messages`) |
| **Claude 5.5 Opus** | `claude-opus-5-5` | Text & Architecture | `$1.20` input / `$6.00` output per 1M tokens (`POST /v1/messages`) |
| **GPT 6.1 Sol** | `gpt-6.1-sol` | Text & Reasoning | `$0.60` input / `$3.00` output per 1M tokens (`POST /v1/chat/completions`, `/v1/responses`) |
| **Gemini 3.8 Flash** | `gemini-3.8-flash` | Text & Multimodal | `$0.225` input / `$1.125` output per 1M tokens |
| **Nano Banana 3** | `gemini-nano-banana-3` | Image | `$0.01008` (`1K`) · `$0.01512` (`2K`) · `$0.0339` (`4K`) · `$0.10206` (`8K`) per image |
| **Nano Banana 2** | `gemini-3.1-flash-image` | Image | `$0.0201` (`1K`) · `$0.0303` (`2K`) · `$0.0453` (`4K`) per image |
| **Lancelot Video** | `lancelot-video` | Video + Native Audio | `$0.01` promo / `$0.02` post-promo per 10s 720p clip |
| **ElevenLabs v4** | `eleven_v4` | Speech / TTS | `$0.03` per 1,000 characters |

---

## Official Starter Repositories

All starter repositories ship with zero-dependency Python 3.10+ stdlib offline verifiers (`0` network calls), zero hardcoded secrets, and MIT licenses (`Copyright (c) 2026 Arlee, LLC`).

| Repository | Focus & Wire Contract | Highlighted Models | Primary Arlee Labs Docs |
|---|---|---|---|
| `arleelabs-openai-sdk-starter` | OpenAI SDK & HTTPS client setup (`GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/responses`, `GET /api/client/balance`, `Decimal` cost math, `429 Retry-After` backoff) | `gpt-6.1-sol`, `gemini-3.8-flash`, `claude-sonnet-5-5`, `eleven_v4` | [API Reference](https://arleelabs.com/docs/api-reference) · [OpenAI Pricing](https://arleelabs.com/compare/openai-api-pricing) |
| `arleelabs-claude-code-starter` | Claude Code CLI setup (`ANTHROPIC_BASE_URL=https://api.arleelabs.com`, `.claude/settings.json` template, `POST /v1/messages`, trailing `/v1` guard) | `claude-sonnet-5-5`, `claude-opus-5-5` | [Claude Pricing](https://arleelabs.com/compare/claude-api-pricing) · [Model Catalog](https://arleelabs.com/models) |
| `arleelabs-image-video-starter` | Image & async video generation payloads (`POST /v1/images/generations`, `POST /v1/videos/generations`, `--dry-run`, exact `Decimal` cost estimator) | `gemini-nano-banana-3`, `gemini-3.1-flash-image`, `lancelot-video` | [Nano Banana API](https://arleelabs.com/nano-banana-api) · [Nano Banana Pricing](https://arleelabs.com/compare/nano-banana-pricing) |

---

## Documentation, Pricing & Machine-Readable Contracts

- **Website:** [arleelabs.com](https://arleelabs.com)
- **Live Model Catalog (138 models):** [arleelabs.com/models](https://arleelabs.com/models)
- **Pricing Comparisons Hub:** [arleelabs.com/compare](https://arleelabs.com/compare) ([OpenAI](https://arleelabs.com/compare/openai-api-pricing) · [Gemini](https://arleelabs.com/compare/gemini-api-pricing) · [Claude](https://arleelabs.com/compare/claude-api-pricing) · [Grok](https://arleelabs.com/compare/grok-api-pricing) · [ElevenLabs](https://arleelabs.com/compare/elevenlabs-api-pricing) · [Nano Banana](https://arleelabs.com/compare/nano-banana-pricing) · [GPT Image](https://arleelabs.com/compare/gpt-image-pricing) · [Grok Image](https://arleelabs.com/compare/grok-image-pricing))
- **OpenRouter Comparison:** [arleelabs.com/openrouter-alternative](https://arleelabs.com/openrouter-alternative)
- **Interactive API Reference:** [arleelabs.com/docs/api-reference](https://arleelabs.com/docs/api-reference)
- **LLM Summary (`llms.txt`):** [arleelabs.com/llms.txt](https://arleelabs.com/llms.txt)
- **Public OpenAPI Contract:** [arleelabs.com/api/public/openapi.json](https://arleelabs.com/api/public/openapi.json)
- **FAQ & Contact:** [arleelabs.com/faq](https://arleelabs.com/faq) · [arleelabs.com/contact](https://arleelabs.com/contact) · `admin@arleelabs.com`
- **Client Portal:** [app.arleelabs.com](https://app.arleelabs.com)
- **Legal:** [Terms of Service](https://arleelabs.com/legal/terms) · [Privacy Policy](https://arleelabs.com/legal/privacy) · [Refund Policy](https://arleelabs.com/legal/refunds)
