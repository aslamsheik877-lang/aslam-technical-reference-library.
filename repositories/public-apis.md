# Public APIs — discovery directory and integration shortlist

**Upstream:** https://github.com/public-apis/public-apis  
**Reviewed:** 2026-12-06 | **Default branch:** master  
**Activity:** Public, not archived. Latest inspected commit: 6c553827338b609c462dc8142cd689631c66eb92 (2026-12-05, adds GeoIPHub). This confirms repository activity, not every provider's health.  
**Directory license:** MIT. This applies to the directory's own material; each API, its data, SDK and documentation have separate provider terms and licences.

## What this repository is

A community-curated directory of public APIs, grouped by category. It is a discovery index, not an API gateway and not a guarantee that an entry is free, reliable, secure, maintained or production-ready.

REST API rows include a documentation link, description, Auth, HTTPS and CORS. Auth values include `No`, `apiKey`, `OAuth`, `User-Agent` or a named header. CORS is Yes/No/Unknown. The README also has a separate MCP Servers section; MCP servers are agent integrations and must not be confused with REST endpoints.

## Critical interpretation

- `Auth: No` means no key/auth is listed; it does not mean unlimited usage.
- `Auth: apiKey` does not mean paid. It may have a free tier, trial or paid-only access.
- A free tier may prohibit commercial use.
- CORS: Yes only indicates browser cross-origin access may be possible; it is not security or permission to expose a secret key.
- The directory does not maintain authoritative numeric quotas/pricing for each provider. Check official docs, pricing and terms before every implementation.
- An endpoint can be deprecated, change limits, require registration or disappear after being listed.

## Shortlist by project need

Candidates below are present in the upstream catalogue. They are starting points only; all providers except the separately verified examples below still require pricing, quota, uptime and terms checks.

| Feature | Catalogue candidates | Auth shown | Fit and cautions |
|---|---|---|---|
| Weather | Open-Meteo, OpenWeatherMap, Weatherstack | Open-Meteo: No; others: apiKey | Forecasts and weather data. Open-Meteo's free endpoint is non-commercial only; paid licence needed for commercial use. |
| Currency / FX | Frankfurter, Currency-api, FreeForexAPI, CurrencyFreaks | First three: No; CurrencyFreaks: apiKey | Currency conversion/reference rates. Check update frequency, source and commercial terms; not an execution price for trading. |
| Vehicle data | NHTSA vPIC | No | VIN decoding/specifications from US manufacturer-submitted data. Not Saudi plate registration or traffic-case lookup. |
| Maps / geocoding | Nominatim, OpenStreetMap, Google Maps | Nominatim: No; OSM: OAuth; Google Maps: apiKey | Location search/maps. Public Nominatim has a usage policy; Google Maps is a metered commercial product. |
| AI / LLM | Google Gemini, Groq, Cohere, Hugging Face, Mistral AI, OpenRouter | apiKey | Possible model backends. Free models/quotas/prices change; check language quality, data policy, context, tool calling and latency. |
| OCR / documents | OCR.Space, iLovePDF, CloudConvert, DocStruct | Most apiKey; DocStruct listed No | Extract text from receipts/PDFs/scans. Verify privacy, retention, quota and Arabic OCR accuracy before sending business documents. |
| Email | Brevo (listed as Sendinblue), SendGrid, Mailtrap, EmailJS | apiKey | Future transactional email. Check free monthly sends, domain verification and anti-spam rules. |

## Official provider checks completed (2026-12-06)

### Open-Meteo
- Free public endpoint: no API key or sign-up.
- Quota: non-commercial use only; 10,000 calls/day, 5,000/hour and 600/minute in current terms.
- Commercial use: subscription/customer API licence required. Weather data attribution under CC BY 4.0 is required.
- Fit: personal/non-commercial prototype; do not use the free endpoint for a commercial Car Run product.
- Official: https://open-meteo.com/ | https://open-meteo.com/en/pricing | https://open-meteo.com/en/terms

### OpenWeather
- API key required.
- Current free weather plan: 60 calls/minute and 1,000,000 calls/month for the included free APIs.
- One Call 4.0 is separate: first 1,000 calls/day free, then currently USD 0.0015/call.
- Not every endpoint belongs to the free plan. Attribution and data licensing terms apply.
- Official: https://openweathermap.org/faq | https://openweathermap.org/price | https://openweathermap.org/guide

### NHTSA vPIC
- No API key or registration; free public government service.
- FAQ says no fixed daily action limit, but automated traffic control applies. It says normal-week capacity is typically 1,000–2,000 transactions/minute and asks large batch users to schedule off-peak. This is not a guaranteed client quota.
- Coverage is based on US manufacturer submissions; check VIN/model-year coverage. It does not supply Saudi vehicle registration or traffic-case records.
- Official: https://vpic.nhtsa.dot.gov/api/ | https://vpic.nhtsa.dot.gov/api/Home/Index/FAQ

