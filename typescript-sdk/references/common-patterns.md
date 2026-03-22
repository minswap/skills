# Common Patterns

## Contents

- Read-only Blockfrost setup
- Read-only Maestro setup
- Quote a V2 pool price
- List V1 pools
- Use pure calculation helpers
- Build a V1 swap transaction
- Build a stableswap order
- Build a V2 swap transaction

## Read-Only Blockfrost Setup

```ts
import { BlockFrostAPI } from "@blockfrost/blockfrost-js";
import { BlockfrostAdapter, NetworkId } from "@minswap/sdk";

const blockfrost = new BlockFrostAPI({
  projectId: process.env.BLOCKFROST_PROJECT_ID!,
  network: "mainnet",
});

const adapter = new BlockfrostAdapter(NetworkId.MAINNET, blockfrost);
```

## Read-Only Maestro Setup

```ts
import { Configuration, MaestroClient } from "@maestro-org/typescript-sdk";
import { MaestroAdapter, NetworkId } from "@minswap/sdk";

const maestro = new MaestroClient(
  new Configuration({
    apiKey: process.env.MAESTRO_API_KEY!,
    network: "Mainnet",
  })
);

const adapter = new MaestroAdapter(NetworkId.MAINNET, maestro);
```

## Quote A V2 Pool Price

```ts
import { ADA, Asset } from "@minswap/sdk";

const minAsset = Asset.fromString(
  "29d222ce763455e3d7a09a665ce554f00ac89d2e99a1a83d267170c64d494e"
);

const pool = await adapter.getV2PoolByPair(ADA, minAsset);
if (!pool) {
  throw new Error("Pool not found");
}

const [adaPerMin, minPerAda] = await adapter.getV2PoolPrice({ pool });
```

Use `Asset.fromString("lovelace")` or the exported `ADA` constant for ADA.

## List V1 Pools

`getV1Pools` requires a pagination argument even for simple read-only queries.

```ts
const pools = await adapter.getV1Pools({
  page: 1,
  count: 10,
  order: "asc",
});
```

## Use Pure Calculation Helpers

Use these when the user wants quoting or slippage logic without building a transaction.

```ts
import {
  DexV2Calculation,
  calculateAmountWithSlippageTolerance,
} from "@minswap/sdk";

const amountOut = DexV2Calculation.calculateAmountOut({
  reserveIn: pool.reserveA,
  reserveOut: pool.reserveB,
  amountIn: 5_000_000n,
  tradingFeeNumerator: pool.feeA[0],
});

const minimumAmountOut = calculateAmountWithSlippageTolerance({
  slippageTolerancePercent: 20,
  amount: amountOut,
  type: "down",
});
```

For V1-style math, use helpers such as `calculateSwapExactIn`, `calculateSwapExactOut`, `calculateDeposit`, and `calculateWithdraw`.

## Build A V1 Swap Transaction

```ts
import {
  ADA,
  Asset,
  Dex,
  calculateSwapExactIn,
} from "@minswap/sdk";

const assetOut = Asset.fromString(
  "29d222ce763455e3d7a09a665ce554f00ac89d2e99a1a83d267170c64d494e"
);

const pool = await adapter.getV1PoolById({
  id: "<pool-id>",
});
if (!pool) {
  throw new Error("Pool not found");
}

const amountIn = 10_000_000n;
const { amountOut } = calculateSwapExactIn({
  amountIn,
  reserveIn: pool.reserveA,
  reserveOut: pool.reserveB,
});

const minimumAmountOut = (amountOut * 80n) / 100n;

const tx = await new Dex(lucid).buildSwapExactInTx({
  sender: address,
  availableUtxos,
  amountIn,
  assetIn: ADA,
  assetOut,
  minimumAmountOut,
  isLimitOrder: false,
});
```

Use `Dex` for V1 order construction when you are working with V1 pool state and want to build deposit, withdraw, zap, or swap transactions directly from a Lucid instance.

## Build A Stableswap Order

```ts
import {
  Asset,
  StableOrder,
  Stableswap,
  StableswapCalculation,
} from "@minswap/sdk";

const lpAsset = Asset.fromString("<stable-pool-lp-asset>");
const amountIn = 10n;

const amountOut = StableswapCalculation.calculateSwapAmount({
  inIndex: 0,
  outIndex: 1,
  amountIn,
  amp: pool.amp,
  multiples: config.multiples,
  datumBalances: pool.datum.balances,
  fee: config.fee,
  adminFee: config.adminFee,
  feeDenominator: config.feeDenominator,
});

const tx = await new Stableswap(lucid).createBulkOrdersTx({
  sender: address,
  availableUtxos,
  options: [
    {
      lpAsset,
      type: StableOrder.StepType.SWAP,
      assetInAmount: amountIn,
      assetInIndex: 0n,
      assetOutIndex: 1n,
      minimumAssetOut: amountOut,
    },
  ],
});
```

Use `Stableswap` when the pool uses indexed assets and amplified stable-swap math rather than the standard V1 or V2 formulas.

## Build A V2 Swap Transaction

```ts
import { BlockFrostAPI } from "@blockfrost/blockfrost-js";
import {
  ADA,
  Asset,
  BlockfrostAdapter,
  DexV2,
  DexV2Calculation,
  NetworkId,
  OrderV2,
  calculateAmountWithSlippageTolerance,
  getBackendBlockfrostLucidInstance,
} from "@minswap/sdk";

const projectId = process.env.BLOCKFROST_PROJECT_ID!;
const address = process.env.CARDANO_ADDRESS!;
const networkId = NetworkId.MAINNET;
const minAsset = Asset.fromString(
  "29d222ce763455e3d7a09a665ce554f00ac89d2e99a1a83d267170c64d494e"
);

const lucid = await getBackendBlockfrostLucidInstance(
  networkId,
  projectId,
  "https://cardano-mainnet.blockfrost.io/api/v0",
  address
);

const adapter = new BlockfrostAdapter(
  networkId,
  new BlockFrostAPI({
    projectId,
    network: "mainnet",
  })
);

const pool = await adapter.getV2PoolByPair(ADA, minAsset);
if (!pool) {
  throw new Error("Pool not found");
}

const amountIn = 5_000_000n;
const amountOut = DexV2Calculation.calculateAmountOut({
  reserveIn: pool.reserveA,
  reserveOut: pool.reserveB,
  amountIn,
  tradingFeeNumerator: pool.feeA[0],
});

const minimumAmountOut = calculateAmountWithSlippageTolerance({
  slippageTolerancePercent: 20,
  amount: amountOut,
  type: "down",
});

const tx = await new DexV2(lucid, adapter).createBulkOrdersTx({
  sender: address,
  orderOptions: [
    {
      type: OrderV2.StepType.SWAP_EXACT_IN,
      amountIn,
      assetIn: ADA,
      direction: OrderV2.Direction.A_TO_B,
      minimumAmountOut,
      lpAsset: pool.lpAsset,
      isLimitOrder: false,
      killOnFailed: false,
    },
  ],
});
```

Use `Dex` for V1 order construction and `DexV2` for V2 order construction. Keep the example scoped to the exact order type the user asked for rather than dumping every supported order variant.
