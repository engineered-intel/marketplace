# engineered-intel Claude Code Marketplace

The official plugin marketplace for the **engineered-intel** organization. This repository is the single discovery catalog for all Claude Code plugins published by Engineered Intel.

---

## Available Plugins

| Plugin | Version | Purpose |
|---|---|---|
| [etl-onboarding-pipeline](https://github.com/engineered-intel/etl-onboarding-pipeline) | v1.1.0 | AI-governed ETL onboarding runtime for source-to-target data onboarding |
| [dev-environment-bootstrap](https://github.com/engineered-intel/dev-environment-bootstrap) | v0.1.0 | Developer environment bootstrap — workstation readiness, Git setup, product environment setup |

---

## Add This Marketplace to Claude Code

Run once per machine to register all engineered-intel plugins for discovery:

```bash
/plugin marketplace add https://github.com/engineered-intel/marketplace
```

After adding the marketplace, all available plugins appear in your Claude Code plugin browser.

---

## Install a Plugin

### Option A — From the marketplace (after adding above)

```bash
/plugin install etl-onboarding-pipeline
/plugin install dev-environment-bootstrap
```

### Option B — Direct install from GitHub

```bash
/plugin install https://github.com/engineered-intel/etl-onboarding-pipeline
/plugin install https://github.com/engineered-intel/dev-environment-bootstrap
```

### Option C — Local plugin directory (pilot / development)

Load a plugin in-place from a local clone — no install needed:

```bash
claude --plugin-dir /path/to/etl-onboarding-pipeline
claude --plugin-dir /path/to/dev-environment-bootstrap
```

Use this during active development of a plugin before publishing a new version.

---

## Use a Plugin's Skills

After installing, invoke a skill by name in Claude Code:

```
Use the run-onboarding-pipeline skill.
Engagement repo: /path/to/def-abc-engin
```

```
Use the setup-product skill.
Engagement repo: /path/to/def-abc-engin
```

Each plugin's `README.md` lists its available skills and how to invoke them.

---

## Plugin Compatibility

| Plugin | Claude Code version | Model tier |
|---|---|---|
| etl-onboarding-pipeline | Any | Standard / Reasoning |
| dev-environment-bootstrap | Any | Any |

---

## For Plugin Authors

To register a new plugin in this marketplace:

1. Build your plugin with a `.claude-plugin/plugin.json` at its root (see [Claude Code plugin docs](https://code.claude.com/docs/en/plugins))
2. Open a PR to this repo adding your plugin entry to `.claude-plugin/marketplace.json`
3. Once merged, your plugin is discoverable by all members of the engineered-intel org

### marketplace.json entry format

```json
{
  "name": "your-plugin-name",
  "description": "One sentence — what the plugin does",
  "version": "x.y.z",
  "source": "https://github.com/engineered-intel/your-plugin-repo",
  "author": {
    "name": "Your Name",
    "email": "your@email.com"
  }
}
```

### Plugin requirements

- `.claude-plugin/plugin.json` present with `name`, `version`, `description`, `skills`
- Skills declared under `./skills/<skill-name>/SKILL.md`
- Plugin README documents available skills and invocation patterns
- Versioned releases via git tags

---

## Repository Structure

```
marketplace/
  .claude-plugin/
    marketplace.json    ← org plugin catalog (this file drives /plugin marketplace add)
  README.md             ← this file
```

---

## Governance

This marketplace is maintained by the **engineered-intel** platform team. Plugin authoring standards are defined within each plugin's own repository. Questions or plugin submissions: open an issue or PR in this repo.
