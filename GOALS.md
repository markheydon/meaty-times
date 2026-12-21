# Goals

**Project:** MeatyTimes
**Owner:** Mark Heydon
**Last updated:** 2025-12-21

---

## Why this exists

Give home cooks clear, food-safe roasting instructions without hunting through cookbooks or unreliable web pages. MeatyTimes turns meat type, weight, and doneness (where allowed) into oven temperatures, phased cooking where needed, resting time, and optional backwards scheduling from a target serving time.

---

## Goals for ongoing work

- **G1:** Keep roasting rules accurate, sourced, and covered by unit tests in `MeatyTimes.Core`.
- **G2:** Deliver a fast, accessible Blazor UI that works on phones, tablets, and desktops without accounts or persistence.
- **G3:** Operate the live app reliably on Azure Container Apps with scale-to-zero hosting and clear deployment docs.
- **G4:** Maintain contributor and agent documentation so changes stay traceable through Spec Kit specs and the constitution.

---

## Success looks like

- A cook can open the live app or run locally and get trustworthy instructions within seconds.
- Cooking-rule changes include tests, documented sources, and pass CI (format, build, test, Aspire deploy validation).
- End-user help at [meatytimes.markheydon.me.uk](https://meatytimes.markheydon.me.uk/) matches what the app actually does.

---

## Kill criteria

If hosting or maintenance cost outweighs usage with no path to sustainability, archive the public deployment and keep the repository as a reference implementation. Product-specific kill criteria can be revised here without a constitution change.

---

## What this is not for

(See also: [SCOPE.md](SCOPE.md))

- Recipe libraries, meal planning, shopping lists, or social features.
- Unattended or automated cooking control of physical appliances.
- A general-purpose units converter or nutrition calculator.

---

## Documentation audiences

| Channel | Primary reader | Role |
| --- | --- | --- |
| [README.md](README.md) | Evaluators, contributors, fork visitors | Repository overview, stack, local run, test commands |
| [docs/](docs/index.md) (GitHub Pages) | Home cooks using Meaty Times | Help, support, privacy - **product** documentation |
| [docs-internal/](docs-internal/README.md) | Contributors and agents | Product scope detail, tech stack, testing standards, deployment |
| [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), [AGENTS.md](AGENTS.md) | Contributors and coding agents | Intent, boundaries, conventions, agent operating rules |
| [specs/](specs/) | Feature authors | Spec Kit specifications, plans, and tasks |
| [plan/](plan/) | Maintainers | PR policy, labels, template upstream manifest |

**Naming:** **MeatyTimes** is the repository and codebase name; **Meaty Times** is the user-facing product name on the docs site and in help copy.

---

## Revision history

| Date | Change | Reason |
| --- | --- | --- |
| 2025-12-21 | Initial product goals and documentation audiences | Align agent and contributor context with shipped calculator |