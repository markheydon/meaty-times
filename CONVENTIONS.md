> Coding and design conventions for this repository.

# Conventions

**Project:** MeatyTimes
**Last updated:** 2025-12-21

When in doubt, follow this file. Significant architecture changes need an ADR.

---

## Project Structure

```
src/
├── MeatyTimes.AppHost/       # Aspire orchestrator
├── MeatyTimes.Web/           # Blazor Server UI (roast calculator)
├── MeatyTimes.Core/          # domain logic
└── MeatyTimes.ServiceDefaults/

tests/
├── MeatyTimes.Core.Tests/
└── MeatyTimes.Web.Tests/

specs/                        # Spec Kit feature specs
docs-internal/                # product scope detail, tech stack, testing standards
GOALS.md, SCOPE.md            # product intent and boundaries (docs-internal expands scope)
```

This repo uses **Aspire** (AppHost) and **Spec Kit** (`.specify/`, `.cursor/skills/speckit-*`, `specs/`). Update this section when layout changes.

---

## Target framework

- Default **`net10.0`** (.NET 10 LTS) on new projects; pin the SDK band in `global.json` with `rollForward: latestFeature` (allows newer feature-band SDKs on the same major).
- Multi-target older runtimes only when a shipped package needs it - add an ADR in that repository.

---

## C# patterns

- **Async/await** for I/O; propagate `CancellationToken` on public async APIs.
- **Nullable reference types** enabled (`Directory.Build.props`).
- **Treat warnings as errors** in all projects.
- **XML documentation** on public API members.
- **HTTP outbound calls** (if any): use `IHttpClientFactory` and typed clients - see [dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template) or ADR-0001 in that template.

---

## Testing

- **xUnit v3** with Microsoft.Testing.Platform.
- **NSubstitute** when mocks are required.
- **Built-in `Assert` only** - no FluentAssertions, Shouldly, Moq, NUnit, or MSTest.
- **bunit** for Blazor component tests in `MeatyTimes.Web.Tests`.
- Test classes: `[ClassName]Tests`. Test methods: `Method_State_Expected`.
- See also `docs-internal/testing-standards.md` for constitution-aligned coverage expectations.

---

## Documentation

- UK English in docs and comments.
- Do not use the em dash (Unicode U+2014) in user-facing text, code comments, or documentation in product scope (`src/`, `tests/`, `docs/`, `adr/`, `specs/`, `plan/`, and related root markdown). Use spaced ASCII hyphen ` - ` for prose breaks; use a single `-` for empty or missing UI values (for example table placeholders). Run [`scripts/verify-no-em-dash.sh`](scripts/verify-no-em-dash.sh) before large doc edits. To drop the CI check, delete [`.github/workflows/no-em-dash.yml`](.github/workflows/no-em-dash.yml).
- User-facing docs in `docs/` when the README is not enough; see `.agents/skills/project-documentation/`.