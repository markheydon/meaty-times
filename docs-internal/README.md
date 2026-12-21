# Internal Documentation

This directory contains internal documentation for developers and contributors. It includes technical details, implementation guides, and other resources that are not intended for end-users.

Repository intent and boundaries at the root:

- [GOALS.md](../GOALS.md) - why MeatyTimes exists, success criteria, documentation audiences.
- [SCOPE.md](../SCOPE.md) - in-scope product and repository work.

Available internal documentation includes:

- [Tech stack](tech-stack.md) - .NET / Aspire / Blazor layout and runtime conventions (not constitution).
- [Testing standards](testing-standards.md) - xUnit v3, NSubstitute, bunit, Playwright, and test layering.
- [Product scope](product-scope.md) - primary users, v0.1 in/out of scope, accuracy expectation.
- [Deployment](deployment.md) - Azure Container Apps CD via `aspire deploy`, OIDC setup, and local deploy.

Binding Spec Kit principles (yes/no against any spec or PR) live in
[`.specify/memory/constitution.md`](../.specify/memory/constitution.md).
