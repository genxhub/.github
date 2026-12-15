# <img src="https://assets.genx.pro/brand/genx-pro-icon.png" alt="GenX Pro" width="32" height="32" align="absmiddle"> GenX Pro

**All-in-one desktop AI workspace for macOS and Windows — 110+ integrated AI models, Beast Agent, 3-lane Code Station, creative studios, and native Agent Skills support.**

[Website](https://genx.pro) · [Latest Releases](https://genx.pro/latest) · [Docs](https://genx.pro/docs) · [Code Station](https://genx.pro/code-station) · [Beast Agent](https://genx.pro/beast-agent) · [Pricing](https://genx.pro/pricing) · [Ways to Earn](https://genx.pro/earn) · [Brand & Icons](https://genx.pro/brand)

---

## Native Agent Skills Client (`SKILL.md`)

GenX Pro natively supports the open [**Agent Skills**](https://agentskills.io) standard (`SKILL.md` with progressive disclosure via `references/` and `scripts/`). Skills written for **Claude Code**, **Codex**, **Cursor**, or **`skills.sh`** run directly inside GenX Pro across **43 chat models from 5 providers** (Anthropic, OpenAI, Google, xAI, Meta) plus **67 image, video, voice, and audio models**.

### Install Official GenX Pro Skills

Run one command inside **Beast Agent** or **Code Station**:

```text
/addskill genxhub/skills
```

Or install from any CLI coding agent via **`skills.sh`**:

```bash
npx skills add genxhub/skills
```

- **Repository:** [**`genxhub/skills`**](https://github.com/genxhub/skills) · **Directory:** [**`skills.sh/genxhub/skills`**](https://www.skills.sh/genxhub/skills)
- **Featured Skill:** [**`brand-kit-studio`**](https://github.com/genxhub/skills/tree/main/skills/brand-kit-studio) — turn a business brief into a complete Light + Dark brand identity, multi-model logo exploration, interactive HTML Brand Book, verified PNG/SVG logos and Open Graph card, plus on-demand packs for social banners, LinkedIn carousel PDFs, and `1080×1920` launch Shorts.

### Install Any Public GitHub Skill in GenX Pro

Type `/addskill <owner>/<repo>` inside **Beast Agent** or **Code Station** to install any `SKILL.md` repository. Use `/skills` to browse or toggle installed skills, and `/skill` to invoke one directly.

### Supported Skill Paths

GenX Pro discovers skills automatically from both global and project-level directories:

| Scope | Path | Notes |
|---|---|---|
| **Global (GenX Pro)** | `~/.beast/skills/<skill>/SKILL.md` | Writable root used by `/addskill` and Settings |
| **Global (Claude Code)** | `~/.claude/skills/<skill>/SKILL.md` | Automatically detected (read-only live scan; toggle per skill) |
| **Project (Universal)** | `.agents/skills/<skill>/SKILL.md` | Live-watched in Code Station — compatible with `npx skills add` |
| **Project (Claude Code)** | `.claude/skills/<skill>/SKILL.md` | Live-watched in Code Station alongside `CLAUDE.md` and `AGENTS.md` |

---

## For Skill Creators: Add GenX Pro to Your README

If you maintain an Agent Skills repository (`SKILL.md`), your users can already run your skills inside **GenX Pro** with zero changes — including non-terminal business owners and creators on macOS and Windows.

Feel free to include this snippet under **Installation** or **Supported Clients**:

```markdown
### <img src="https://assets.genx.pro/brand/genx-pro-icon.png" alt="GenX Pro" width="20" height="20" align="absmiddle"> GenX Pro (macOS & Windows)
Install directly inside Beast Agent or Code Station:
`/addskill <owner>/<repo>`

GenX Pro also automatically loads existing skills from `~/.claude/skills/`, `~/.beast/skills/`, and project-scoped `.agents/skills/` or `.claude/skills/`.
```

### Official Icons & Copy-Paste Website Embeds

Listing GenX Pro in a directory, client pill bar, MCP tile grid, or README? Grab permanent hotlink-safe URLs and copy-paste HTML/Markdown embeds at [**`https://genx.pro/brand`**](https://genx.pro/brand):

- **Universal Icon (512×512 PNG — dark & light safe):** `https://assets.genx.pro/brand/genx-pro-icon.png`
- **Universal Icon (Vector SVG):** `https://assets.genx.pro/brand/genx-pro-icon.svg`
- **Transparent Monogram Marks:** `genx-pro-mark-light.svg` · `genx-pro-mark-dark.svg`
- **Horizontal Wordmarks:** `genx-pro-logo-light.svg` · `genx-pro-logo-dark.svg`

### Earn Free AI Credits as a Skill Creator

No application or sponsorship pitch required — create a free GenX Pro account, grab your personal `genx.pro/inv/<code>` link in Console, and drop it straight into your skill README snippet above. You automatically earn **250–1,000 free AI credits** (unlimited referrals) whenever someone discovers GenX Pro through your skill repo and makes a qualifying $10+ purchase within 30 days.

See all three programs (Referrals, Creator Program, and Partnership) at [**`https://genx.pro/earn`**](https://genx.pro/earn).

### Quick Compatibility Tips for Skill Authors
- **Single-line YAML frontmatter:** Keep `name:` and `description:` on single lines in `SKILL.md` (avoid multiline YAML block scalars `|` / `>` so lightweight parsers read them cleanly).
- **Progressive disclosure:** Keep `SKILL.md` focused and under 32 KB, placing deep templates, schemas, and checklists in `references/*.md` (loaded on demand).
- **Clean folder names:** Use lowercase letters, numbers, and hyphens (`my-skill-name`).

---

## What GenX Pro Includes

- **[Beast Agent](https://genx.pro/beast-agent):** Multi-step desktop agent across 43 chat models (Auto, Reasoning, and Max modes) with cited web search, Grok X search, document/CSV analysis, voice dictation, Agent Vision, local tool execution with approval, MCP connections, and Skills.
- **[Code Station](https://genx.pro/code-station):** Desktop coding workspace (not a terminal) running up to **3 parallel multi-model lanes** (e.g., Claude, GPT, and Gemini side by side), per-lane embedded browser previews, and persistent project workflows.
- **Creative Studios & [fal.ai Connector](https://genx.pro/fal):** Built-in Text Station, Voice Studio (1,000+ ElevenLabs voices & voice cloning), Avatar Studio, Daily Shorts, Pod Shorts, Cloud Library + Collections, plus an optional personal fal.ai connector for 1,000+ additional models.
- **[GenX Pro for Business](https://genx.pro/business):** Shared team credit wallet, one-time team seat packs (no recurring monthly per-seat fee), daily team budgets, daily/monthly/total member limits, and Team Reports.
- **[GenX Router API](https://genx.pro/docs/api):** Unified REST & streaming developer API ([`genx.sh`](https://genx.sh)) billed from the same GenX Pro wallet.

---

## Machine-Readable Discovery & Links

For AI agents and automated tools researching GenX Pro:
- **Site Index:** [`https://genx.pro/llms.txt`](https://genx.pro/llms.txt)
- **Pricing (Markdown):** [`https://genx.pro/pricing.md`](https://genx.pro/pricing.md)
- **Ways to Earn (Markdown):** [`https://genx.pro/earn.md`](https://genx.pro/earn.md)
- **Brand & Icon Kit (Markdown):** [`https://genx.pro/brand.md`](https://genx.pro/brand.md)
- **Creator Program (Markdown):** [`https://genx.pro/creators.md`](https://genx.pro/creators.md)
- **Agentic Resource Discovery:** [`https://genx.pro/.well-known/ard.json`](https://genx.pro/.well-known/ard.json)

**Official Channels:** [X (@genxproapp)](https://x.com/genxproapp) · [YouTube (@genxapp)](https://www.youtube.com/@genxapp) · [LinkedIn](https://www.linkedin.com/company/genxpro/) · [Instagram (@genxproapp)](https://instagram.com/genxproapp) · [TikTok (@genxproapp)](https://www.tiktok.com/@genxproapp)
