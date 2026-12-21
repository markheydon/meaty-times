# Agent Instructions

Repository-specific operating rules for AI coding agents.

## Core Context

Read before non-trivial changes:

- `GOALS.md`
- `SCOPE.md`
- `CONVENTIONS.md`
- `adr/` - accepted decisions
<!-- BEGIN STACK:SPECKIT -->
- `.specify/memory/constitution.md` - when present and you are doing Spec Kit feature work (principles and quality gates)
<!-- END STACK:SPECKIT -->

Until product `GOALS.md` and `SCOPE.md` exist, use `docs-internal/` (for example `product-scope.md`, `tech-stack.md`, `testing-standards.md`).

## Cursor Cloud specific instructions

MeatyTimes is a .NET 10 Aspire distributed app (a roast-cooking assistant). Standard build/test/run commands live in `README.md` and `CONTRIBUTING.md`; this section only captures non-obvious, environment-specific caveats.

### Services

- `MeatyTimes.AppHost` - Aspire orchestrator; launches the Web app and the Aspire dashboard.
- `MeatyTimes.Web` - Blazor Server + Tailwind CSS UI (the roast calculator); calls `MeatyTimes.Core` in-process.
- `MeatyTimes.Core` - domain logic; `MeatyTimes.ServiceDefaults` - OTel/health-check defaults.

### Non-obvious caveats

