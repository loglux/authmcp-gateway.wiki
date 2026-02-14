# AuthMCP Gateway Wiki

Welcome to the AuthMCP Gateway community wiki!

## 📖 Getting Started

New to AuthMCP Gateway? Start here:

- **[Quick Start Guide](https://github.com/loglux/authmcp-gateway#-quick-start)** - Install and run in 5 minutes
- **[FAQ](FAQ)** - Frequently asked questions
- **Installation:** `pip install authmcp-gateway` or use Docker

## 📚 Technical Documentation

- **[API Reference](API)** - Complete REST API documentation

## 💬 Community & Support

- **[FAQ](FAQ)** - Common questions and answers
- **[GitHub Issues](https://github.com/loglux/authmcp-gateway/issues)** - Bug reports and feature requests  
- **[GitHub Discussions](https://github.com/loglux/authmcp-gateway/discussions)** - Questions and discussions

## 🎯 Quick Links

### Common Tasks

- **Setup first admin:** Visit `http://localhost:9105/setup` after installation
- **Add MCP server:** Admin Panel → MCP Servers → Add Server
- **View logs:** Admin Panel → Auth Logs / MCP Activity
- **API Reference:** https://github.com/loglux/authmcp-gateway/wiki/API
- **Security audit:** Admin Panel → Security Audit - Test MCP servers for vulnerabilities
 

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

**Python Client:**
See [API Reference - Python Examples](API#python-example-oauth2-client)

## 🤝 Contributing

Contributions welcome! Feel free to:
- Improve this wiki
- Report bugs via [Issues](https://github.com/loglux/authmcp-gateway/issues)
- Ask questions in [Discussions](https://github.com/loglux/authmcp-gateway/discussions)
- Submit pull requests

---

**Project:** https://github.com/loglux/authmcp-gateway  
**PyPI:** https://pypi.org/project/authmcp-gateway/
