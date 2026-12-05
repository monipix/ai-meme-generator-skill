# Monipix Meme Generator (`monipix-meme-generator`)

Create crisp custom memes with classic outlined captions or modern caption bars using Monipix Meme Generator.

Powered by **Monipix** Remote MCP (`https://meme-generator.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-meme-generator-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-meme-generator-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-meme-generator": {
      "url": "https://meme-generator.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Create a watermark-free caption-bar meme on my uploaded photo saying 'POV: Everything passed CI on the first run'`
- `Make a classic meme on the midnight template: top 'DEPLOYED ON FRIDAY' bottom 'ALL TESTS PASSED'`
- `Show me the 4 built-in meme starter templates I can use`

## Links
- Product page: https://monipix.com/tools/meme-generator
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
