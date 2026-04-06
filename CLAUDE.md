# XO Connect Skill

Claude Code skill for integrating XO wallet into web applications via the `xo-connect` npm package.

**What it does:** Gives any Claude Code agent full knowledge of xo-connect's API, installation, configuration, and usage patterns so they can implement XO wallet integration without reading docs.

**Skill file:** `SKILL.md`

## Installing This Skill

Copy or symlink `SKILL.md` into `~/.claude/skills/xo-connect/SKILL.md`:

```bash
mkdir -p ~/.claude/skills/xo-connect
cp SKILL.md ~/.claude/skills/xo-connect/SKILL.md
```

## Key Decisions

- **Skill over plugin:** A skill is the right format — xo-connect is a client-side npm library, not an API service needing MCP tools. The skill provides context and code patterns, not server-side tool calls.
- **ethers.js v5 only:** xo-connect requires ethers ^5.7.2. The skill documents v5 patterns. If ethers v6 support is added upstream, update the integration section.
- **All code examples use TypeScript:** Matches typical dApp development. Works as-is in JS too.
