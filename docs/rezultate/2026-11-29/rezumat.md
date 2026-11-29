# Results, 2026-11-29 (the live site, first deploy)

Where: **https://ametist-demo.pages.dev**, deployed with `npm run deploy` (deployment `b4ef6f8e`), with the real Turnstile site key and `MAIL_MODE=mailtrap`. Tested from this Mac. This replaces `../2026-11-26/` for Lighthouse.

## Lighthouse 13.6.0 (Chrome headless, first visit, so the age gate is open)

| Page | Device | Performance | Accessibility | Best practices | SEO | LCP | CLS |
|---|---|---|---|---|---|---|---|
| `/` | mobile | 100 | 100 | 100 | 66 | 940 ms | 0.041 |
| `/` | desktop | 100 | 100 | 100 | 66 | 260 ms | 0.003 |
| `/poker` | mobile | 100 | 100 | 100 | 66 | 841 ms | 0.004 |
| `/poker` | desktop | 100 | 100 | 100 | 66 | 242 ms | 0.004 |
| `/en/venue` | mobile | 100 | 100 | 100 | 66 | 923 ms | 0.009 |
| `/en/venue` | desktop | 100 | 100 | 100 | 66 | 257 ms | 0.001 |
| `/contact` | mobile | 100 | 100 | 100 | 66 | 844 ms | 0.005 |
| `/contact` | desktop | 100 | 100 | 100 | 66 | 426 ms | 0.058 |

- **SEO:** the only failing audit on every run is `is-crawlable` (the deliberate `noindex`).
- **CLS:** still under the 0.1 threshold everywhere. The highest values (0.058 on `/contact` desktop, 0.041 on `/` mobile) come from the web fonts swapping in and, on `/contact`, the Turnstile widget.
- **Raw reports:** `lighthouse/*.json`.

## Checks on the live site (curl, 2026-11-29)

| Check | Result |
|---|---|
| The 22 pages in the sitemap | all 200 |
| An unknown address | 404, with the bilingual 404 page |
| `X-Robots-Tag: noindex`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` | present |
| `GET /api/outbox` (local only) | 404 |
| `POST /api/cerere` with no Turnstile token | 403 `{"error":"turnstile"}` |
| The Turnstile widget on `/contact` | loads with the real site key |

## Tests (GitHub Actions, on `main` after the merge of PR #1)

| Suite | Result |
|---|---|
| Vitest | 111 passed |
| Playwright + axe | 31 passed, 1 skipped (the phone-menu test on the desktop viewport) |
| Report | https://andreibanu1.github.io/qz-demo-cazinou/ |

## The real request (2026-11-29)

- **Secrets:** the owner set `TURNSTILE_SECRET` and `MAILTRAP_TOKEN`; `MAILTRAP_SANDBOX_ID` was set from the sandbox's inbox ID. Then a redeploy (deployment `a29b5109`).
- **Check without a person:** a request with a fake Turnstile token gets 403 `{"error":"turnstile"}`, and the function logs nothing, so the secret is in place and Cloudflare's check rejected the token.
- **A person, from a phone:** the owner sent one request through the form on `/contact`. It passed the live Turnstile check and arrived in the Mailtrap sandbox (the owner checked the inbox).
