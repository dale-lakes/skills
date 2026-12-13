# skills

Personal collection of [Agent Skills](https://agentskills.io) for AI coding agents.

## Install

Install all skills in this repository:

```bash
npx skills add dale-lakes/skills
```

Install a single skill:

```bash
npx skills add dale-lakes/skills --skill neon-sol-swarm
npx skills add dale-lakes/skills --skill neon-astra-swarm
```

Install globally (available across all projects):

```bash
npx skills add dale-lakes/skills -g
```

Or install manually by copying a folder from [`skills/`](./skills) into your project's `.agents/skills/` directory or your global `~/.agents/skills/` directory.

## Available Skills

| Skill | Description |
| --- | --- |
| [`neon-sol-swarm`](./skills/neon-sol-swarm/SKILL.md) | Plan and review changes with Gemini 4 Neon (High) while delegating parallel implementation to Codex GPT-6.2 Sol Ultrafast workers via T3 Code `delegate_task`. |
| [`neon-astra-swarm`](./skills/neon-astra-swarm/SKILL.md) | Plan and review changes with Gemini 4 Neon (High) while delegating parallel implementation to Codex GPT-6.3 Astra Fast workers via T3 Code `delegate_task`. |

## License

[MIT](./LICENSE)
