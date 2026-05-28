# WordPress Design Kit

## Quick install

```bash
git clone https://github.com/your-repo/wordpress-design-kit.git
cd wordpress-design-kit
bash setup.sh
```

The setup script walks you through everything:
1. Checks prerequisites (Node.js, npx)
2. Installs Impeccable design skills into Claude Code
3. Configures the WordPress MCP connection (asks for your site URL, username, and Application Password)
4. Copies design files into your project
5. Prints a summary of what was installed and what you can customize

## Manual install

If you'd rather set things up yourself:

### Step 1: Copy files

```
your-project/
├── CLAUDE.md        ← design rules (Material Design + Impeccable + WordPress blocks)
├── .mcp.json        ← WordPress MCP connection
├── theme.json       ← into your theme directory
├── tokens.css       ← into your theme directory
├── prompts.md       ← reference while you work
```

### Step 2: Install Impeccable

```bash
npx impeccable skills install
```

This adds 17 design commands and 7 reference files to Claude Code.

### Step 3: Configure MCP

Generate a WordPress Application Password at **WordPress Admin → Users → Profile → Application Passwords**, then edit `.mcp.json` with your credentials.

### Step 4: Build

```bash
cd your-project
claude
```

Use any prompt from `prompts.md`.

## What this kit wires together

Three systems working together:

1. **Google Material Design** (m3.material.io) owns the design rules. 8dp grid, responsive breakpoints, type scale, color system, motion guidelines.

2. **Impeccable** (impeccable.dev) owns the audit. 27 detection patterns across 6 categories (AI slop, typography, color, layout, motion, quality). Catches what the eye misses before anything ships.

3. **WordPress MCP** (@mangerik/wordpress-mcp) owns the connection. 96 tools for building directly in WordPress with Gutenberg blocks. No raw HTML. Nothing breaks.

Your AI reads CLAUDE.md and follows Material Design rules, builds with WordPress blocks through MCP, and you run Impeccable to audit before shipping.

## Prerequisites

- Node.js 18+
- WordPress 5.6+ (self-hosted, HTTPS)
- Claude Code or OpenAI Codex

## Troubleshooting

**MCP connection fails:** WordPress must use HTTPS. Application Passwords don't work over plain HTTP unless on `.local` or `.test`.

**Claude Code ignores CLAUDE.md:** File must be in the project root where you run Claude Code.

**Blocks don't render:** Make sure you're using core blocks (core/group, core/columns, etc.), not raw HTML. CLAUDE.md enforces this.

**Spacing looks wrong:** Check that CSS uses token variables (`var(--space-16)`), not hardcoded values. Run `npx impeccable detect .`.

**Animations are slow:** Install AirLift (wordpress.org/plugins/airlift/) or lazy-load animation scripts.
