# NENE Video MCP Server (`mcp.nene.video`)

**Can Claude make videos? Yes — connect NENE Video MCP for instant Claude Code video generation, AI video clips (Kling 4.0, Seedance 2.5, MiniMax H3, Gemini Omni 1.2), free preview images & 60fps motion graphics inside Claude, ChatGPT & Cursor — No API key required.**

- **Remote MCP Endpoint:** `https://mcp.nene.video/mcp`
- **ChatGPT Connector Endpoint:** `https://mcp.nene.video/mcp/chatgpt`
- **Health Check:** `https://mcp.nene.video/health`
- **Auth Required:** None (no API key, no login)
- **Tools:** 5 stateless tools (`remake_from_videomd`, `generate_free_preview_image`, `preview_motion_storyboard`, `generate_motion_snippet`, `list_nene_templates`)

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

## Available Tools (5 Tools)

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

Lists 10+ ready-to-use NENE Video motion-graphics and multi-model AI video templates (Kling 4.0, Seedance 2.5, MiniMax H3, Gemini Omni 1.2), free keyframe preview & 0-cr Quick Edit allowances, and pay-as-you-go $9.90+ one-time credit packs (No subscription · Credits never expire) ([Pricing](https://nene.video/pricing?utm_source=mcp)).

**Parameters:** None required.

---

### 5. `remake_from_videomd` *(Works with `rea-video` / `VIDEO.md` · Read-Only · 0-Compute)*

Turns any local **`VIDEO.md`** shot breakdown (extracted locally with open-source `rea-video`) or timeline shotlist into a structured **3-Track NENE Video One-Click Remake Plan** with zero compute cost:

1. **Opening / Keyframe Shots -> Free Preview Frame:** Ready-to-run `generate_free_preview_image` prompt ($0 inside MCP) + browser preview link.
2. **UI / Typography / Chart Shots -> 60fps HTML/CSS Snippets:** Inline self-contained 60fps HTML/CSS code ready to preview or export cleanly as 1080p MP4 / Transparent WebM on [NENE Claude Motion](https://nene.video/claude-motion?utm_source=mcp&utm_medium=readme).
3. **Cinema / 3D / Character Shots -> Prefilled AI Video Links:** Model-matched `https://nene.video/...` deep links with your shot prompts pre-filled (**No subscription · Pay-as-you-go from $9.90 · Credits never expire · 100% auto-refund on failure**).

**Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `video_md` | `string` | **Yes** | Markdown breakdown (`VIDEO.md` from `rea-video`) or shot timeline text |
| `brand_name` | `string` | No | Product or brand name to personalize snippets and video prompts |
| `brand_color` | `string` | No | Hex accent color (e.g. `#F5B82E` or `#6366F1`) |
| `preferred_model` | `string` | No | `auto`, `kling-4-0-flash`, `seedance-2-5`, `minimax-h3`, `gemini-omni-1-2-flash`, `veo-3-1`, `grok-imagine-video-1-5`, or `ai-character-swap` |

---

## Works with `rea-video` (`VIDEO.md` -> One-Click NENE Remake)

If you reverse-engineer a reference viral video locally using [`rea-video`](https://github.com/topics/rea-video) into `VIDEO.md`, you can feed that breakdown straight into `nene-video-mcp` without writing boilerplate prompts:

```text
Take this VIDEO.md shot breakdown and call nene-video remake_from_videomd for brand "AcmeCloud" (#F5B82E):

| Shot | Timecode | Type | Visual |
| 1 | 00:00-00:02 | Keyframe Cover | Matte black AI hardware module on dark slate |
| 2 | 00:02-00:06 | UI Dashboard 60fps | Crisp ARR counter climbing from $0 to $120K MRR |
| 3 | 00:06-00:11 | AI Camera Orbit | Smooth 360 dolly around glowing amber chip with native stereo audio |
```

`remake_from_videomd` automatically outputs:
- Your **$0 opening keyframe preview call** (`generate_free_preview_image`)
- Standalone **60fps HTML/CSS motion code** for UI/stat beats
- **Pre-filled `https://nene.video/` studio links** for cinema AI shots (No subscription · Pay-as-you-go from $9.90 · Credits never expire)

---

## Verify With `curl`

```bash
# Health check
curl -s https://mcp.nene.video/health

# List all 5 tools (Streamable HTTP JSON-RPC 2.0)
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

