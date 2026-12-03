# AGENTS.md: rules for building TanyaKedai

Read this file and `docs/system-design.md` before every task. The design doc is the source of truth for pages, routes, tables, guardrails and security. If a request conflicts with it, say so before writing code.

## What we are building

TanyaKedai: an AI helper for a small Malaysian online seller (Syed Alif). Customers open a link from his WhatsApp Business greeting message and chat with an assistant that answers only from his shop info and collects orders. He manages orders, shop info, promos and settings in a dashboard. Faiz (developer) creates single-use invite codes on an admin page.

Built for ILMUcode: Jom Bina Hackathon. Deadline 8 Dec 2026, 11:59am.

## Stack (do not add other dependencies without asking)

- Next.js (App Router) + TypeScript, `strict: true`
- Tailwind CSS v4
- Zod for every request body and every AI JSON output
- `@supabase/supabase-js` (server only, service role key)
- Vitest for tests
- Hosted on Vercel, functions pinned to `sin1` via `vercel.json`
- Next.js 16 renamed `middleware.ts` to `proxy.ts`. Use whichever this project's Next.js version expects.

## Hard rules

1. **Secrets:** only in environment variables. Never prefix a secret with `NEXT_PUBLIC_`. Never commit `.env*` files. Keep `.env.example` with names only.
2. **Server only:** `lib/ai`, `lib/db` and `lib/security` start with `import 'server-only'`. Never import them from a client component.
3. **Validation:** every API route parses its body with Zod. On failure, return `{ error: "<short Malay message>" }` with status 400. Never echo stack traces.
4. **ILMU API:** OpenAI-compatible `POST ${ILMU_BASE_URL}/chat/completions` with `Authorization: Bearer ${ILMU_API_KEY}`.
   - Models come from `ILMU_CHAT_MODEL` (default `ilmu-mini-v3.3`) and `ILMU_PROMO_MODEL` (default `ilmu-v3.1`).
   - Chat calls send `reasoning_effort: "none"` (fall back to `"minimal"` if rejected), `max_tokens: 300`, `response_format` with the chat `json_schema`, and the header `X-ILMU-No-Capture: true`.
   - Use a 12 second timeout. Retry once on timeout or 5xx only.
   - On 429 `rate_limit.exceeded`, wait `Retry-After` (max 2 s) once. On 429 `billing.token_quota_exhausted`, use demo answers.
   - Never log prompts, customer messages with phone numbers, or keys.
5. **AI grounding:** the assistant answers only from the shop info, sold-out list and sales accounts. Any `RM` amount or `%` in a reply that is not in the shop info is replaced with a safe handoff line.
6. **Data minimisation:** orders store only customer name, phone, items and time. Never ask customers for IC, bank or card numbers. IPs are stored only as salted SHA-256 hashes.
7. **Language:** user-facing copy in Bahasa Melayu, sentence case, short. Code, comments and commit messages in English.
8. **Scope:** change only the files the task needs. At the end, list the files you changed and how to test them.
9. **Commits:** one small commit per working step, e.g. `feat(chat): add /api/chat with guardrails`.

## Design tokens (iOS-style frosted glass)

| Token | Value |
| --- | --- |
| Page background | `#EEF5F0`, with three blurred colour blobs behind content: pandan `#7FD3A0`, kunyit `#F7C46B`, sky `#9FD4E8` |
| Text | ink `#12261F`; muted `#3E554C` (passes 4.5:1 on the glass) |
| Primary action | pandan `#157A4C` with white text; tint `rgba(21,122,76,.12)` with `#0F5C39` text |
| New / attention | kunyit `#FCE7BF` background, `#5B3A06` text, border `#F2A33A` |
| Destructive | `#B3261E` |
| Glass (light) | `background: rgba(255,255,255,.58)`, `backdrop-filter: blur(22px) saturate(180%)`, `1px` white border at 75%, inset top highlight |
| Glass (solid, for text) | `background: rgba(255,255,255,.84)`, `blur(26px)` |
| Customer bubble | `rgba(21,122,76,.94)`, white text, radius `20 20 6 20` |
| AI bubble | solid glass, radius `20 20 20 6` |
| Radius | cards 22 px, pills and buttons fully rounded |
| Fonts | body `-apple-system, BlinkMacSystemFont, "SF Pro Text", Inter, system-ui`; headings `ui-rounded, "SF Pro Rounded", Nunito, sans-serif`, weight 800 |
| Touch targets | at least 44 px tall |
| Accessibility | real `<button>`, `<a>`, `<label>`; visible focus rings; `@media (prefers-reduced-transparency: reduce)` swaps glass for solid white; `prefers-reduced-motion` respected |

Body text always sits on the solid glass, never on the light glass, so it stays readable outdoors.
