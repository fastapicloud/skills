# FastAPI Cloud agent skills

Use these two skills with your coding agent to create FastAPI projects and manage apps on [FastAPI Cloud](https://fastapicloud.com/).

- [`fastapi-new`](fastapi-new/SKILL.md) creates a FastAPI project with `uv`.
- [`fastapicloud`](fastapicloud/SKILL.md) deploys apps, inspects logs, manages environment variables, connects services, and configures custom domains.

## Install

### Amp

```bash
amp skill add fastapicloud/skills
```

### Claude Code

Run these commands in Claude Code.

```text
/plugin marketplace add fastapicloud/skills
/plugin install fastapicloud@fastapicloud-skills
/reload-plugins
```

### Cursor and Grok Bot

In Cursor, run this command in chat to install the plugin from GitHub.

```text
/add-plugin https://github.com/fastapicloud/skills
```

For Grok Bot, check the [Cursor Marketplace](https://cursor.com/marketplace) for **FastAPI Cloud**.

### Grok Build

```bash
grok plugin install fastapicloud/skills --trust
```

### Codex and ChatGPT

Open the [FastAPI Cloud plugin](https://chatgpt.com/plugins/plugins_6a43d405a4c88191a1ffe835883d9119) and add it to Codex and ChatGPT.

## Use the skills

Both skills use [uv](https://docs.astral.sh/uv/getting-started/installation/). Make sure it's installed where your agent runs commands.

To start a new project, ask your agent something like this.

> Create a FastAPI project called my-app with Python 3.13.

Open `my-app/` or an existing FastAPI project in your agent. You can then ask it to deploy the app or help you troubleshoot it.

> Deploy this app to FastAPI Cloud and give me its URL.

> Check the build logs and tell me why the latest deployment failed.

You can also invoke a skill by name.

| Agent | Create a project | Deploy or manage an app |
| --- | --- | --- |
| Claude Code | `/fastapicloud:fastapi-new` | `/fastapicloud:fastapicloud` |
| Codex | `$fastapi-new` | `$fastapicloud` |

## FastAPI framework skills

You can also use [Library Skills](https://library-skills.io/) to install skills for the versions of FastAPI and other dependencies in your project. Run the command for your project from its root directory.

```bash
uvx library-skills        # Python projects
npx library-skills        # JavaScript and TypeScript projects
```

When prompted, choose the skill directory for your coding agent.

## License

The skills and plugin metadata are published under the MIT license.
