# Development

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

Each skill is an immediate child of the repository root so Amp can install the repository without a subpath. Claude, Cursor, and Grok Build use explicit paths in their manifests to load those same directories. The release builder copies them into Codex's required `skills/` directory without changing their contents.

## Edit the skills

- Edit [fastapi-new/SKILL.md](fastapi-new/SKILL.md) in this repository.
- Edit `fastapicloud/SKILL.md` and `fastapicloud/references/` in [fastapi-cloud-cli](https://github.com/fastapilabs/fastapi-cloud-cli/tree/main/src/fastapi_cloud_cli/.agents/skills/fastapicloud). Keep [fastapicloud/agents/openai.yaml](fastapicloud/agents/openai.yaml) in this repository.

The [Sync FastAPI Cloud skill](.github/workflows/sync-fastapicloud.yml) workflow checks the latest CLI release daily. It opens or updates a pull request for any changes to the skill and its references, including deleted files. You can also run it manually from GitHub Actions on `main`.

## Build and validate

Run these commands from the repository root with [uv](https://docs.astral.sh/uv/getting-started/installation/). The validation and packaging scripts require Python 3.14 or newer.

```bash
uvx ruff check .
uv run --no-project --with "pytest>=8,<10" --with "pyyaml>=6,<7" --with "typer>=0.26.1" python -m pytest --strict-config --strict-markers
uv run scripts/validate.py --source

python scripts/build.py codex dist/codex
uv run scripts/validate.py codex dist/codex
uv run scripts/package_release.py dist/releases
```

Build commands refuse to write into non-empty output directories. Release ZIPs are deterministic and accompanied by `SHA256SUMS`.

## Releases

The Latest Changes GitHub App records merged pull request titles in [release-notes.md](release-notes.md). Do not edit `## Latest Changes` manually.

1. Run the **Prepare Release** workflow and choose patch, minor, or major.
2. Merge the generated release pull request.
3. Review and publish the draft GitHub release.
4. Publishing attaches the OpenAI ZIP and its checksum to the release.

### Publish marketplace updates

Update the external marketplaces separately after the GitHub release is public.

1. Confirm `fastapicloud-openai-<version>.zip` and `SHA256SUMS` are attached to the GitHub release.
2. For Cursor and Grok Bot, submit a new listing or update the existing listing at the [Cursor Marketplace publisher](https://cursor.com/marketplace/publish). Marketplace updates are reviewed before they become available.
3. For Codex and ChatGPT, create or update the plugin at the [OpenAI plugin platform](https://platform.openai.com/plugins) and upload the release ZIP.
4. To publish in Grok Build's official catalog, follow [xAI's contribution guide](https://github.com/xai-org/plugin-marketplace/blob/main/CONTRIBUTING.md) to add or update the plugin entry. Pin the release commit, regenerate and validate the index, and open a pull request.
5. Test the [installation instructions](README.md#install) for Amp, Claude Code, and Grok Build against the released `main` branch.
