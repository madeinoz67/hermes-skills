# Hermes Skills

Reusable skills for [Hermes Agent](https://hermes-agent.nousresearch.com) — subject-matter expert workflows that can be loaded at runtime.

## Skills

| Skill | Category | Description |
|-------|----------|-------------|
| [unifi-network-engineer](skills/devops/unifi-network-engineer/SKILL.md) | devops | Deploy, manage, and maintain Ubiquiti UniFi networks via the UniFi MCP. |

## Usage

Load a skill in Hermes Agent:

```
/skill unifi-network-engineer
```

Skills are also auto-loadable via cron job `skills` parameter and profile configuration.

## Adding Skills

New skills go in `skills/<category>/<name>/SKILL.md`. See an existing skill for frontmatter conventions.

## License

MIT
