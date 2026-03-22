# Aggregator API Reference

## Contents

- Base URL
- Common types
- Shared rules
- GET `/ada-price`
- GET `/wallet`
- POST `/tokens`
- POST `/estimate`
- POST `/build-tx`
- POST `/finalize-and-submit-tx`
- GET `/pending-orders`
- POST `/cancel-tx`
- Swap flow
- Cancellation flow

## Base URL

Use:

```text
https://agg-api.minswap.org/aggregator
```

## Common Types

```ts
type AggregatorProtocol =
  | "MinswapV2"
  | "Minswap"
  | "MinswapStable"
  | "MuesliSwap"
  | "Splash"
  | "SundaeSwapV3"
  | "SundaeSwap"
  | "VyFinance"
  | "CswapV1"
  | "WingRidersV2"
  | "WingRiders"
  | "WingRidersStableV2"
  | "Spectrum"
  | "SplashStable";

type AggregatorAsset = {
  token_id: string;
  logo?: string | null;
  ticker?: string | null;
  is_verified?: boolean | null;
  price_by_ada?: number | null;
  project_name?: string | null;
  decimals?: number | null;
};

type SupportedCurrency =
  | "aed"
  | "ars"
  | "aud"
  | "bdt"
  | "bhd"
  | "bmd"
  | "brl"
  | "cad"
  | "chf"
  | "clp"
  | "cny"
  | "czk"
  | "dkk"
  | "eur"
  | "gbp"
  | "hkd"
  | "huf"
  | "idr"
  | "ils"
  | "inr"
  | "jpy"
  | "krw"
  | "kwd"
  | "lkr"
  | "mmk"
  | "mxn"
  | "myr"
  | "ngn"
  | "nok"
  | "nzd"
  | "php"
  | "pkr"
  | "pln"
  | "rub"
  | "sar"
  | "sek"
  | "sgd"
  | "thb"
  | "try"
  | "twd"
  | "uah"
  | "usd"
  | "vef"
  | "vnd"
  | "xdr"
  | "zar";

type RouteHop = {
  pool_id: string;
  protocol: AggregatorProtocol;
  lp_token: string;
  token_in: string;
  token_out: string;
  amount_in: string;
  amount_out: string;
  min_amount_out: string;
  lp_fee: string;
  dex_fee: string;
  deposits: string;
  price_impact: number;
};

type TimePoint = {
  value: number;
  timestamp: number;
};
```

## Shared Rules

- ADA is represented as `lovelace`.
- Native assets use `<policyId><tokenNameHex>`.
- Amounts are frequently strings, not numbers.
- `amount_in_decimal` is endpoint-specific:
  - On `GET /wallet` and `GET /pending-orders`, it changes response amount formatting.
  - On `POST /estimate` and `POST /build-tx`, it changes request amount interpretation.
- Minswap protocols remain included in routing even when protocol filters are used.
- `include_protocols` overrides `exclude_protocols` if both are provided.

## GET `/ada-price`

Purpose:

- Get the current ADA price in a requested fiat currency.

Query type:

```ts
type GetAdaPriceQuery = {
  currency: SupportedCurrency;
};
```

Response type:

```ts
type GetAdaPriceResponse = {
  currency: string;
  value: {
    change_24h: number;
    price: number;
  } | null;
};
```

Notes:

- `currency` is required.
- The response `value` can be `null` if price data is unavailable.

## GET `/wallet`

Purpose:

- Query wallet ADA balance, minimum lovelace, and token balances.

Query type:

```ts
type GetWalletQuery = {
  address: string;
  amount_in_decimal?: boolean;
};
```

Response type:

```ts
type WalletBalanceEntry = {
  asset: AggregatorAsset;
  amount: string;
};

type GetWalletResponse = {
  wallet: string;
  ada: string;
  minimum_lovelace: string;
  balance: WalletBalanceEntry[];
  amount_in_decimal?: boolean;
};
```

Notes:

- `address` supports both Cbor and Hex input formats.
- The response normalizes the wallet address to Cbor format.
- `amount_in_decimal=true` changes returned amounts to decimal strings rather than smallest-unit strings.

## POST `/tokens`

Purpose:

- Search and filter tokens with pagination.

Request type:

```ts
type SearchTokensRequest = {
  query: string;
  only_verified: boolean;
  assets?: string[];
  search_after?: string[];
};
```

Response type:

```ts
type SearchTokensResponse = {
  tokens: AggregatorAsset[];
  search_after?: string[];
};
```

Notes:

- `query` and `only_verified` are required.
- Use `search_after` from the prior response to fetch the next page.
- `assets` is an allowlist of token ids in `<policyId><tokenNameHex>` format.

## POST `/estimate`

Purpose:

