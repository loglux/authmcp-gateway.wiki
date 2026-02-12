# Security Testing

AuthMCP Gateway includes comprehensive security testing tools to audit MCP servers for vulnerabilities and misconfigurations.

## Features

### Built-in Security Audit Tool

The admin panel includes an **MCP Security Audit** page that allows you to test any MCP server (not just your own) for common security issues.

**Access:** Admin Panel → Security Audit (🛡️ icon in sidebar)

### What It Tests

The security audit performs 6 comprehensive tests:

1. **Unauthenticated Access** - Verifies that the server requires authentication
2. **Invalid Token Rejection** - Ensures fake tokens are rejected
3. **Provided Token Access** - Tests if your bearer token works (optional)
4. **Unauthorized Tool Execution** - Checks that tools cannot be called without auth
5. **Unauthorized Initialize** - Verifies initialize method requires auth
6. **Error Information Disclosure** - Checks for information leakage in errors

### How to Use

1. Navigate to **Admin Panel → Security Audit**
2. Enter the MCP server URL (e.g., `http://mcp-server.example.com/mcp`)
3. Optionally provide a Bearer token if testing authenticated access
4. Click **"Run Audit"**
5. Review results:
   - ✅ **PASS** - Security check passed
   - ❌ **FAIL** - Vulnerability detected
   - ⚠️ **WARN** - Potential issue
   - ⊘ **SKIP** - Test skipped (e.g., no token provided)

### Export Results

After running an audit, click **"Export JSON"** to download a detailed report containing:
- Test metadata (timestamp, tested URL, tool version)
- Summary statistics (total, passed, failed, warnings)
- Detailed test results with status and messages

Example export:
```json
{
  "metadata": {
    "tool": "AuthMCP Gateway - MCP Security Audit",
    "version": "1.0.1",
    "timestamp": "2026-02-12T17:12:45.046957Z",
    "tested_url": "https://example.com/mcp",
    "has_token": false
  },
  "summary": {
    "total": 5,
    "passed": 5,
    "failed": 0,
    "warned": 0,
    "skipped": 1,
    "severity": "success"
  },
  "tests": [...]
}
```

## Command-Line Testing Scripts

For automated testing and CI/CD integration, AuthMCP Gateway includes two standalone security testing scripts:

### Python Script

**Location:** `scripts/test_mcp_security.py`

**Features:**
- Detailed colored output
- JSON export option
- Comprehensive error handling
- Requires: Python 3.8+, httpx

**Usage:**
```bash
# Test without authentication
python scripts/test_mcp_security.py http://localhost:8000/mcp

# Test with bearer token
python scripts/test_mcp_security.py http://localhost:8000/mcp --bearer your-token-here

# Export results to JSON
python scripts/test_mcp_security.py http://localhost:8000/mcp --json results.json
```

**Exit codes:**
- `0` - All tests passed
- `1` - Security issues detected

### Bash Script

**Location:** `scripts/test_mcp_security.sh`

**Features:**
- Lightweight (no dependencies except curl)
- Colored output
- Works on any Unix-like system

**Usage:**
```bash
# Make executable
chmod +x scripts/test_mcp_security.sh

# Test without authentication
./scripts/test_mcp_security.sh http://localhost:8000/mcp

# Test with token
./scripts/test_mcp_security.sh http://localhost:8000/mcp --token your-token-here
```

## Integration with CI/CD

Example GitHub Actions workflow:

```yaml
name: MCP Security Audit

on:
  push:
    branches: [main]
  pull_request:

jobs:
  security-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install httpx
      
      - name: Run security audit
        run: |
          python scripts/test_mcp_security.py ${{ secrets.MCP_SERVER_URL }} \
            --bearer ${{ secrets.MCP_TOKEN }} \
            --json audit-results.json
      
      - name: Upload results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: security-audit
          path: audit-results.json
```

## Best Practices

### For MCP Server Operators

1. **Run regular audits** - Schedule weekly security checks
2. **Test after changes** - Always audit after configuration updates
3. **Monitor results** - Set up alerts for failed tests
4. **Document exceptions** - If a test legitimately fails, document why

### For Security Teams

1. **Baseline testing** - Establish security baselines for all MCP servers
2. **Automated scanning** - Integrate scripts into CI/CD pipelines
3. **Vulnerability tracking** - Export and archive audit results
4. **Response procedures** - Have a plan for addressing failures

### Common Issues

**"Server is OPEN!" (FAIL)**
- Your MCP server accepts requests without authentication
- **Fix:** Enable authentication in your MCP server configuration

**"Invalid token accepted" (FAIL)**
- Server accepts tokens without proper validation
- **Fix:** Review token validation logic

**"Error disclosure" (WARN)**
- Server may be leaking sensitive information in error messages
- **Fix:** Sanitize error responses, use generic error messages

## Security Testing Documentation

For detailed testing procedures and manual testing guides, see:
- [docs/SECURITY_TESTING.md](../docs/SECURITY_TESTING.md) - Comprehensive testing guide
- [docs/SECURITY.md](../docs/SECURITY.md) - Security policy and reporting

## Related Features

- [Security Events](Home#security-monitoring) - Real-time security event monitoring
- [MCP Activity](Home#mcp-activity-monitoring) - Track all MCP requests
- [Auth Logs](Home#authentication-logs) - Authentication audit trail

## Screenshots

![MCP Security Audit Interface](https://raw.githubusercontent.com/loglux/authmcp-gateway/main/docs/screenshots/05-mcp-security-audit.png)

---

**Need help?** Open an issue on [GitHub](https://github.com/loglux/authmcp-gateway/issues)
