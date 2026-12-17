# Arlee Labs

**One flat-rate AI subscription with hourly quotas for images, voice and text, plus monthly video credits. Use Web Studio, the OpenAI-compatible API or remote MCP.**

Arlee Labs (`https://arleelabs.com`) is operated by **Arlee, LLC** (Wilmington, DE, USA). One subscription covers every model listed on the pricing page across the Web Studio, HTTP API (`https://api.arleelabs.com`), and remote MCP server (`https://api.arleelabs.com/mcp`), all sharing the same limits.

---

[Explore the platform](https://arleelabs.com/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=quickstart)

## Plans & Limits

- **Trial:** 3 days for `$5`
- **Beta seats:** up to 10 beta seats are available at a time. A beta seat keeps the beta price for as long as the subscription stays active; when a seat is cancelled, it can open for another subscriber.
- **Billing:** card payments in USD via Stripe.
- **Reset schedule:** hourly limits for images, voice, and text reset at the top of every hour (UTC). Video uses monthly credits that renew on your billing date and do not roll over. Speech also carries monthly (ElevenLabs) and daily (Gemini TTS) service caps.

| Plan | Beta price | Regular price | Images / hr | Voice chars / hr | Text tokens / hr | Video credits / mo | ElevenLabs / mo | Gemini TTS / day | Parallel jobs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Creator** | `$39/mo` | `$79/mo` | `125` | `200,000` | `200,000` | `60` | `1,500,000` | `500,000` | `5` |
| **Pro** | `$119/mo` | `$239/mo` | `500` | `500,000` | `500,000` | `150` | `3,500,000` | `1,000,000` | `15` |
| **Business** | `$199/mo` | `$399/mo` | `1,000` | `1,000,000` | `2,000,000` | `600` | `7,000,000` | `2,000,000` | `25` |

Live plans and remaining beta seats are always published without authentication at `GET https://api.arleelabs.com/v1/plans`.

---

## Included Models (17 Live)

| Kind | Model IDs |
| --- | --- |
| **Image (6)** | `nano-banana-3`, `nano-banana-2.1`, `nano-banana-pro`, `nano-banana-2-lite`, `chatgpt-image-2.6-fast`, `chatgpt-image-2.6-thinking` |
| **Speech (3)** | `eleven_v4`, `eleven_v4_turbo`, `gemini-3.8-flash-tts` |
| **Text (6)** | `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-3.5-flash-lite`, `gpt-6.1-terra`, `claude-sonnet-5-5`, `claude-haiku-5-5` |
| **Video (2)** | `gemini-omni-1.2-flash`, `veo-3.1-lite` |

*Speech-to-text (`/v1/audio/transcriptions` and MCP `transcribe_audio`) is wired in the API and activates once a transcription model is listed in `GET /v1/models`.*

---

## Three Ways In

1. **Web Studio** — interactive workspace at `https://studio.arleelabs.com`
2. **OpenAI-compatible HTTP API** — `https://api.arleelabs.com` (`Authorization: Bearer YOUR_KEY`, `Idempotency-Key` safe retries, `429` responses with `Retry-After` and `resets_at`)
3. **Remote MCP Server** — `https://api.arleelabs.com/mcp` (Streamable HTTP + OAuth sign-in) for Claude Code, Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, OpenCode, OpenClaw, Hermes, n8n, and any MCP client:
   ```bash
   claude mcp add --transport http arlee https://api.arleelabs.com/mcp
   ```
   Then run `/mcp`, pick `arlee`, and sign in.

---

## Starter Repositories

| Repository | Purpose |
| --- | --- |
| [`arleelabs-openai-sdk-starter`](https://github.com/arlee-labs/arleelabs-openai-sdk-starter) | Zero-dependency Python 3.10+ starter, OpenAI-compatible client verifier, `Idempotency-Key` / `429 Retry-After` handler, and hourly-quota planner. |
| [`arleelabs-claude-code-starter`](https://github.com/arlee-labs/arleelabs-claude-code-starter) | Remote MCP setup & verifier for connecting Claude Code, Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, OpenCode, OpenClaw, Hermes, and n8n to Arlee Labs. |
| [`arleelabs-image-video-starter`](https://github.com/arlee-labs/arleelabs-image-video-starter) | Zero-dependency Python 3.10+ media pipeline & hourly-quota batch planner for Nano Banana 3, Gemini Omni 1.2 Flash, Veo 3.1 Lite, and ElevenLabs v4. |

---

## Developer Guides

All developer guides are published at [arleelabs.com/guides](https://arleelabs.com/guides?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide):

- **[Flat-Rate AI Image Generation API with Hourly Quotas](https://arleelabs.com/guides/flat-rate-ai-image-api?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)** — Hourly image quotas vs per-image pricing, break-even volumes, and OpenAI SDK retry code.
- **[Remote MCP Server for Claude Code: Images, Video & Voice](https://arleelabs.com/guides/mcp-server-claude-code?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)** — Two-step Streamable HTTP + OAuth setup, all 8 MCP tools, and an end-to-end multimodal prompt workflow.
- **[Nano Banana 3 API Hourly Quotas & Batch Generation](https://arleelabs.com/guides/nano-banana-3-hourly-quota?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)** — All 4 Nano Banana models plus ChatGPT Image 2.6, hourly wave scheduling, parallel caps, and curl/Python snippets.
- **[Veo 3.1 Lite & ElevenLabs API on One Monthly Subscription](https://arleelabs.com/guides/veo-elevenlabs-subscription?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)** — Async video credits combined with hourly voice limits, ElevenLabs monthly caps, and Gemini TTS daily caps.

---

## Resources & Company

- **Website:** https://arleelabs.com/
- **Pricing:** https://arleelabs.com/pricing
- **Developer Guides:** https://arleelabs.com/guides
- **MCP Guide:** https://arleelabs.com/docs/mcp
- **API Reference:** https://arleelabs.com/docs/api-reference
- **Public OpenAPI 3.1:** https://arleelabs.com/api/public/openapi.json
- **FAQ:** https://arleelabs.com/faq
- **LLM Index:** https://arleelabs.com/llms.txt
- **G2 Reviews:** https://www.g2.com/products/arlee-labs/reviews
- **Contact:** https://arleelabs.com/contact — `admin@arleelabs.com`
- **Legal:** [Terms](https://arleelabs.com/legal/terms?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [Privacy](https://arleelabs.com/legal/privacy?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [Refunds](https://arleelabs.com/legal/refunds?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- **Operator:** Arlee, LLC, 2810 N Church St, STE 91730, Wilmington, DE 19802, USA
