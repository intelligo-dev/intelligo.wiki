# Intelligo

**The application framework for vertical AI SaaS.**

You build the agent, with the AI framework you already use. Intelligo is everything around it: auth, workspaces and roles, plans, credits, Stripe billing, the execution boundary (admit, settle, audit), conversations, documents, jobs, an admin console and a page registry. All of it is tested, typed, and yours.

[Website](https://intelligo.dev) · [Docs](https://intelligo.dev/docs) · [Blocks](https://intelligo.dev/blocks) · [Components](https://intelligo.dev/components) · [Architecture](https://intelligo.dev/architecture) · [npm](https://www.npmjs.com/org/intelligo-dev)

> **The documentation lives at [intelligo.dev/docs](https://intelligo.dev/docs).** It is generated from this repository's source, so it always matches the published release. This wiki only points to it. It does not keep a second copy that could drift.

## Quickstart

You need Node 22.14+, pnpm 9, and PostgreSQL with pgvector.

```bash
pnpm dlx @intelligo-dev/cli create my-app
```

The CLI asks which pages you want and installs them as your own source. Full walkthrough: [Getting started](https://intelligo.dev/docs/getting-started).

## Where to go

| You want to…                        | Read                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------ |
| Create and run an app               | [Getting started](https://intelligo.dev/docs/getting-started)                              |
| Understand what Intelligo owns      | [The boundary](https://intelligo.dev/docs/concepts/boundary)                               |
| Plug in your own agent              | [Bring your agent](https://intelligo.dev/docs/guides/bring-your-agent)                     |
| Charge for AI usage                 | [Credits and money](https://intelligo.dev/docs/concepts/credits-and-money)                 |
| Install pages                       | [Installing blocks](https://intelligo.dev/docs/registry)                                   |
| Ship it                             | [Deploying](https://intelligo.dev/docs/guides/deploy)                                      |
| Look up a package or a CLI command  | [Packages](https://intelligo.dev/docs/packages) · [CLI](https://intelligo.dev/docs/cli)    |

See [[Documentation]] for the full map.

## Project

- [Changelog](https://github.com/intelligo-dev/intelligo/blob/main/CHANGELOG.md)
- [Releases](https://github.com/intelligo-dev/intelligo/releases)
- [Contributing](https://github.com/intelligo-dev/intelligo/blob/main/CONTRIBUTING.md)
- [Issues](https://github.com/intelligo-dev/intelligo/issues)

Looking for the 2018 Messenger chatbot library? See [[Legacy chatbot framework|Legacy-chatbot-framework]].

## License

[Apache-2.0](https://github.com/intelligo-dev/intelligo/blob/main/LICENSE)
