# agent-skills

Skills I use with AI coding agents for DevOps and cloud security work. Each one is a folder you can drop into your agent, and each one comes from something I wrote about on [aakash.nullcloud.in](https://aakash.nullcloud.in/blog/) or built as a [Fix It lab](https://aakash.nullcloud.in/lab/).

Why this exists: AI is quick at going through a lot of files, and it catches the silly mistakes. It also "fixes" things the wrong way when you don't tell it what good looks like, like turning off a failing security scan to get a green build. These skills tell the agent what good looks like, and they all work the same way:

- **Dry run first.** The skill reads and reports. It doesn't change anything until you say which fixes you want.
- **It says what a fix can break**, so you can decide.
- **It never does the risky part for you**: no pushing images, changing cloud settings or rotating secrets. It gives you the command and you run it.

You still need to know enough to say no to a bad suggestion. The linked post for each skill covers that.

## Skills

| Skill | What it checks | Post | Lab |
| --- | --- | --- | --- |
| [container-security-audit](container-security-audit/) | Dockerfiles, image scanning, CI scan gates, registry scanning, and runtime settings in Compose and Kubernetes | [Image scanning that doesn't flood your team](https://aakash.nullcloud.in/blog/image-scanning-without-the-noise/) | [We switched to slim](https://aakash.nullcloud.in/lab/slim-image-cves/) |

## Using a skill

Every skill folder follows the [Agent Skills](https://agentskills.io/specification) format: a `SKILL.md` with a name and description at the top, plus optional `references/` files the agent reads only when it needs them. Copy the folder into the place your agent looks for skills:

| Agent | Project (this repo only) | Your user (every project) |
| --- | --- | --- |
| Claude Code | `.claude/skills/<skill>/` | `~/.claude/skills/<skill>/` |
| Most other agents that support Agent Skills | `.agents/skills/<skill>/` | `~/.agents/skills/<skill>/` |

For example, for Claude Code on your user:

```bash
git clone https://github.com/Aakash788/agent-skills.git
mkdir -p ~/.claude/skills
cp -r agent-skills/container-security-audit ~/.claude/skills/
```

Then ask the agent in plain words ("audit the containers in this repo"), or call the skill by name.

If your tool doesn't support skills, every skill also has a `PROMPT.md`. Paste it into the chat with the files it asks for.

Each skill's own README has the details.

## License

MIT
