# AuthMCP Gateway Wiki

Welcome to the AuthMCP Gateway community wiki!

## 📖 Getting Started

New to AuthMCP Gateway? Start here:

- **[Quick Start Guide](https://github.com/loglux/authmcp-gateway#-quick-start)** - Install and run in 5 minutes
- **[FAQ](FAQ)** - Frequently asked questions
- **Installation:** `pip install authmcp-gateway` or use Docker

## 📚 Technical Documentation

For detailed technical docs, see the main repository:

- **[Deployment Guide](https://github.com/loglux/authmcp-gateway/blob/main/docs/DEPLOYMENT.md)** - Production setup with HTTPS, cloud platforms
- **[API Reference](https://github.com/loglux/authmcp-gateway/blob/main/docs/API.md)** - Complete REST API documentation
- **[Logging Architecture](https://github.com/loglux/authmcp-gateway/blob/main/docs/LOGGING.md)** - File-based logging system
- **[Security Testing](Security-Testing)** - MCP security audit tools and testing guide
- **[Security Testing (Advanced)](https://github.com/loglux/authmcp-gateway/blob/main/docs/SECURITY_TESTING.md)** - Manual security verification procedures
- **[Codex Registration](Codex-Registration)** - OAuth + DCR manual login flow

## 💬 Community & Support

- **[FAQ](FAQ)** - Common questions and answers
- **[GitHub Issues](https://github.com/loglux/authmcp-gateway/issues)** - Bug reports and feature requests  
- **[GitHub Discussions](https://github.com/loglux/authmcp-gateway/discussions)** - Questions and discussions

## 🎯 Quick Links

### Common Tasks

- **Setup first admin:** Visit `http://localhost:9105/setup` after installation
- **Add MCP server:** Admin Panel → MCP Servers → Add Server
- **View logs:** Admin Panel → Auth Logs / MCP Activity
- **API Reference:** https://github.com/loglux/authmcp-gateway/blob/main/docs/API.md
- **Security audit:** Admin Panel → Security Audit - Test MCP servers for vulnerabilities
- **Configure HTTPS:** See [Deployment Guide](https://github.com/loglux/authmcp-gateway/blob/main/docs/DEPLOYMENT.md#https-setup)

### Integration Examples

**Claude.ai Desktop:**
```json
{
  "mcpServers": {
    "authmcp": {
      "url": "https://your-domain.com/mcp",
      "auth": {
        "type": "oauth2",
        "authorization_url": "https://your-domain.com/authorize",
        "token_url": "https://your-domain.com/oauth/token"
      }
    }
  }
}
```

**Codex (OAuth + DCR, Manual Callback):**
1. Add the MCP server in Codex:
```bash
codex mcp add rag --url https://your-domain.com/mcp/your-backend
```
2. Open the printed **Authorize URL** in a browser and sign in.
3. After login, the browser redirects to:
```
http://127.0.0.1:<port>/callback?code=...&state=...
```
4. Copy that full URL and call it from another terminal:
```bash
curl "http://127.0.0.1:<port>/callback?code=...&state=..."
```
You should see: `Authentication complete. You may close this window.`

**Headless token storage (important):**
If Codex runs on a headless server, it may fail to read MCP OAuth tokens from the OS keyring. Set file storage:

```toml
# ~/.codex/config.toml
mcp_oauth_credentials_store = "file"
```

Reference: https://developers.openai.com/codex/config-reference

Without this parameter Codex fails to refresh tokens because it looks for a keyring security service and
fails. That forces you to re-login each time again and again following the manual procedure above.
After updating the config, restart Codex.

If you are already locked out and see this warning:

```
⚠ The rag MCP server is not logged in. Run `codex mcp login rag`.
⚠ MCP startup incomplete (failed: rag)
```

You can refresh tokens with the helper script without going through the manual authentication procedure again:

```bash
python3 scripts/codex_refresh_mcp.py rag https://your-domain.com/oauth/token
```


Then you can call tools in Codex chat, for example:
- `mcp__rag__list_knowledge_bases`
- `mcp__rag__rag_query`

**Python Client:**
See [API Reference - Python Examples](https://github.com/loglux/authmcp-gateway/blob/main/docs/API.md#python-example-oauth2-client)

## 🤝 Contributing

Contributions welcome! Feel free to:
- Improve this wiki
- Report bugs via [Issues](https://github.com/loglux/authmcp-gateway/issues)
- Ask questions in [Discussions](https://github.com/loglux/authmcp-gateway/discussions)
- Submit pull requests

---

**Project:** https://github.com/loglux/authmcp-gateway  
**PyPI:** https://pypi.org/project/authmcp-gateway/
