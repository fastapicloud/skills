# FastAPI Cloud agent skills

This repository distributes two skills for Amp, Claude Code, Codex, ChatGPT,
Cursor, Grok Bot, and Grok Build.

- `fastapi-new` creates a new FastAPI project.
- `fastapicloud` deploys and manages apps on FastAPI Cloud.

## Repository layout

```text
fastapi-new/SKILL.md
fastapicloud/SKILL.md
fastapicloud/references/
.claude-plugin/                 # Direct Claude Code plugin and marketplace
.cursor-plugin/                 # Cursor and Grok Bot marketplace plugin
.grok-plugin/                   # Direct Grok Build plugin
src/plugins/codex/              # Codex archive metadata
```

Edit `fastapicloud/SKILL.md` and `fastapicloud/references/` in
[fastapi-cloud-cli](https://github.com/fastapilabs/fastapi-cloud-cli/tree/main/src/fastapi_cloud_cli/.agents/skills/fastapicloud).
Keep `fastapicloud/agents/openai.yaml` here.

The **Sync FastAPI Cloud skill** workflow checks the latest CLI release daily.
It opens or updates a pull request for any changes, including deleted references.
You can also run it manually from GitHub Actions.

Each skill is an immediate child of the repository root so Amp can install the
repository without a subpath. Claude, Cursor, and Grok Build use explicit paths
in their manifests to load those same directories. The release builder copies
them into Codex's required `skills/` directory without changing their contents.

## Install

### Amp

```bash
amp skill add fastapicloud/skills
```

### Claude Code

```bash
/plugin marketplace add fastapicloud/skills
/plugin install fastapicloud@fastapicloud-skills
/reload-plugins
```

Claude can select a skill automatically. To invoke one explicitly, use
`/fastapicloud:fastapi-new` to create a project or `/fastapicloud:fastapicloud`
to deploy and manage an app.

### Cursor and Grok Bot

In Cursor, run this command in chat to install the plugin from GitHub.

```text
/add-plugin https://github.com/fastapicloud/skills
```

For Grok Bot, check the [Cursor Marketplace](https://cursor.com/marketplace)
for **FastAPI Cloud**.

### Grok Build

```bash
grok plugin install fastapicloud/skills --trust
```

### Codex and ChatGPT

Open the [FastAPI Cloud plugin](https://chatgpt.com/plugins/plugins_6a43d405a4c88191a1ffe835883d9119)
and add it to Codex and ChatGPT.

## FastAPI framework skills

After creating a project, install the framework and dependency-specific skills
provided by the installed packages:

```bash
uvx library-skills        # Python projects
npx library-skills        # JavaScript and TypeScript projects
```

When prompted, choose the skill directory for the active coding agent.

## Build and validate

The tooling is Python-based and uses uv for isolated dependencies.

```bash
uvx ruff check .
uv run --no-project --with "pytest>=8,<10" --with "pyyaml>=6,<7" \
  --with "typer>=0.26.1" \
  python -m pytest --strict-config --strict-markers
uv run scripts/validate.py --source

python scripts/build.py codex dist/codex
uv run scripts/validate.py codex dist/codex
uv run scripts/package_release.py dist/releases
```

Build commands refuse to write into non-empty output directories. Release ZIPs
are deterministic and accompanied by `SHA256SUMS`.

## Releases

The release flow mirrors `fastapilabs/fastapi-cloud-cli`. The Latest Changes
GitHub App records merged pull request titles in `release-notes.md`; do not edit
`## Latest Changes` manually.

1. Run the **Prepare Release** workflow and choose patch, minor, or major.
2. Merge the generated release pull request.
3. Review and publish the draft GitHub release.
4. Publishing attaches the OpenAI ZIP and its checksum to the release.

### Publish marketplace updates

Publishing the GitHub release does not update external marketplaces. After the
release is public:

1. Confirm `fastapicloud-openai-<version>.zip` and `SHA256SUMS` are attached to
   the GitHub release.
2. For Cursor and Grok Bot, submit a new listing or update the existing listing
   at the [Cursor Marketplace publisher](https://cursor.com/marketplace/publish).
   Marketplace updates are reviewed before they become available.
3. For Codex and ChatGPT, create or update the plugin at the
   [OpenAI plugin platform](https://platform.openai.com/plugins) and upload the
   release ZIP.
4. To publish in Grok Build's official catalog, follow
   [xAI's contribution guide](https://github.com/xai-org/plugin-marketplace/blob/main/CONTRIBUTING.md)
   to add or update the plugin entry. Pin the release commit, regenerate and
   validate the index, and open a pull request.
5. Smoke-test the Amp, Claude Code, and Grok Build install commands above from
   the released `main` branch.

The skills and plugin metadata are published under the MIT license.
