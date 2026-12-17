# FastAPI Cloud (Codex plugin)

This plugin is built from [fastapicloud/skills](https://github.com/fastapicloud/skills).

- Use `$fastapi-new` to create a FastAPI project.
- Use `$fastapicloud` to deploy and manage apps, inspect logs, configure
  environment variables and domains, and connect services.

## Contents

- `.codex-plugin/plugin.json` contains the plugin manifest.
- `skills/` contains the FastAPI Cloud skills and their Codex metadata.
- `assets/` contains the plugin logo.

## Validate

From the [skills repository](https://github.com/fastapicloud/skills) at the
matching release tag, run the validator on the extracted plugin directory.

```bash
uv run scripts/validate.py codex /path/to/extracted/plugin
```

The plugin is published under the MIT license.
