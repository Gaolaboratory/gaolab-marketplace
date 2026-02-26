# Gaolab Marketplace

A curated collection of Claude Code skills, agents, and tools.

## Structure

```
gaolab-marketplace/
├── skills/          # Claude Code skills
│   └── fastcode/    # Repository-level code understanding
├── agents/          # Custom agents
└── tools/           # Utility tools
```

## Skills

### [fastcode](./skills/fastcode/)

Token-efficient repository-level code understanding powered by FastCode from HKUDS.

**Features:**
- 3-4x faster than Cursor/Claude Code
- 44-55% cost reduction
- Multi-repository support
- Hybrid retrieval (semantic + keyword + graph-based)
- Multi-turn dialogue with context persistence

**Install:**
```bash
mkdir -p ~/.claude/skills/fastcode
cp skills/fastcode/SKILL.md ~/.claude/skills/fastcode/
```

## Adding Skills to Claude Code

1. Copy the skill folder to `~/.claude/skills/<skill-name>/`
2. Ensure the skill file is named `SKILL.md`
3. Restart Claude Code or start a new session

## Contributing

Contributions are welcome! Please submit pull requests with:
- A clear `SKILL.md` file following the skill format
- A `skill.json` metadata file
- Documentation in the skill description

## License

MIT License