- Estimate the best swap route and output amount across supported DEX protocols.

Request type:

```ts
type EstimateRequest = {
  amount: string;
  token_in: string;
  token_out: string;
  slippage: number;
  include_protocols?: AggregatorProtocol[];
  exclude_protocols?: AggregatorProtocol[];
  allow_multi_hops?: boolean;
  partner?: string;
  amount_in_decimal?: boolean;
};
```

Response type:

```ts
type EstimateResponse = {
  token_in: string;
  token_out: string;
  amount_in: string;
  amount_out: string;
  min_amount_out: string;
  total_lp_fee: string;
  total_dex_fee: string;
  deposits: string;
  avg_price_impact: number;
  paths: RouteHop[][];
  aggregator_fee: string;
  aggregator_fee_percent: number;
  amount_in_decimal?: boolean;
};
```

Notes:

- `amount`, `token_in`, `token_out`, and `slippage` are required.
- `token_in` and `token_out` must differ.
- `exclude_protocols` cannot remove Minswap protocols.
- Multi-hop routing can improve price but increases hop count and total fees.

## POST `/build-tx`

Purpose:

- Build an unsigned Cardano transaction from a prior estimate configuration.

Request type:

```ts
type BuildTxEstimate = {
  amount: string;
  token_in: string;
  token_out: string;
  slippage: number;
  include_protocols?: AggregatorProtocol[];
  exclude_protocols?: AggregatorProtocol[];
  allow_multi_hops?: boolean;
  partner?: string;
};

type BuildTxRequest = {
  sender: string;
  min_amount_out: string;
  estimate: BuildTxEstimate;
  inputs_to_choose?: string[];
  amount_in_decimal?: boolean;
};
```

Response type:

```ts
type BuildTxResponse = {
  cbor: string;
};
```

Notes:

- `sender`, `min_amount_out`, and `estimate` are required.
- `sender` is a bech32 wallet address.
- `estimate` must match the prior `/estimate` call fields.
- `amount_in_decimal` belongs at the top level of `/build-tx`, not inside `estimate`.
- The official Minswap docs state `min_amount_out` must be greater than or equal to the estimate response `min_amount_out`.
- The returned `cbor` is unsigned and must be signed by the wallet.

## POST `/finalize-and-submit-tx`

Purpose:

- Submit a signed transaction to the Cardano network.

Request type:

```ts
type FinalizeAndSubmitTxRequest = {
  cbor: string;
  witness_set: string;
};
```

Response type:

```ts
type FinalizeAndSubmitTxResponse = {
  tx_id: string;
};
```

Notes:

- `cbor` must be the unsigned CBOR returned by `/build-tx`.
- `witness_set` is the wallet-produced signature witness data.

## GET `/pending-orders`

Purpose:

- List pending swap orders for a wallet.

Query type:

```ts
type GetPendingOrdersQuery = {
  owner_address: string;
  amount_in_decimal?: boolean;
};
```

Response type:

```ts
type PendingOrder = {
  owner_address: string;
  protocol: AggregatorProtocol;
  token_in: AggregatorAsset;
  token_out: AggregatorAsset;
  amount_in: string;
  min_amount_out: string;
  created_at: number;
  tx_in: string;
  dex_fee: string;
  deposit: string;
};

type GetPendingOrdersResponse = {
  orders: PendingOrder[];
  amount_in_decimal?: boolean;
};
```

Notes:

- `owner_address` is required and must be bech32.
- `amount_in_decimal=true` changes returned amounts to decimal strings.
- An empty `orders` array is valid when there are no pending orders.

## POST `/cancel-tx`

Purpose:

- Build an unsigned transaction that cancels pending orders.

Request type:

```ts
type CancelOrderInput = {
  tx_in: string;
  protocol: AggregatorProtocol;
};

type CancelTxRequest = {
  sender: string;
  orders: CancelOrderInput[];
};
```

Response type:

```ts
type CancelTxResponse = {
  cbor: string;
};
```

Notes:

- `sender` and `orders` are required.
- `sender` is a bech32 wallet address.
- `orders` must contain between 1 and 6 entries.
- Each `tx_in` uses the `<tx_hash>#<output_index>` format.

## Swap Flow

Use this sequence for swap execution:

1. Call `POST /estimate`.
2. Call `POST /build-tx` with matching estimate inputs.
3. Sign the returned `cbor` with the user's wallet.
4. Call `POST /finalize-and-submit-tx`.

## Cancellation Flow

Use this sequence for order cancellation:

1. Call `GET /pending-orders`.
2. Select up to 6 target orders.
3. Call `POST /cancel-tx`.
4. Sign the returned `cbor`.
5. Submit through `POST /finalize-and-submit-tx`.
