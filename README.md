# LucidEye

LucidEye casts a second, clearer gaze over technical work. It is a Claude Code
plugin for adversarial artifact review and evidence-based specification review,
packaging two complementary skills:

- `impl-review` audits technical specifications and design documents before
  implementation, including project alignment, security, liveness, and
  implementation-readiness checks.
- `review-me` reviews specs, plans, ADRs, and implementations from multiple
  adversarial angles and returns a clear verdict.

The plugin contains prompt-based skills only. It installs no hooks, MCP
servers, background services, or executable scripts.

## Install

Add the marketplace:

```text
/plugin marketplace add ShinewineW/lucideye
```

Install the plugin:

```text
/plugin install lucideye@shinewine-plugins
/reload-plugins
```

## Use

Invoke either skill directly:

```text
/lucideye:impl-review path/to/spec.md
/lucideye:review-me path/to/artifact.md
```

Claude may also select a skill automatically when the request matches its
description.

`review-me` includes an optional cross-model escalation workflow that can call
the locally installed Codex CLI. The skill requires explicit authorization
before every external CLI invocation and continues without it when escalation
is declined.

## Local development

Load the repository directly as a plugin:

```bash
claude --plugin-dir .
```

Validate the plugin and marketplace manifests:

```bash
claude plugin validate . --strict
```

For a complete installation-path test, add this checkout as a local marketplace
and install the plugin:

```bash
claude plugin marketplace add .
claude plugin install lucideye@shinewine-plugins
```

## Compatibility

The `agents/openai.yaml` files are optional Codex interface metadata. Claude
Code ignores them while loading the skills, so the same skill directories can
be used across both environments.

## License

MIT

## Privacy

LucidEye and its author do not collect, store, track, sell, or receive user
data. See the [Privacy Policy](PRIVACY.md) for details.
