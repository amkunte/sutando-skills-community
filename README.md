# sutando-skills-community

Community skills for [Sutando](https://github.com/sonichi/sutando) — self-contained, standalone skills that work against any checkout.

## What belongs here

A skill belongs in this repo (not the main Sutando repo) if it:
- Ships its own scripts/prompts and does **not** import from `src/` or other skills
- Works against any Sutando checkout without modification
- Is general enough to be useful to other Sutando users

Coupled skills (those that import from `src/`, modify core files, or depend on specific features) belong in the main repo via a PR to [sonichi/sutando](https://github.com/sonichi/sutando).

## Structure

Each skill lives in its own directory:

```
<skill-name>/
  SKILL.md          # Skill description, usage, options
  scripts/          # Python/bash scripts the skill invokes
  scan-prompt.md    # (optional) Agent prompt for on-demand use
  state/            # (gitignored) Runtime state
```

## How to install a skill

Copy (or symlink) the skill directory into `~/.claude/skills/`:

```bash
cp -r <skill-name> ~/.claude/skills/
# or
ln -s /path/to/sutando-skills-community/<skill-name> ~/.claude/skills/<skill-name>
```

## How to contribute

1. Fork this repo
2. Add your skill in its own directory following the structure above
3. Test it against a fresh Sutando checkout
4. Open a PR — include a short description of what the skill does and what Sutando infrastructure it uses (Gmail MCP, Calendar MCP, etc.)

## Skills

| Skill | Description |
|-------|-------------|
| *(coming soon — see open PRs)* | |
