# RedBlueSkills

**138 security playbooks for AI coding agents. Every attack comes with its defense.**

[![Validate](https://github.com/praneeth132006/RedBlueSkills/actions/workflows/validate.yml/badge.svg)](https://github.com/praneeth132006/RedBlueSkills/actions/workflows/validate.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/praneeth132006/RedBlueSkills/main/site/badges/skills.json)](INDEX.md)
[![Validated](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/praneeth132006/RedBlueSkills/main/site/badges/validated.json)](COVERAGE.md)
[![Pairs](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/praneeth132006/RedBlueSkills/main/site/badges/pairs.json)](INDEX.md)
[![npm](https://img.shields.io/badge/npm-redblueskills-c4362a)](https://www.npmjs.com/package/redblueskills)

Tell Claude Code "attack my application" and it reviews the code in your project, then writes up what it found with the file and line. Each of the 69 attack skills is linked to a defense skill that detects or fixes the same problem.

```bash
git clone https://github.com/praneeth132006/RedBlueSkills.git
cd RedBlueSkills
node bin/cli.js init --dest /path/to/your/project/.claude/skills/redblueskills
```

Then open your agent in that project and say `attack my application`. It asks you to confirm you're allowed to test the app before it starts.

Covers web apps, APIs, cloud, CI/CD, mobile, networks and LLM apps. 73 of the 138 skills have been run against a named test target, and [INDEX.md](INDEX.md) shows which ones.

<!-- STATS:BEGIN -->
| skills | red↔blue pairs | validation stamps | catalog surfaces |
|:--:|:--:|:--:|:--:|
| **138** | **69** | **73** (53%) | **7** |

<sub>Counts generated from `catalog.json` by `tools/build_catalog.py` — never hand-edited. CI fails if this table drifts.</sub>
<!-- STATS:END -->

| Principle | What it means here |
|---|---|
| 🤖 **Agent-native** | Every skill is an executable `SKILL.md` with a machine-readable header — loadable by Claude Code and other agents, not just human-readable notes. |
| 🔗 **Paired red ↔ blue** | Every offensive technique links to its detection/defense counterpart, and CI enforces the pairing is bidirectional. Offense you can't detect doesn't ship. |
| ✅ **Validated & provenanced** | Validated skills record a target, validator, and date. Other skills remain reviewed; metadata does not certify a live application. |
| 🛠️ **Tooled** | A schema validator, catalog generator, and test suite gate every PR. Quality scales with contributors instead of rotting. |

> ⚠️ **Authorized use only.** These skills are for security testing on systems you
> own or are explicitly permitted to test, and for defending systems you operate.
> Read [`ETHICS.md`](ETHICS.md) before using anything here. You are responsible
> for staying within your authorization and the law.

---

## New here? Start with the Quickstart

**[`QUICKSTART.md`](QUICKSTART.md) — zero to a security report in 5 minutes.** No
security background needed: install, open your agent in your project, say
"attack my application" — it reviews the code you built (or a running app, if you
point it at a URL) — and read the report.

| Guide | What it covers |
|---|---|
| **[QUICKSTART.md](QUICKSTART.md)** | Source installation and a scoped assessment workflow. |
| **[docs/orchestrator.md](docs/orchestrator.md)** | How `attack-my-application` works, stage by stage, with a sample transcript. |
| **[docs/examples/](docs/examples/)** | Full runs against real stacks — [Flask](docs/examples/flask.md) · [Node/Express](docs/examples/node-express.md) · [Rails](docs/examples/rails.md). |
| **[docs/adding-a-skill.md](docs/adding-a-skill.md)** | Write your own red↔blue pair; every CI gate explained. |
| **[ETHICS.md](ETHICS.md)** | The rules of the road. Read once. |

---

## Browse the library

See **[INDEX.md](INDEX.md)** for the full catalog (auto-generated), or
[`catalog.json`](catalog.json) for a machine-readable feed.

Skills are organized by **application type → team → kill-chain stage**:

```
skills/web-app/
├── red/                          # offense                    ⟷ paired blue skill
│   ├── recon/web-http-fingerprinting/          ⟷ web-security-headers
│   ├── initial-access/
│   │   ├── web-sql-injection/                  ⟷ web-sqli-detection
│   │   ├── web-reflected-xss/                  ⟷ web-xss-detection
│   │   ├── web-command-injection/              ⟷ web-command-injection-detection
│   │   ├── web-path-traversal/                 ⟷ web-path-traversal-detection
│   │   ├── web-ssrf/                           ⟷ web-ssrf-hardening
│   │   └── web-xxe/                            ⟷ web-xxe-hardening
│   ├── privilege-escalation/web-idor/          ⟷ web-access-control-monitoring
│   ├── credential-access/web-broken-authentication/ ⟷ web-authentication-hardening
│   └── execution/web-csrf/                     ⟷ web-csrf-hardening
└── blue/                         # defense
    ├── detect/    web-sqli-detection · web-xss-detection · web-command-injection-detection
    │              web-path-traversal-detection · web-access-control-monitoring
    └── harden/    web-security-headers · web-ssrf-hardening · web-xxe-hardening
                   web-authentication-hardening · web-csrf-hardening
```

**Every skill is paired red↔blue across seven live surfaces** (live counts in the
badges above and the table at the top of this file — both generated from
`catalog.json`, never hand-typed). **`web-app`**
is the reference implementation — 10 pairs covering the OWASP Top 10 core. The
**`api`** vertical is complete across the **OWASP API Security Top 10 (2023),
API1–API10**: BOLA, broken authentication, BFLA, mass assignment, excessive data
exposure, unrestricted resource consumption, plus SSRF, security misconfiguration,
improper inventory management, unsafe consumption, and sensitive-business-flow
abuse. **`cloud-native`** covers IMDS credential theft, public object-storage
exposure, privileged-container escape, cloud IAM persistence, and Kubernetes RBAC
abuse; **`ci-cd`** maps the **OWASP Top 10
CI/CD Security Risks** (poisoned pipeline execution, credential hygiene,
dependency-chain abuse, artifact provenance, runner abuse). **`mobile`** maps the
**OWASP Mobile Top 10 / MASVS** (insecure data storage, hardcoded secrets, weak
transport / missing cert-pinning, insecure deep links, mobile-to-backend API abuse).
**`network`** covers service discovery, exposed-service exploitation, TLS/certificate
weakness, credential sniffing & layer-2 AiTM, and lateral movement — mapped across
**MITRE ATT&CK, MITRE D3FEND, NIST SP 800-53 Rev 5 / CSF 2.0, and CIS Controls v8**.
**`llm-ai`** maps the **OWASP Top 10 for LLM Applications 2025** — prompt injection
(LLM01), sensitive information disclosure (LLM02), artifact supply chain (LLM03),
data & model poisoning (LLM04),
improper output handling (LLM05), excessive agency (LLM06), system prompt leakage
(LLM07), vector & embedding weaknesses (LLM08), misinformation (LLM09), and
unbounded consumption (LLM10). The bundled mock-LLM and security-controls labs
exercise the named fixtures; production providers and integrations require
separate validation. Dedicated JWT and file-upload pairs extend the API and web
surfaces. See [the research and validation notes](docs/research-1.1.md).
Maturity is recorded per skill. `make validate-labs` replays three bundled offline
labs; it does not rerun earlier external-lab validations. Reviewed skills have no
runtime-validation claim. Read [the scope breakdown](docs/research-1.1.md) before
interpreting validation counts.

![Coverage heatmap — surface × kill-chain stage](site/coverage.svg)

See the [**coverage map**](site/) (a radial *surface × kill-chain* map plus the
heatmap above) and [`COVERAGE.md`](COVERAGE.md) for the full taxonomy and every
field a skill is classified on. All seven surfaces share the same schema, tooling,
and pairing discipline.

### Supply-chain provenance

The source tree contains a **CycloneDX SBOM** ([`sbom.cdx.json`](sbom.cdx.json)) and a
**provenance manifest** ([`provenance.json`](provenance.json)) that records, for
each skill, the SHA-256 of its `SKILL.md` and who validated it against which lab.
Both are regenerated from the tree by `make provenance` (CI fails if they drift)
The v1.0.0 release includes signature files for its manifests. Current development
artifacts are unsigned. Verify signatures against matching downloaded release bytes:

```bash
cosign verify-blob \
  --certificate-identity-regexp 'https://github.com/praneeth132006/RedBlueSkills' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --signature provenance.json.sig --certificate provenance.json.pem \
  provenance.json
```

See [`docs/provenance.md`](docs/provenance.md) for the full verification walkthrough.

---

## Install into your agent from source

`redblueskills` is not published on npm yet, so install it from source:

```bash
git clone https://github.com/praneeth132006/RedBlueSkills.git
cd RedBlueSkills
node bin/cli.js init
node bin/cli.js verify
```

Use `--dest /path/to/project/.claude/skills/redblueskills` to choose another
project. The planned command `npm install redblueskills` is unavailable until
publication completes. The older [v1.0.0 GitHub release](https://github.com/praneeth132006/RedBlueSkills/releases/tag/v1.0.0)
contains a downloadable package; it does not include the current new skills.

Then simply tell your agent **"attack my application"** (see below) — with no URL
it reviews the code in your project; add `at <url>` to probe a running app — or
point it at any `skills/**/SKILL.md`. A generated `README` in the install directory
tells the agent when to load each skill.

There's also a **website** — a browsable catalog with the same install flow — in
[`site/`](site/). It is fully self-contained: every `SKILL.md` and every doc is
bundled into `site/content.json` at build time and rendered in-page, so browsing
the library never sends you off to GitHub. To run it locally:

```
make site        # builds the catalog + content bundle, serves http://localhost:8799
```

`make site-build` regenerates `site/catalog.json` and `site/content.json` without
starting a server — run it after editing any skill or doc. The result is a plain
static directory, deployable to any static host if you ever want it published.

## Verify the installed package

```bash
node bin/cli.js verify
node bin/cli.js lab --list
node bin/cli.js lab security-controls
```

`verify` checks all bundled skill hashes, pairings, and package metadata offline.
Labs are optional: Python 3.10+ for the Python fixtures; bash and git for `ci-local`.
They use synthetic data and do not contact live targets. Node.js 16+ runs the CLI
and MCP without runtime npm dependencies; use a maintained Node release.

To register the MCP server (the binary is shipped by the `redblueskills` package):

```bash
claude mcp add redblueskills -- node /absolute/path/to/RedBlueSkills/bin/mcp.js
```

## The `attack-my-application` orchestrator

The headline capability. A compatible agent can follow the documented assessment workflow: the
orchestrator ([`orchestrators/attack-my-application/SKILL.md`](orchestrators/attack-my-application/SKILL.md))
**maps** the target, **selects** the skills whose preconditions the app satisfies,
**runs** them in kill-chain order (minimal-proof first), **verifies** each finding
against its paired blue skill, and produces a prioritized report — behind a hard
**authorization gate** it will not cross.

Point it at **the code you built** or at a **running app** — it handles both:

- **Source review (default).** Given a code path — or nothing, meaning the current
  project — it reads your actual source: routes, queries, templates, config, and
  dependencies, tracing each user input to the dangerous sink it reaches and proving
  findings with `file:line`. No traffic is sent.
- **Live assessment.** Given a running URL, it probes the deployed surface over HTTP
  with the minimal proof each skill defines.

```bash
node bin/cli.js attack                          # review the code in this project (default)
node bin/cli.js attack ./src                     # review a specific code path
node bin/cli.js attack http://localhost:3000     # probe a running app
node bin/cli.js attack --print                   # the full playbook
```

> ⚠️ It only assesses systems you own or are explicitly authorized to test. The
> authorization gate is non-negotiable and per-session.

## Use a single skill

**With an AI agent (e.g. Claude Code):** point the agent at a skill directory, or
copy the skill into your agent's skills path. The frontmatter `description` tells
the agent when to use it; the body tells it how.

**As a human:** each `SKILL.md` is a self-contained, reproducible runbook —
overview, authorization checklist, preconditions, numbered procedure, the paired
defense/offense, and how to validate it yourself.

Search the catalog by ATT&CK technique, risk level, or team:

```bash
jq '.skills[] | select(.techniques.attack[]? == "T1190")' catalog.json
jq '.skills[] | select(.team == "blue" and .stage == "detect") | .name' catalog.json
```

---

## Contribute

New skills are welcome — the bar is quality and pairing, not volume.

```bash
git clone https://github.com/praneeth132006/RedBlueSkills.git
cd RedBlueSkills
make install                       # dev deps into your environment
cp -r _template skills/web-app/red/initial-access/my-skill
# ...author SKILL.md per SKILL-SPEC.md...
make check                         # validate + catalog freshness + tests
```

The same `make check` gate runs in CI. A PR that adds offense without a paired
detection, skips its validation stamp, or breaks the schema will fail
automatically. See [`CONTRIBUTING.md`](CONTRIBUTING.md) and
[`SKILL-SPEC.md`](SKILL-SPEC.md).

---

## Repository map

| Path | What it is |
|---|---|
| [`skills/`](skills/) | The skill library. |
| [`orchestrators/`](orchestrators/) | Multi-skill playbooks — home of `attack-my-application`. |
| [`bin/cli.js`](bin/cli.js) · [`package.json`](package.json) | The `redblueskills` npm CLI (`init` / `add` / `list` / `attack`). |
| [`site/`](site/) | The browsable website (static; reads `catalog.json`). |
| [`SKILL-SPEC.md`](SKILL-SPEC.md) | The frontmatter schema + body structure every skill follows. |
| [`_template/`](_template/) | Copy-to-start skeleton for a new skill. |
| [`tools/`](tools/) | Validator, catalog generator, tests. |
| [`_lab/`](_lab/) | Docker targets skills are validated against. |
| [`INDEX.md`](INDEX.md) / [`catalog.json`](catalog.json) | Generated catalog (human / machine). |
| [`ETHICS.md`](ETHICS.md) | Responsible-use policy. **Read first.** |
| [`GOVERNANCE.md`](GOVERNANCE.md) · [`SECURITY.md`](SECURITY.md) · [`CONTRIBUTING.md`](CONTRIBUTING.md) | How the project is run, reported to, and extended. |

## License

[Apache License 2.0](LICENSE). Content herein is provided for lawful, authorized
security testing and defense only.
