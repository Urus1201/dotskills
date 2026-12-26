# dotskills

My personal [Agent Skills](https://agentskills.io): reusable `SKILL.md` workflows for
Claude Code, Codex, and other AI coding agents. Like dotfiles, but for what my agents know.

## Layout

Each skill is a folder at the repo root:

```
dotskills/
└── <skill-name>/
    ├── SKILL.md        # required: frontmatter (name, description) + instructions
    └── ...             # optional supporting files (scripts, references)
```

## Using these skills

Clone the repo, then link the skills you want into your agent's personal skills folder
(`~/.claude/skills/` for Claude Code, `~/.agents/skills/` for other compatible agents).

Windows (directory junction, no admin needed):

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\<skill-name>" -Target "<clone>\<skill-name>"
```

macOS / Linux:

```bash
ln -s "<clone>/<skill-name>" ~/.claude/skills/<skill-name>
```

Linked skills pick up edits immediately; run `git pull` to update.
