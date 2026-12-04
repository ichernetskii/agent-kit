# agent-kit

Personal skills for AI coding agents, in the open [Agent Skills](https://agentskills.io) format.
Install the plugin in Claude Code or Codex, or use individual skills in Antigravity and GitHub Copilot.

## Install

Claude Code:

```bash
claude plugin marketplace add ichernetskii/agent-kit
claude plugin install agent-kit@ichernetskii
```

Codex:

```bash
codex plugin marketplace add ichernetskii/agent-kit
codex plugin add agent-kit@ichernetskii
```

For Antigravity or GitHub Copilot, copy the skill folders you want from this repository into `.agents/skills/` in your target project. For example, Simplify's entry point will be `.agents/skills/simplify/SKILL.md`. [Antigravity skill locations](https://antigravity.google/docs/skills) · [Copilot skill locations](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)

## Skills

- [`simplify`](skills/simplify/SKILL.md) makes an answer or draft easier to understand in the reader's language. Ask “Can you explain that in plain language?” or “Объясни проще.” In Claude Code, you can also run `/agent-kit:simplify`.
- [`commit-message`](skills/commit-message/SKILL.md) returns ready-to-copy text for the staged changes, or for all changes if nothing is staged. Ask for a Conventional Commit message or run `/agent-kit:commit-message` in Claude Code. Options include `lang=ru`, `source=staged|all`, `body=none|always` and `variants=3`.
- [`council-cc`](skills/council-cc/SKILL.md) runs only in Claude Code. Codex and two Claude agents answer a question independently, critique each other anonymously, and a Claude chair delivers the verdict. Run `/agent-kit:council-cc <question>` or check the setup with `/agent-kit:council-cc --check`. The skill offers to set up the [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc).
- [`polish`](skills/polish/SKILL.md) polishes English text or translates it from Russian. Invoke it by name, for example `/agent-kit:polish <text>` in Claude Code. Add `--rewrite` (`-r`) for a free rewrite.

## License

[MIT](LICENSE)
