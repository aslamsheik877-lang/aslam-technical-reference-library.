# Network and API Behaviour Analysis

## Tools
- mitmproxy: https://github.com/mitmproxy/mitmproxy
- Burp Suite Community/Professional: https://portswigger.net/burp
- Postman: https://www.postman.com/

## Safe use
- Inspect only applications, accounts, devices, and endpoints you own or are explicitly authorized to test.
- Prefer a staging environment and synthetic records.
- Record endpoint purpose, HTTP method, content type, request/response field names, status codes, and error behaviour.
- Redact authorization headers, cookies, tokens, personal information, and internal identifiers from notes.
- Do not attempt to extract secrets, bypass access controls, intercept other users' sessions, or replay sensitive transactions.
- Respect certificate pinning and other security controls; do not defeat them without explicit written authorization and a defined test scope.

## Output
Produce an API behaviour specification with sample synthetic payloads, validation rules, error cases, and authentication requirements. Never commit real credentials or captured company traffic to a public repository.