- **Dev Container** ([`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json)): .NET 10 from the base image; **Aspire CLI** via `aspire-cli` feature; **Spec Kit** via `spec-kit` feature. On create, `setup-dotnet-dev-cert.sh` trusts the ASP.NET HTTPS dev cert; on start, `aspire certs trust --non-interactive`. `SSL_CERT_DIR` is set in `remoteEnv` (`/usr/lib/ssl/certs` plus `~/.aspnet/dev-certs/trust`).
- **Cursor Cloud / bare shells:** SDK may live at `~/.dotnet` with `DOTNET_ROOT` in `~/.bashrc`; a non-login shell may need `unset DOTNET_ROOT` or an explicit `dotnet` path if that directory is missing.
- **HTTPS dev cert trust is required for local development.** Aspire's AppHost health-checks `webfrontend` over HTTPS. Without a trusted cert, the web app may never report healthy and `dotnet run` on the AppHost can hang. After a failed start, re-run `aspire certs trust` (Dev Container) or `dotnet dev-certs https --trust` and confirm `SSL_CERT_DIR` includes `~/.aspnet/dev-certs/trust`.
- Run the test suite with `dotnet test MeatyTimes.slnx`.
- Run the app with `aspire run` or `dotnet run --project src/MeatyTimes.AppHost`. Child services bind to dynamic ports; check the AppHost console / dashboard for the `webfrontend` URL. Browsers may show a certificate warning on first use outside the Dev Container trust setup.

### Testing standards

All automated tests MUST follow the tooling standard in `docs-internal/testing-standards.md` (constitution Principle III for what must be tested):

- **xUnit v3** with built-in `Assert` methods only
- **NSubstitute** for mocks/stubs when isolation is required (pin in `Directory.Packages.props`; reference per-project only when needed)
- **bunit** for Blazor component tests (`MeatyTimes.Web.Tests`)
- **Playwright** for end-to-end user journeys when explicitly required (not currently in use)

Do not introduce FluentAssertions, AwesomeAssertions, Shouldly, Moq, NUnit, or MSTest.

## Language

UK English in documentation, comments, and user-facing text. Do not use the em dash (U+2014); see `CONVENTIONS.md` (Documentation).

## Tech Stack

- .NET 10.0 (SDK pinned in `global.json`).
- xUnit v3 with Microsoft.Testing.Platform; NSubstitute when mocks are required; built-in asserts only.

## Skills

### Configuration inventory

[`.cursor/settings.json`](.cursor/settings.json) enables Cursor plugin bundles for **dotnet-agent-skills**<!-- BEGIN STACK:ASPIRE --> and **aspire-skills/aspire**<!-- END STACK:ASPIRE -->. Plugin skills load from the Cursor plugin cache, **not** from `.agents/skills/`. Do not pin `gitRef` in settings unless the user explicitly asks; unpinned entries track current skills from official .NET<!-- BEGIN STACK:ASPIRE --> and Aspire<!-- END STACK:ASPIRE --> plugin sources.

| Source | In this repo |
| --- | --- |
| Project skills | [`.agents/skills/`](.agents/skills/) (authored in git) |
| .NET plugin bundles | `dotnet`, `dotnet-blazor`, `dotnet-test`, `dotnet-data`, `dotnet-nuget` |
<!-- BEGIN STACK:ASPIRE -->
| Aspire workflow bundle | `aspire-skills/aspire` |
<!-- END STACK:ASPIRE -->
<!-- BEGIN STACK:SPECKIT -->
| Spec Kit | `.cursor/skills/speckit-*` after `specify init` (not vendored in the template) |
<!-- END STACK:SPECKIT -->
| `dotnet-inspect` companion | Vendored [`.agents/skills/dotnet-inspect/`](.agents/skills/dotnet-inspect/) ([richlander/dotnet-inspect](https://github.com/richlander/dotnet-inspect)); separate from the Microsoft plugin bundles |

### Project skills

| Skill | Use when |
| --- | --- |
| `create-architectural-decision-record` | Creating or major-updating an ADR |
| `project-documentation` | Diátaxis and project-aware docs (README, `docs/`, placement) |
| `update-dependencies` | Updating dependency versions while respecting pinned SDK/TFM and framework-aligned release trains |
| `code-review` | PR or branch review before merge (see `.cursor/commands/loop-code-review.md`) |
| `implementation-guardrails` | Non-trivial implementation, refactors, analyzer/build fixes, EF migrations, new abstractions - root-cause and proportionality discipline |
| `dotnet-inspect` | Evidence-first .NET package and API investigation |

### Precedence (repository guidance wins)

| Topic | Use first | Plugin skill only when |
| --- | --- | --- |
| Implementation / architecture | `implementation-guardrails` + ADRs | `csharp-refactoring`, `csharp-expert`, `msbuild` for mechanical or build-specific work |
| Pre-merge review | `code-review` | - |
| Tests | `CONVENTIONS.md`, `.cursor/rules/testing.mdc` | `run-tests`, `platform-detection`, `code-testing`, `test-gap-analysis`; not `writing-mstest-tests` |
| NuGet / CPM | Explicit user approval in this file for add/remove packages; version bumps follow `update-dependencies` | `convert-to-cpm` for CPM structure only |
| EF Core | ADRs + conventions | `optimizing-ef-core-queries` |
<!-- BEGIN STACK:ASPIRE -->
| Aspire / AppHost | `aspire` plugin router + `dotnet-inspect` | - |
<!-- END STACK:ASPIRE -->

### Curated plugin routing

| Skill or bundle | Use when |
| --- | --- |
| `run-tests` | Choosing correct `dotnet test` / MTP flags for this solution |
| `platform-detection` | Uncertain test platform before running or filtering |
| `code-testing` | Writing or repairing xUnit tests (respect repo assert and mock rules) |
| `test-gap-analysis` | Checking whether tests would catch a production change |
| `csharp-refactoring` | Behaviour-preserving refactors (pair with `dotnet-breaking-changes` if public API) |
| `msbuild` | Build failures, targets, binlogs (not routine feature work) |
| `convert-to-cpm` | Central package management changes |
| `optimizing-ef-core-queries` | EF performance review |
<!-- BEGIN STACK:ASPIRE -->
| `aspire`, `aspire-init`, `aspireify`, `aspire-orchestration`, `aspire-monitoring`, `aspire-deployment`, `aspire-project-v2-migration`, `aspire-terminals` | AppHost wiring, CLI lifecycle, logs, deploy, terminals |
<!-- END STACK:ASPIRE -->

<!-- BEGIN STACK:ASPIRE -->
## Aspire and dependencies

When a distributed app is modelled in a .NET Aspire AppHost, consume every integrated resource through the DI registrations and client types from the matching Aspire integration package. Do **not** construct connections from guessed or hard-coded connection strings when AppHost already models that resource.

Do not unit-test Aspire AppHost resource modelling or orchestration.

<!-- END STACK:ASPIRE -->
### Central package management

Do not add or remove NuGet packages unless the user has explicitly instructed that work. When implementation **does** introduce packages, or when you are explicitly maintaining central versions:

- Add package versions only in `Directory.Packages.props`.
- Pin each newly introduced package at the **latest stable version** available when it is added, using the [`update-dependencies`](.agents/skills/update-dependencies/SKILL.md) skill for train-aware version selection (do not treat `dotnet package list --outdated` alone as sufficient; it reports feed-wide latest including incompatible trains).
- After version changes, run the full test suite and the pull request verification commands in this file.

<!-- BEGIN STACK:SPECKIT -->
## Spec Kit

Spec Kit assets (`.specify/`, `.cursor/skills/speckit-*`, `specs/`) are present in this repo. Do not edit `.specify/` templates or Spec Kit skill sources unless the user explicitly asks.

Typical flow:

```text
/speckit-constitution → /speckit-specify → /speckit-plan → /speckit-tasks
  → (optional) do-analyse-after-tasks → do-implement → (optional) do-converge-after-implement
  → (optional) loop-code-review
```

| Cursor command | Role |
| --- | --- |
| [do-analyse-after-tasks.md](.cursor/commands/do-analyse-after-tasks.md) | Optional pre-implementation audit of spec/plan/tasks |
| [do-implement.md](.cursor/commands/do-implement.md) | Implement `tasks.md` with branch, build/test, and PR conventions |
| [do-converge-after-implement.md](.cursor/commands/do-converge-after-implement.md) | Optional post-implement gap pass |
| [loop-code-review.md](.cursor/commands/loop-code-review.md) | Looped merge-readiness review |

<!-- END STACK:SPECKIT -->
## Task Routing

- **Code** (`src/`, `tests/`): `CONVENTIONS.md` and path-scoped rules in `.cursor/rules/`.
<!-- BEGIN STACK:SPECKIT -->
- **New product work:** Spec Kit under `specs/` when initialise; product code still follows `CONVENTIONS.md` and `implementation-guardrails`.
<!-- END STACK:SPECKIT -->
- **Documentation** (`**/*.md` except `adr/`): `project-documentation` skill.
- **ADRs** (`adr/*.md`): ADR skill only.
- **Template governance sync** (downstream forks only): [sync-from-oss-template.md](.cursor/commands/sync-from-oss-template.md) when aligning with [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) `main`.
<!-- BEGIN STACK:SPECKIT -->
- **Feature specs** (`specs/**`): Spec Kit skills and constitution when present.
<!-- END STACK:SPECKIT -->

## Not allowed without explicit instruction

- Add or remove NuGet packages (except updating central versions in `Directory.Packages.props` when the user explicitly asks you to maintain dependencies).
- Modify CI/CD behaviour.
- Commit secrets or API keys.

## Pull request workflow

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

Before opening a PR:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format MeatyTimes.slnx --verify-no-changes
dotnet build MeatyTimes.slnx -c Release -warnaserror
dotnet test MeatyTimes.slnx -c Release --no-build
```

Title shape: `[Type] Imperative summary (#NNN)` with labels from [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

All agent-authored pull requests require human review before merge.

## Template variants

| Template | Repository |
| --- | --- |
| Full (Aspire, Spec Kit, optional stack removal scripts) | [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) |
| Basic (minimal Dev Container; synced from full per [plan/TEMPLATE_SYNC.md](plan/TEMPLATE_SYNC.md)) | [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) |

Governance in this product repo is synced from the full template via [sync-from-oss-template.md](.cursor/commands/sync-from-oss-template.md); optional stack removal scripts are not vendored here.