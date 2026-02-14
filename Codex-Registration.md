# Codex Registration (OAuth + DCR)

This page describes the manual OAuth + Dynamic Client Registration (DCR) flow for Codex when the browser
auto-launch is unavailable.

## Prerequisites

- DCR enabled on the gateway (`ALLOW_DCR=true`)
- Codex can reach the gateway URL
- You have valid user/admin credentials

## Step-by-Step

1. Add the MCP server in Codex:
```bash
codex mcp add rag --url https://your-domain.com/mcp/your-backend
```

2. Codex prints an **Authorize URL**. Open it in your browser.

3. Sign in. After login, your browser redirects to:
```
http://127.0.0.1:<port>/callback?code=...&state=...
```

4. Copy that full URL and call it from another terminal:
```bash
curl "http://127.0.0.1:<port>/callback?code=...&state=..."
```
You should see: `Authentication complete. You may close this window.`

## Verify Login

```bash
codex mcp list
```
The MCP server should show `Auth: OAuth`.

## Calling Tools From Codex

In Codex chat:
- `show rag tools`
- `mcp__rag__list_knowledge_bases`
- `mcp__rag__rag_query`

## Example CLI Transcript

```text
$ codex mcp add rag --url https://your-domain.com/mcp/your-backend
Added global MCP server 'rag'.
Detected OAuth support. Starting OAuth flow…
Authorize `rag` by opening this URL in your browser:
https://your-domain.com/authorize?response_type=code&client_id=...&state=...&code_challenge=...&code_challenge_method=S256&redirect_uri=http%3A%2F%2F127.0.0.1%3A46019%2Fcallback

(Browser launch failed; please copy the URL above manually.)

$ curl "http://127.0.0.1:46019/callback?code=...&state=..."
Authentication complete. You may close this window.

$ codex mcp list
Name  Url                              Bearer Token Env Var  Status   Auth
rag   https://your-domain.com/mcp/your-backend  -            enabled  OAuth
```

## Troubleshooting

- **Timed out waiting for OAuth callback**
  - Make sure you called the full `http://127.0.0.1:<port>/callback?...` URL with `curl`.
  - The callback URL is unique per login attempt. Do not reuse an older one.
- **Auth required**
  - Re-run the login flow and ensure the callback was completed.
