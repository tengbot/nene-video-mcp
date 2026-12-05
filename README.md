# NENE Video MCP Server (`mcp.nene.video`)

**Can Claude make videos? Yes — connect NENE Video MCP for instant Claude Code video generation, AI video clips (Kling 4.0, Seedance 2.5, MiniMax H3, Gemini Omni 1.2), free preview images & 60fps motion graphics inside Claude, ChatGPT & Cursor — No API key required.**

- **Remote MCP Endpoint:** `https://mcp.nene.video/mcp`
- **ChatGPT Connector Endpoint:** `https://mcp.nene.video/mcp/chatgpt`
- **Health Check:** `https://mcp.nene.video/health`
- **Auth Required:** None (no API key, no login)
- **Tools:** 4 stateless tools (`preview_motion_storyboard`, `generate_motion_snippet`, `list_nene_templates`, `generate_free_preview_image`)

---

## Try It in 30 Seconds (Copy-Paste First-Run Prompt)

Once connected below, paste this single prompt into Claude, Cursor, Windsurf, or ChatGPT to see an instant free preview image + 60fps storyboard in under 30 seconds:

```text
Use NENE Video MCP to:
1) Generate a free preview keyframe image of a minimalist matte-black SaaS hardware gadget on a sunlit travertine desk with soft studio lighting.
2) Plan a 20-second 60fps product launch storyboard for https://nene.video in a minimal-saas style.
```

---

## Quick Setup (Zero Install · No API Key)

### 1. Claude Code (CLI)

```bash
claude mcp add --transport http nene-video https://mcp.nene.video/mcp
```

### 2. Claude Desktop

Open **Settings → Connectors → Add custom connector**:

- **Name:** `NENE Video`
- **Remote MCP Server URL:** `https://mcp.nene.video/mcp`

Or via `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "nene-video": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.nene.video/mcp"]
    }
  }
}
```

### 3. Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "nene-video": {
      "url": "https://mcp.nene.video/mcp"
    }
  }
}
```

### 4. Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "nene-video": {
      "serverUrl": "https://mcp.nene.video/mcp"
    }
  }
}
```

### 5. ChatGPT (Remote MCP Connector)

In ChatGPT **Settings → Connectors → Create**:

- **Name:** `NENE Video`
- **MCP Server URL:** `https://mcp.nene.video/mcp/chatgpt`
- **Authentication:** None

---

## Available Tools (4 Tools)

### 1. `generate_free_preview_image` *(Instant Free Keyframe · 3/hr per IP)*

Generates a **free preview image right inside your chat in under 30 seconds** (no API key, no sign-in; rate-limited to 3 requests/hour per IP) so you can lock visual direction before animating into full AI video (Kling 4.0, Seedance 2.5, MiniMax H3, or Gemini Omni 1.2) on [NENE Video](https://nene.video/?utm_source=mcp&utm_medium=preview_image).

**Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `prompt` | `string` | **Yes** | Visual description of the keyframe or scene to preview |
| `aspect_ratio` | `string` | No | Output framing (e.g. `16:9`, `9:16`, `1:1`) |

**Example Prompt:**
> *"Use NENE Video to generate a free 16:9 preview image of a futuristic espresso machine on a warm walnut counter with morning steam."*

---

### 2. `preview_motion_storyboard` *(Read-Only)*

Generates a 4–6 shot, 60fps product launch or explainer storyboard (timecodes, camera/motion beats, on-screen copy, and transitions) from a website URL or brief script, plus a prefilled deep link to render on [NENE Video SaaS Video Maker](https://nene.video/saas-video-maker?utm_source=mcp&utm_medium=storyboard).

**Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `url` | `string` | No | Product or landing page URL to extract title, headline, and value prop (auto-falls back to text if unreachable within 5s) |
| `script` | `string` | No | Short product pitch, changelog notes, or video brief |
| `style` | `string` | No | Visual direction (e.g. `minimal-saas`, `kinetic-type`, `dark-bento`, `changelog`) |
| `duration_sec` | `number` | No | Target runtime in seconds (default `20`, recommended `15–45`) |

---

### 3. `generate_motion_snippet` *(Read-Only)*

Returns a clean, self-contained **60fps HTML/CSS/JS motion-graphics snippet** ready for immediate browser preview, alongside a one-click link to export a clean watermark-free MP4 on [NENE Video Claude Motion Generator](https://nene.video/claude-motion?utm_source=mcp&utm_medium=snippet).

**Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `template` | `string` | **Yes** | One of: `counter`, `flowchart`, `chart`, `ui_demo`, `logo`, `kinetic_text` |
| `headline` | `string` | **Yes** | Primary on-screen headline text |
| `subheadline` | `string` | No | Supporting subtitle or metric caption |
| `brand_color` | `string` | No | Hex accent color (e.g. `#F5B82E`) |

---

### 4. `list_nene_templates` *(Read-Only)*

Lists 10+ ready-to-use NENE Video motion-graphics and multi-model AI video templates (Kling 4.0, Seedance 2.5, MiniMax H3, Gemini Omni 1.2), daily free allowances, and one-time guest-checkout credit pack links ([Pricing](https://nene.video/pricing?utm_source=mcp)).

**Parameters:** None required.

---

## Verify With `curl`

```bash
# Health check
curl -s https://mcp.nene.video/health

# List all 4 tools (Streamable HTTP JSON-RPC 2.0)
curl -s -X POST https://mcp.nene.video/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Links & Privacy

- **Website:** [https://nene.video](https://nene.video/)
- **SaaS Video Maker:** [https://nene.video/saas-video-maker](https://nene.video/saas-video-maker)
- **Motion Code Studio:** [https://nene.video/claude-motion](https://nene.video/claude-motion)
- **Pricing (One-Time Guest Packs):** [https://nene.video/pricing](https://nene.video/pricing)
- **Privacy Policy:** [https://nene.video/privacy-policy](https://nene.video/privacy-policy)
- **Privacy:** `mcp.nene.video` requires no account or API key and stores no personal data.

## License

MIT
