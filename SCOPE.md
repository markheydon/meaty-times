# Scope

**Project:** MeatyTimes
**Last updated:** 2025-12-21

Boundaries for product behaviour and this repository. Spec Kit features may add detail under [specs/](specs/); food-safety and traceability rules in [`.specify/memory/constitution.md`](.specify/memory/constitution.md) apply to every change.

---

## In scope - product

- Roast instruction calculation for **beef**, **lamb**, **pork**, **chicken**, and **gammon**.
- Weight in **kilograms** with per-meat validation ranges.
- Doneness selection for beef and lamb; cooked-through guidance for poultry, pork, and gammon.
- Two-phase roasting where rules require it (beef and lamb).
- Resting time and total preparation time in results.
- Input summary on successful results (values from the last calculation, stable while the form is edited).
- Oven temperatures in **Celsius** with **Fahrenheit equivalents** shown in results (display only).
- Optional **serve at** backwards scheduling from a target date and time (same action as calculate when a time is set).
- Responsive web UI (Blazor Server, Tailwind CSS) with no user accounts.

Primary users and accuracy expectations: [docs-internal/product-scope.md](docs-internal/product-scope.md).

Implemented behaviour is described in:

- [specs/001-roast-calculator](specs/001-roast-calculator) - core calculator
- [specs/002-result-input-summary](specs/002-result-input-summary) - results input summary
- [specs/003-calculator-ui-refresh](specs/003-calculator-ui-refresh) - calculator layout and formatting

---

## Out of scope - product

Do not implement without an explicit scope change.

- Recipe management, meal planning, shopping lists, social sharing, or multi-course menus.
- Saving history, favourites, or user profiles.
- Imperial weight entry (pounds/ounces) or offline-first sync.
- End-to-end browser automation tests unless explicitly requested (Playwright is reserved, not in use).
- Cooking automation or integration with smart ovens or probes beyond static guidance text.

---

## In scope - repository

- Application projects under `src/` (AppHost, Web, Core, ServiceDefaults) and tests under `tests/`.
- CI/CD for build, test, format verification, Aspire deploy validation, and CD to Azure Container Apps.
- Spec Kit assets (`.specify/`, `.cursor/skills/speckit-*`, `specs/`) for structured feature work.
- Agent skills and Cursor rules synced from the [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) governance template where applicable.
- End-user docs in `docs/` (GitHub Pages) and contributor docs in `docs-internal/`, root markdown, and `plan/`.

---

## Out of scope - repository

- NuGet package publishing (no shipped library SDK).
- Multi-tenant or white-label hosting products.
- Maintaining downstream forks of the OSS template (document sync paths only; see [AGENTS.md](AGENTS.md)).

---

## Revision history

| Date | Change | Reason |
| --- | --- | --- |
| 2025-12-21 | Initial product and repository scope | Replace template placeholder; ground agents and reviews |