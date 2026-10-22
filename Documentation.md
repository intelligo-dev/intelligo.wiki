# Documentation

Every page below is on [intelligo.dev/docs](https://intelligo.dev/docs). The docs are generated from this repository's source and checked in CI, so they match the release on npm.

## Getting started

- [Getting started](https://intelligo.dev/docs/getting-started): create an app, connect PostgreSQL, install the pages and run the whole product against a stub model.
- [Environment variables](https://intelligo.dev/docs/getting-started/environment): the two variables an app needs to boot, and the ones that switch on email, OAuth, Stripe, the cron and the admin console.
- [Explore the reference app](https://intelligo.dev/docs/getting-started/reference-app): a complete workspace AI SaaS built only from the public packages and registry blocks.

## Concepts

- [The boundary](https://intelligo.dev/docs/concepts/boundary): Intelligo owns the SaaS infrastructure. The agent stays yours and stays native.
- [Composition root and ports](https://intelligo.dev/docs/concepts/composition-root): one explicit file wires the app together.
- [The execution boundary](https://intelligo.dev/docs/concepts/execution-boundary): every AI run is admitted, then settled or failed, exactly once.
- [Credits and money](https://intelligo.dev/docs/concepts/credits-and-money): how amounts are represented and how provider cost becomes a charge.
- [Who owns which file](https://intelligo.dev/docs/concepts/ownership): packages, generated source, installed pages and your agent.
- [Package topology](https://intelligo.dev/docs/concepts/package-topology): why the framework is split into the packages it is.

## Guides

- [Bring your agent](https://intelligo.dev/docs/guides/bring-your-agent)
- [Models and pricing](https://intelligo.dev/docs/guides/models-and-pricing)
- [Plans, features and quotas](https://intelligo.dev/docs/guides/plans-and-features)
- [Billing with Stripe](https://intelligo.dev/docs/guides/billing-stripe)
- [Auth, workspaces and roles](https://intelligo.dev/docs/guides/auth-and-teams)
- [Testing your app](https://intelligo.dev/docs/guides/testing)
- [Deploying](https://intelligo.dev/docs/guides/deploy)

## Registry (pages)

- [Installing blocks](https://intelligo.dev/docs/registry)
- [Install order](https://intelligo.dev/docs/registry/install-order)
- [Config seams](https://intelligo.dev/docs/registry/config-seams)
- [Tool renderers](https://intelligo.dev/docs/registry/tool-renderers)
- [Adding a language](https://intelligo.dev/docs/registry/i18n)

## Reference

- [CLI](https://intelligo.dev/docs/cli)
- [Packages](https://intelligo.dev/docs/packages):
  - [core](https://intelligo.dev/docs/packages/core)
  - [auth](https://intelligo.dev/docs/packages/auth)
  - [next](https://intelligo.dev/docs/packages/next)
  - [billing](https://intelligo.dev/docs/packages/billing)
  - [chat](https://intelligo.dev/docs/packages/chat)
  - [executions](https://intelligo.dev/docs/packages/executions)
  - [audit](https://intelligo.dev/docs/packages/audit)
  - [jobs](https://intelligo.dev/docs/packages/jobs)
  - [mastra](https://intelligo.dev/docs/packages/mastra)
  - [admin](https://intelligo.dev/docs/packages/admin)
  - [cli](https://intelligo.dev/docs/packages/cli)
