# awd-skills

Public agent skills from [andrewwebber.dev](https://andrewwebber.dev). Each skill ships two ways, same artifact.

## Install

**Claude Code marketplace (2.1.224+):**

```
/plugin marketplace add ninjaforhire/awd-skills
/plugin install <skill-name>
```

**Any agent, one paste:** every skill has a landing page at `andrewwebber.dev/skills/<name>` with an install prompt you paste into Claude Code, Codex, Copilot, or Gemini CLI. The agent downloads the zip, checks the SHA-256 against `SHA256SUMS`, and installs it into your skills directory.

## Layout

| Path | What |
|---|---|
| `skills/<name>/` | Skill source (browse and read before you install) |
| `dist/<name>-vX.Y.Z.zip` | Release artifact |
| `SHA256SUMS` | Checksums for every zip |
| `.claude-plugin/marketplace.json` | Marketplace index |

## Skills

| Skill | What it does | Landing page |
|---|---|---|
| ccupdate | Update Claude Code, then walk every release since your last review as an interactive adoption session | [andrewwebber.dev/skills/ccupdate](https://andrewwebber.dev/skills/ccupdate) |

## Verify a download

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

MIT licensed. Issues and PRs welcome.
