<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./rulelabs-slogan-couleur-sur-sombre.svg">
  <img alt="RuleLabs: Open tools for explainable decisions." src="./rulelabs-slogan-couleur-sur-clair.svg" height="72">
</picture>

RuleLabs builds open source tools for decisions you can explain. Rules
decide, the same input always gives the same answer, and every decision
comes with a trace of why.

### sinmonto

**Explainable, deterministic decisions in pure Python.** An event-driven
decision engine with zero runtime dependencies. LLMs propose; your rules
decide. Typical uses: guardrails for the tool calls of AI agents, security
and access policies, operations and IoT alerts, e-commerce or payment rules.

```bash
pip install sinmonto
```

[Website and playground](https://sinmonto.pages.dev/) ·
[GitHub](https://github.com/RuleLabs/sinmonto) ·
[PyPI](https://pypi.org/project/sinmonto/) ·
[llms.txt](https://sinmonto.pages.dev/llms.txt)

### Connectors

| Package | What it does |
|---|---|
| [`sinmonto-sqlite`](https://pypi.org/project/sinmonto-sqlite/) | Durable context and fact stores on SQLite |
| [`sinmonto-cli`](https://pypi.org/project/sinmonto-cli/) | The `sinmonto` command: JSON events in, JSON decisions out |
| [`sinmonto-mcp`](https://pypi.org/project/sinmonto-mcp/) | A guard for AI agent tool calls over MCP: allow, deny or require approval, with an audit trace |

Source: [RuleLabs/sinmonto-connectors](https://github.com/RuleLabs/sinmonto-connectors)

### How we build

- **Free software:** Apache-2.0, and it stays free.
- **Effects are data:** rules describe what should happen; your application
  does it.
- **Nothing hidden:** every evaluated condition, true or false, is in the
  trace.

---

[@__rulelabs on X](https://x.com/__rulelabs) ·
[Security policy](https://github.com/RuleLabs/sinmonto/security/policy)
