# agent-skills

These are skills for coding agents such as Claude Code and Codex. A skill is a folder with a `SKILL.md` file that tells the agent how to do one kind of work. Each top-level folder in this repository is one skill, and it works without the others.

## Skills

| Skill | What it does |
|---|---|
| [`moonshot`](./moonshot) | Turns a rough, ambitious request into a one-screen card and a full plan. It starts work only after you say go. |
| [`restate`](./restate) | Says back your goals and your problem in your voice, so you can see whether the agent understood you. |
| [`finish-line`](./finish-line) | Writes a short "done means" contract before the work starts. |

If you are new here, start with `moonshot`.

## Install

The [`skills`](https://github.com/vercel-labs/skills) command installs a skill into the agents that you choose:

```bash
npx skills add 13paras/agent-skills --skill moonshot
```

To see every skill before you install one, run this command:

```bash
npx skills add 13paras/agent-skills --list
```

You can also install a skill by hand. Copy its folder into the skills folder of your agent. For Claude Code, that folder is `~/.claude/skills`.

## Use

Type the name of the skill, and then your request:

```text
/moonshot make our checkout page faster and better looking
```

Codex uses `$moonshot` in place of `/moonshot`.

## Add a skill

1. Create a top-level folder with the name of the skill.
2. Add a `SKILL.md` file with a `name` and a `description` at the top.
3. Put any references, scripts, or examples for that skill in the same folder.
4. Add a row to the table above.

## License

[MIT](./LICENSE)
