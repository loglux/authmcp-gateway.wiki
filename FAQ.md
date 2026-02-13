# Frequently Asked Questions (FAQ)

## General Questions

### What is AuthMCP Gateway?

AuthMCP Gateway is a secure authentication proxy for Model Context Protocol (MCP) servers. It adds JWT-based authentication, user management, and monitoring to any MCP backend.

### Do I need AuthMCP Gateway?

You need AuthMCP Gateway if you want to:
- Add authentication to MCP servers (Claude.ai requires auth)
- Manage multiple MCP backends from one endpoint
- Monitor MCP request logs and security events
- Add rate limiting and security features
- Support multiple users with different permissions

### Is it compatible with Claude.ai?

Yes! AuthMCP Gateway is fully compatible with Claude.ai Desktop's MCP connector feature. Use OAuth2 authentication flow.

---

## Installation & Setup

### What are the system requirements?

**Minimum:**
- Docker + Docker Compose, OR
- Python 3.11+
- 512 MB RAM
- 1 GB disk space

**Recommended:**
- Docker with 1 GB RAM
- 2 GB disk space
- HTTPS reverse proxy (Nginx, Traefik, Cloudflare)

### How do I change the default port (9105)?

Edit `.env`:
```bash
GATEWAY_PORT=8080
```

Then restart:
```bash
docker-compose down && docker-compose up -d
```

### How do I enable HTTPS?

See [Deployment Guide - HTTPS Setup](https://github.com/loglux/authmcp-gateway/blob/main/docs/DEPLOYMENT.md#https-setup)

Options:
1. Nginx + Let's Encrypt (recommended)
2. Cloudflare Tunnel (easiest)
3. Traefik (Docker-native)

---

## Authentication

### How do I create the first admin user?

1. Start gateway: `docker-compose up -d`
2. Open setup wizard: `http://localhost:9105/setup`
3. Create admin account
4. Login to admin panel

### What authentication methods are supported?

**For end users:**
- OAuth2 Authorization Code Flow with PKCE (recommended)
- Password Grant (direct login)
- JWT tokens

**For backend servers:**
- None (no auth)
- Bearer tokens
- Basic auth

### How long do tokens last?

**Default settings:**
- Admin panel sessions: **8 hours**
- MCP client tokens: **24 hours**
- Refresh tokens: **7 days**

Change via **Admin → Settings** (recommended) or the settings JSON file.  
Environment variables are also supported:
```bash
ADMIN_TOKEN_EXPIRE_MINUTES=480        # 8 hours
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=1440  # 24 hours
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7
```

### Can I use my own OAuth2 provider (Google, GitHub)?

Not yet. AuthMCP Gateway acts as the OAuth2 provider itself. Custom OAuth2 integration is planned for future releases.

---

## MCP Servers

### How do I add a backend MCP server?

1. Go to **Admin Panel → MCP Servers**
2. Click **Add Server**
3. Fill in:
   - Name: `My Server`
   - URL: `http://backend:8001/mcp`
   - Tool Prefix: `myserver_`
   - Auth Type: `none` / `bearer` / `basic`
4. Save

### What's the difference between `/mcp` and `/mcp/{server_name}`?

- **`/mcp`** - Aggregated endpoint (all servers, prefixed tools)
- **`/mcp/rag`** - Single server endpoint (only RAG tools)

Use aggregated for single Claude.ai connector, use server-specific for separate connectors.

### Why is my backend server showing "unhealthy"?

Common causes:
1. **URL incorrect** - Check server URL in admin panel
2. **Server not running** - Verify backend is up
3. **Auth token expired** - Check token expiration in dashboard
4. **Network issue** - Check Docker network connectivity

Fix:
```bash
# Check backend logs
docker logs <backend-container>

# Test connectivity
docker exec authmcp-gateway curl http://backend:8001/health
```

---

## Logging

### Where are logs stored?

**File-based logs:**
- Auth logs: `data/logs/auth.log`
- MCP requests: `data/logs/mcp_requests.log`

**Database logs:**
- Security events: `data/auth.db` → `security_events` table

See [Logging Architecture](https://github.com/loglux/authmcp-gateway/blob/main/docs/LOGGING.md)

### How long are logs kept?

**File logs:** 30 days (automatic rotation and cleanup)
**Security events:** Permanent (database)

Change retention in `.env` or `logging_config.py`.

### How do I view logs?

**Admin Panel:**
- Auth Logs: Admin → Auth Logs
- MCP Activity: Admin → MCP Activity
- Security Events: Admin → Security Events

**Command Line:**
```bash
# Live tail
tail -f data/logs/auth.log | jq .

# Find failed logins
cat data/logs/auth.log | jq 'select(.event_type == "failed_login")'
```

---

## Performance

### How many requests can it handle?

**Tested:**
- 100+ req/sec sustained
- 500+ concurrent connections
- File-based logging prevents database bottleneck

**Optimize:**
- Use reverse proxy with caching
- Enable rate limiting
- Monitor with Prometheus (future)

### Database is growing too large. What can I do?

**File-based logs** (v1.5+) solve this:
- Auth logs → files (not database)
- MCP requests → files (not database)
- Security events → database (low frequency)

**Upgrade:**
```bash
git pull
docker-compose up -d --build
```

Old logs in database can be migrated. See [Logging Guide](https://github.com/loglux/authmcp-gateway/blob/main/docs/LOGGING.md#migration-from-database)

---

## Troubleshooting

### "Authentication required" error

Check:
1. Token included in request: `Authorization: Bearer <token>`
2. Token not expired: Check dashboard → Token Status
3. User exists and is active

### Claude.ai can't connect

Requirements:
1. **HTTPS required** - Claude.ai doesn't support HTTP
2. **OAuth2 configured** - Use authorization_url and token_url
3. **Correct URL** - Use `https://your-domain.com/mcp`

See [[Integration Examples#Claude.ai]]

### Admin panel shows "Invalid credentials"

Reset admin password:
```bash
docker exec -it authmcp-gateway authmcp-gateway reset-password admin
```

Or create new superuser:
```bash
docker exec -it authmcp-gateway authmcp-gateway create-user --superuser
```

---

## Security

### How secure is AuthMCP Gateway?

**Security features:**
- JWT token authentication (HS256/RS256)
- Password hashing with bcrypt
- Rate limiting
- Security event logging
- CORS protection

**Best practices:**
- Use HTTPS in production
- Rotate JWT secrets regularly
- Monitor security events
- Keep strong passwords
- Update regularly

See [Security Testing Guide](https://github.com/loglux/authmcp-gateway/blob/main/docs/SECURITY_TESTING.md)

### Can I disable authentication?

**Not recommended!** But for testing:

Set in `.env`:
```bash
AUTH_REQUIRED=false
```

**WARNING:** Never disable in production!

---

## Need More Help?

- **Troubleshooting:** [[Troubleshooting]]
- **Integration Examples:** [[Integration Examples]]
- **GitHub Issues:** https://github.com/loglux/authmcp-gateway/issues
- **Discussions:** https://github.com/loglux/authmcp-gateway/discussions