**Other candidate pricing and numeric quotas are not verified in this review.** Never infer them from the Auth column or the word “free”.

## Project relevance

### Car Run Management
The core workflow—case entry, shortage/paid/remaining calculations, report number, local storage and company Excel import/export—does not need an external API. Prefer local calculations and workbook processing to avoid cost, network dependency and exposing customer data.

Optional future integrations only if a real requirement appears:
1. OCR/document extraction to prefill a draft case from a receipt or scanned report. Supervisor must confirm every extracted plate, amount and Arabic field.
2. Vehicle reference data if a genuine VIN/specification feature is needed. NHTSA is US-focused, not a Saudi plate lookup.
3. Maps/geocoding only if location-based station/incident features are added.
4. Email only if the company approves automated report delivery.

Do not send customer names, phone numbers, plates, case narratives, report numbers or company spreadsheets to a third party without company authorization and a privacy/data-processing review.

### AI projects
LLM providers in the catalogue (Gemini, Groq, Cohere, Mistral, OpenRouter, Hugging Face) are possible backends. OCR/document extraction can support file understanding; email APIs can support notifications. Select based on task quality, Arabic/Urdu support, price, latency, privacy, model availability and tool/function calling—not the “free” label alone.

## Safe integration pattern

1. App sends a narrowly scoped request to your backend/server function.
2. Backend reads provider credentials from environment secrets.
3. Backend validates input, authenticates/authorizes the user, applies rate limits and budget controls.
4. Backend calls provider over HTTPS with timeout.
5. Backend validates/normalizes response; handles errors, bounded retries with backoff and caching.
6. App receives only the minimum required result.

Direct client calls are acceptable only for genuinely keyless, low-risk public data. CORS is a browser policy, not authentication.

## Security and reliability checklist

- Never commit API keys, tokens, passwords or certificates to GitHub.
- Never embed secret keys in React Native/browser bundles; client apps can be inspected.
- Use server-side environment secrets, least-privilege keys, separate dev/prod keys, rotation and revocation.
- Set spending alerts/budgets and per-user/per-IP throttles.
- Validate inputs and file size/type; use safe file handling.
- Treat API responses and retrieved text as untrusted (including prompt-injection risk in AI/RAG).
- Minimize personal/company data; check retention, training use, region, subprocessors and deletion terms.
- Use HTTPS, timeouts, bounded retries, caching and graceful fallback.
- Log request IDs, latency, status and quota usage; redact secrets and personal data.
- Check commercial permission, attribution and data licensing separately from the directory's MIT license.
- Re-check provider status/pricing before release and periodically afterward.

## Reusable API evaluation record

For every future shortlisted API, capture:
- Name/category; official docs, pricing, terms/privacy links.
- Feature solved and why it fits.
- Auth type and exact key/header/OAuth setup.
- Free quota with numeric amount and reset window; overage price; trial expiry.
- Paid plans and billing model.
- Commercial-use permission and attribution.
- Rate limits, SLA/status page/support.
- HTTPS, CORS, formats, SDKs, webhooks, Postman/OpenAPI.
- Data retention/training/privacy and geographic restrictions.
- Last checked date, evidence links, test date/result.
- Risks, fallback provider, migration cost and verdict: shortlist / approved / rejected.

## Review limits and conclusion

- Upstream catalogue is active and not archived; recent commit history checked 2026-12-06.
- Reviewed categories: AI, currency, geocoding, documents, email, vehicle and weather.
- Official quotas/terms checked in detail only for Open-Meteo, OpenWeather and NHTSA vPIC. All other providers need individual verification.
- No API installed, no provider account created and no key generated or stored.
- This is a discovery/integration reference, not an uptime/security audit of every catalogue entry.

## Sources
- Upstream README: https://github.com/public-apis/public-apis/blob/master/README.md
- Field definitions/contribution rules: https://github.com/public-apis/public-apis/blob/master/CONTRIBUTING.md
- MIT licence: https://github.com/public-apis/public-apis/blob/master/LICENSE
- Open-Meteo official: https://open-meteo.com/ | https://open-meteo.com/en/pricing | https://open-meteo.com/en/terms
- OpenWeather official: https://openweathermap.org/faq | https://openweathermap.org/price | https://openweathermap.org/guide
- NHTSA official: https://vpic.nhtsa.dot.gov/api/ | https://vpic.nhtsa.dot.gov/api/Home/Index/FAQ
