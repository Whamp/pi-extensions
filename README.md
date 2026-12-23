# Whamp Pi extensions

Will Hampson's Pi coding agent extensions, kept in one monorepo and published to
npm under `@whamp` once released.

## Packages

- [`@whamp/pi-quiet`](./packages/pi-quiet): dense tool activity rendering.
- [`@whamp/pi-inline-identifier`](./packages/pi-inline-identifier): ordered inline skill, agent, and prompt references in one request.
- [`@whamp/pi-answer`](./packages/pi-answer): interactive question extraction and answering.
- [`@whamp/pi-btw`](./packages/pi-btw): side conversations as an in-session overlay or a detached Herdr tab.
- [`@whamp/pi-files`](./packages/pi-files): file browsing and graphical diff actions.
- [`@whamp/pi-session-breakdown`](./packages/pi-session-breakdown): read-only session usage analytics.
- [`@whamp/pi-todos`](./packages/pi-todos): file-based todo management.
- [`@whamp/pi-tokps`](./packages/pi-tokps): assistant decode-speed tracking.
- [`@whamp/pi-local-vllm-thinking-budget`](./packages/pi-local-vllm-thinking-budget): per-model thinking budgets for local vLLM models.
- [`@whamp/pi-jev-pruner`](./packages/pi-jev-pruner): bash output pruned with TypeSafe Jev before the model reads it, ported from a Claude Code plugin.

## Default bundle and retired extensions

The root Pi manifest loads four extensions by default:

- `pi-inline-identifier`
- `pi-local-vllm-thinking-budget`
- `pi-todos`
- [`pi-subscription-quota`](./packages/pi-subscription-quota)

These seven extensions are retired from the default bundle: `pi-quiet`,
`pi-answer`, `pi-btw`, `pi-files`, `pi-session-breakdown`, `pi-tokps`,
and `pi-jev-pruner`. Retirement means they remain in this repository with their
own package manifests, but the root install does not load them. No source or
stored user data is deleted. `pi-sidekick` also remains opt-in.

Each package can still be installed alone. `pi-jev-pruner` stays inert until
Agent Vault credentials exist; read its
[README](./packages/pi-jev-pruner/README.md) before enabling it.

## Ended: `pi-pstack`

`@whamp/pi-pstack` ended on 2026-12-22. It gets no more changes and is no longer
in this repository. The published versions still install from npm:

- 0.11.0 can delegate work only through the BB app and a BB plugin that was
  never published ([issue 49](https://github.com/Whamp/pi-extensions/issues/49)).
- 0.10.1 is the last version that delegates through
  [`pi-subagents`](https://www.npmjs.com/package/pi-subagents).

The source stays at the tag
[`@whamp/pi-pstack@0.11.0`](https://github.com/Whamp/pi-extensions/tree/@whamp/pi-pstack@0.11.0/packages/pi-pstack).
It was a port of the [Cursor pstack plugin](https://github.com/cursor/plugins/tree/main/pstack)
by Lauren Tan. To use pstack in Pi now, install
[backnotprop/pstack](https://github.com/backnotprop/pstack), a mirror of that
plugin that supports Pi: `npx skills add backnotprop/pstack`.

The package linked its skills into `~/.agents/skills`. Nothing removes those
links. After an update or a removal, this command lists the ones that point to
nothing:

```bash
find -L ~/.agents/skills -maxdepth 1 -type l
```

## Install

Install the default bundle from the repository:

```bash
pi install git:github.com/Whamp/pi-extensions
```

Install one released package from npm:

```bash
pi install npm:@whamp/pi-inline-identifier
```

Install an opt-in package from a checkout:

```bash
pi install ./packages/pi-answer
```

Package filters on the root install cannot enable retired extensions: filters
only narrow the root manifest. Use the child package instead.

Run a package from a checkout without installing it:

```bash
pi -e ./packages/pi-answer
```

Path installs are not copied. After you edit an installed package, restart Pi or
run `/reload`.

## Develop from a checkout

```bash
git clone https://github.com/Whamp/pi-extensions.git
cd pi-extensions
pnpm install --frozen-lockfile --config.auto-install-peers=false
pnpm check
pnpm test
```

Read the [contributor guide](./docs/contributing.md) for package commands and the
[publishing guide](./docs/publishing.md) for the release train and GitHub App setup.

## Provenance and license

The repository began as a fork of
[zenspc/pi-extensions](https://github.com/zenspc/pi-extensions) and keeps that
history and its MIT license. `pi-files` and `pi-session-breakdown` adapt
`mitsuhiko/agent-stuff` under Apache-2.0; their provenance notices ship inside
those packages. `pi-inline-identifier` adapts Kaushik Gopal's MIT-licensed
`pi-kaush` extension and retains its license and attribution. Read
[LICENSE](./LICENSE) for the repository's license terms.
