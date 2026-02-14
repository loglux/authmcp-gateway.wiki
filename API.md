# AuthMCP Gateway - API Documentation

Complete API reference for developers integrating AuthMCP Gateway into their applications.

## Table of Contents

- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
- [MCP Protocol](#mcp-protocol)
- [Error Handling](#error-handling)

---

## Authentication

AuthMCP Gateway supports multiple authentication methods:

### OAuth2 with PKCE

Recommended for web applications and clients like Claude.ai.

**Authorization Flow:**

1. **Authorization Request:**
   ```
   GET /authorize?
     response_type=code&
     client_id=your-client-id&
     redirect_uri=https://your-app.com/callback&
     scope=openid profile email&
     code_challenge=BASE64URL(SHA256(code_verifier))&
     code_challenge_method=S256
   ```

2. **Token Request:**
   ```
   POST /oauth/token
   Content-Type: application/json
   
   {
     "grant_type": "authorization_code",
     "code": "authorization-code",
     "redirect_uri": "https://your-app.com/callback",
     "code_verifier": "your-code-verifier"
   }
   ```

3. **Response:**
   ```json
   {
     "access_token": "eyJhbGciOiJIUzI1NiIs...",
     "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
     "token_type": "Bearer",
     "expires_in": 1800
   }
   ```

### Password Grant (Resource Owner)

For server-to-server communication and testing.

```bash
POST /oauth/token
Content-Type: application/json

{
  "grant_type": "password",
  "username": "your-username",
  "password": "your-password"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 1800
}
```

### Refresh Token

Renew access token without re-authentication:

```bash
POST /auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

## API Endpoints

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/oauth/token` | Get access token (password/authorization_code grant) |
| `POST` | `/auth/refresh` | Refresh access token |
| `POST` | `/auth/logout` | Revoke access token |
| `GET` | `/authorize` | OAuth2 authorization (PKCE) |
| `GET` | `/auth/me` | Get current user profile |
| `GET` | `/.well-known/oauth-authorization-server` | OAuth2 discovery |

### OAuth Dynamic Client Registration (DCR)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/oauth/register` | Create a new OAuth client (DCR) |
| `GET` | `/oauth/register/{client_id}` | Get a registered OAuth client |
| `PUT` | `/oauth/register/{client_id}` | Update a registered OAuth client |
| `DELETE` | `/oauth/register/{client_id}` | Delete a registered OAuth client |

### MCP Protocol Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/mcp` | Aggregated endpoint (all servers) |
| `GET` | `/mcp` | Streamable MCP endpoint (SSE/stream clients) |
| `POST` | `/mcp/{server_name}` | Server-specific endpoint |

---

## MCP Protocol

AuthMCP Gateway implements the [Model Context Protocol](https://modelcontextprotocol.io/) specification.

### Supported MCP Methods

#### `tools/list`

List all available tools from connected MCP servers.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "rag_query",
        "description": "Query the RAG knowledge base",
        "inputSchema": {
          "type": "object",
          "properties": {
            "query": {
              "type": "string",
              "description": "Search query"
            }
          },
          "required": ["query"]
        }
      }
    ]
  }
}
```

#### `tools/call`

Execute a specific tool.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "rag_query",
    "arguments": {
      "query": "What is MCP?"
    }
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "MCP (Model Context Protocol) is a protocol for..."
      }
    ]
  }
}
```

---

## Error Handling

### HTTP Status Codes

| Code | Description |
|------|-------------|
| `200` | Success |
| `400` | Bad Request (invalid parameters) |
| `401` | Unauthorized (invalid/expired token) |
| `403` | Forbidden (insufficient permissions) |
| `404` | Not Found (endpoint/resource not found) |
| `500` | Internal Server Error |

### Error Response Format

```json
{
  "error": "Unauthorized",
  "detail": "Invalid or expired token"
}
```

### Common Error Scenarios

**Invalid Token:**
```json
{
  "detail": "Could not validate credentials"
}
```

**Expired Token:**
```json
{
  "detail": "Token has expired"
}
```

**Invalid Tool:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "Tool not found: unknown_tool"
  }
}
```

---

## Rate Limiting

AuthMCP Gateway supports optional rate limiting to prevent abuse.

**Headers:**
- `X-RateLimit-Limit`: Maximum requests per window
- `X-RateLimit-Remaining`: Requests remaining in current window
- `X-RateLimit-Reset`: Timestamp when the limit resets

**Example:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1709370000
```

**Rate Limit Exceeded:**
```json
{
  "error": "Rate limit exceeded",
  "detail": "Too many requests. Please try again later."
}
```

---

## Additional Resources

- [Main README](../README.md) - Installation and setup guide
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [GitHub Repository](https://github.com/loglux/authmcp-gateway)

---

**Need help?** Open an issue on [GitHub](https://github.com/loglux/authmcp-gateway/issues).
