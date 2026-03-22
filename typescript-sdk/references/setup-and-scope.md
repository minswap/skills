# Setup And Scope

## Contents

- Scope
- Install
- Runtime caveats
- Adapter choice
- Public package surface

## Scope

Treat this skill as guidance for app developers consuming the published `@minswap/sdk` package.

Stay in scope:

- package installation
- TypeScript imports
- adapter setup
- pool and price queries
- calculation helpers
- Lucid-backed transaction building
- primary workflows around `Dex`, `DexV2`, and `Stableswap`

Treat these as out of scope unless the user explicitly asks for them:

- syncer or indexer internals
- `src/syncer/**`
- Prisma or Postgres setup
- Docker Compose workflows
- repo build tooling, tests, and release scripts
- `docs/database-indexer.md`

`MinswapAdapter` depends on self-hosted syncer infrastructure. Default to `BlockfrostAdapter` or `MaestroAdapter` for normal npm-package usage.

Treat these as secondary package exports:

- `LbeV2`
- `Dao`
- `ExpiredOrderMonitor`

Cover them when the user asks for them, but keep the skill centered on `Dex`, `DexV2`, and `Stableswap`.

## Install

Choose the package manager that matches the user's project.

```bash
pnpm add @minswap/sdk
```

If the user imports Blockfrost types or clients in their own code, add the provider package explicitly:

```bash
pnpm add @minswap/sdk @blockfrost/blockfrost-js
```

If the user imports Maestro types or clients in their own code, add:

```bash
pnpm add @minswap/sdk @maestro-org/typescript-sdk
```

If the user works with Lucid directly in app code, also add the JSR-mapped Lucid package:

```bash
pnpm add @jsr/spacebudz__lucid
```

`@minswap/sdk` maps `@spacebudz/lucid` to the JSR package in its own dependency graph. For app code, recommend the same JSR-backed package explicitly so the user's install matches the SDK expectation.

## Runtime Caveats

The package is ESM-oriented because it depends on `@spacebudz/lucid`.

Check these first when a user reports import or runtime failures:

- `package.json` should be compatible with ESM, usually `"type": "module"`.
- `.npmrc` may need:

```ini
@jsr:registry=https://npm.jsr.io
```

- Node execution may need `--experimental-wasm-modules`, especially when the environment or runner does not already provide it.
- If the user hits an engine mismatch, inspect their installed `@minswap/sdk` package metadata rather than assuming the repo snapshot is identical.

## Adapter Choice

Use this decision rule:

- `BlockfrostAdapter`: default choice when the user already has Blockfrost credentials or wants the simplest public data provider path.
- `MaestroAdapter`: use when the user already has Maestro credentials or wants Maestro-specific infrastructure.
- `MinswapAdapter`: mention only for explicit self-hosted syncer requests.

## Public Package Surface

Prefer root imports from `@minswap/sdk`.

High-value exports for normal app usage:

- Adapters: `BlockfrostAdapter`, `MaestroAdapter`
- Networks: `NetworkId`, `NetworkEnvironment`
- Assets: `ADA`, `Asset`
- Read-only helpers: adapter methods such as `getV1Pools` with a required pagination object, `getV2PoolByPair`, `getV2PoolPrice`
- Pure calculations: `calculateSwapExactIn`, `calculateSwapExactOut`, `calculateDeposit`, `calculateWithdraw`, `calculateAmountWithSlippageTolerance`, `DexV2Calculation`
- Primary transaction workflows: `Dex`, `DexV2`, `Stableswap`, `StableswapCalculation`
- Lucid helpers: `getBackendBlockfrostLucidInstance`, `getBackendMaestroLucidInstance`
- Secondary exports: `LbeV2`, `Dao`, `ExpiredOrderMonitor`

Avoid teaching imports from package internals like `@minswap/sdk/src/...` or repo files outside the published root export.
