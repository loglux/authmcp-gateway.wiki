# GitHub Wiki Templates

These templates are ready to be deployed to the GitHub Wiki.

## Quick Deployment

### Method 1: Automatic (Recommended)

```bash
# 1. Create first wiki page on GitHub (any content)
#    https://github.com/loglux/authmcp-gateway/wiki

# 2. Run deployment script
./scripts/deploy-wiki.sh deploy
```

### Method 2: Manual Git

```bash
# 1. Create first wiki page on GitHub
#    https://github.com/loglux/authmcp-gateway/wiki

# 2. Clone wiki repository
git clone https://github.com/loglux/authmcp-gateway.wiki.git

# 3. Copy templates and push
cd authmcp-gateway.wiki
cp ../docs/internal/wiki-templates/*.md .
git add .
git commit -m "📚 Add Wiki documentation"
git push
```

### Method 3: Web Interface (Slow)

1. Go to https://github.com/loglux/authmcp-gateway/wiki
2. Create each page manually
3. Copy content from templates

## Wiki Pages

- **Home.md** - Wiki home page with navigation
- **FAQ.md** - Frequently Asked Questions
- **Troubleshooting.md** (TODO) - Common issues and solutions
- **Integration-Examples.md** (TODO) - Claude.ai, VS Code, custom clients

## Wiki Repository

GitHub Wiki is a separate Git repository:
- Clone URL: `https://github.com/loglux/authmcp-gateway.wiki.git`
- Works like any Git repo (add, commit, push)
- Each .md file becomes a wiki page

## Wiki Links

Use `[[Page Name]]` syntax for wiki links:
- `[[FAQ]]` → Links to FAQ page
- `[[Troubleshooting]]` → Links to Troubleshooting page

External links use markdown:
- `[Deployment Guide](https://github.com/loglux/authmcp-gateway/blob/main/docs/DEPLOYMENT.md)`

