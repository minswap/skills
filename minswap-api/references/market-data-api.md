# Market Data API Reference

## Contents

- Base URL
- Rate limiting
- HTTP status codes
- Error response format
- Common types
- Assets API
- Pools API

## Base URL

Use:

```text
https://api-mainnet-prod.minswap.org
```

## Rate Limiting

- The API can return `429 Too Many Requests`.
- Production integrations should use retry logic with exponential backoff.

## HTTP Status Codes

| Status | Description | Notes |
| --- | --- | --- |
| `200` | Success | Request completed successfully |
| `400` | Bad Request | Invalid parameters or request format |
| `401` | Unauthorized | Authentication failed if required |
| `404` | Not Found | Resource not found |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Server error |

## Error Response Format

```ts
type ErrorResponse = {
  statusCode: number;
  code: string;
  error: string;
  message: string;
};
```

## Common Types

```ts
type Asset = {
  currency_symbol: string;
  token_name: string;
  is_verified: boolean;
  metadata?: AssetMetadata;
  social_links?: SocialLinks;
};

type AssetMetadata = {
  name?: string;
  decimals: number;
  ticker?: string;
  url?: string;
  logo?: string;
  description?: string;
};

type SocialLinks = {
  website?: string;
  discord?: string;
  telegram?: string;
  twitter?: string;
  coingecko?: string;
  coin_market_cap?: string;
};

enum Protocol {
  MinswapV1 = "Minswap";
  MinswapV2 = "MinswapV2";
  MinswapStable = "MinswapStable";
}

enum SortDirection {
  Ascending = "asc";
  Descending = "desc";
}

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

type TimeSeriesPeriod = "1d" | "1w" | "1M" | "6M" | "1y" | "all";

type CandlestickInterval =
  | "1m"
  | "5m"
  | "15m"
  | "30m"
  | "1h"
  | "2h"
  | "4h"
  | "6h"
  | "12h"
  | "1d"
  | "1w"
  | "1M";

type Ohlcv = {
  open: number;
  high: number;
  low: number;
  close: number;
  volume: number;
  timestamp: number;
};

type TimeSeriesPoint = {
  value: number;
  timestamp: number;
};
```

## Assets API

### GET `/v1/assets`

Purpose:

- Retrieve a paginated list of assets for discovery or search UIs.

Query type:

```ts
type GetAssetsQuery = {
  term?: string;
  limit?: number;
  only_verified?: boolean;
  search_after?: string[];
};
```

Response type:

```ts
type GetAssetsResponse = {
  search_after: string[] | undefined;
  assets: Asset[];
};
```

Notes:

- `term` default: `""`
- `limit` default: `20`, min `1`, max `100`
- `only_verified` default: `false`
- Use `search_after` from the previous response for pagination.

### POST `/v1/assets/metrics`

Purpose:

- Retrieve ranked asset metrics for analytics or leaderboard views.

Request type:

```ts
type AssetMetricsSortField =
  | "price_change_1h"
  | "price_change_24h"
  | "price_change_7d"
  | "volume_1h"
  | "volume_24h"
  | "volume_7d"
  | "liquidity"
  | "market_cap"
  | "fully_diluted"
  | "total_supply"
  | "circulating_supply";

type GetAssetMetricsRequest = {
  term?: string;
  limit?: number;
  only_verified?: boolean;
  search_after?: string[];
  sort_direction?: "asc" | "desc";
  sort_field?: AssetMetricsSortField;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type AssetMetric = {
  asset: Asset;
  price_change_1h: number;
  price_change_24h: number;
  price_change_7d: number;
  volume_1h: number;
  volume_24h: number;
  volume_7d: number;
  total_supply: number;
  circulating_supply: number;
  created_at?: string;
  created_tx_id?: string;
  categories?: string[];
  price: number;
  liquidity: number;
  market_cap: number;
  fully_diluted: number;
};

type GetAssetMetricsResponse = {
  search_after: string[] | undefined;
  asset_metrics: AssetMetric[];
};
```

Notes:

- `term` default: `""`
- `limit` default: `20`, min `1`, max `100`
- `only_verified` default: `true`
- `sort_direction` default: `desc`
- `sort_field` default: `volume_24h`
- Omit `currency` to receive values in ADA.

### GET `/v1/assets/:id/metrics`

Purpose:

- Retrieve detailed metrics for a single asset.

Query type:

```ts
type GetAssetMetricsByIdQuery = {
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetAssetMetricsByIdResponse = {
  asset: Asset;
  price_change_1h: number;
  price_change_24h: number;
  price_change_7d: number;
  volume_1h: number;
  volume_24h: number;
  volume_7d: number;
  total_supply: number;
  circulating_supply: number;
  created_at?: string;
  created_tx_id?: string;
  categories?: string[];
  price: number;
  liquidity: number;
  market_cap: number;
  fully_diluted: number;
};
```

Notes:

- The official docs name the `asset` field type as `RestAssetMetadata`, but the visible shape matches `Asset`.

### GET `/v1/assets/:id/price/candlestick`

Purpose:

- Retrieve OHLCV price candlesticks for a single asset.

Query type:

```ts
type GetAssetPriceCandlestickQuery = {
  start_time?: number;
  end_time?: number;
  limit?: number;
  interval: CandlestickInterval;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetAssetPriceCandlestickResponse = Ohlcv[];
```

Notes:

- `limit` default: `500`, min `1`, max `1000`

### GET `/v1/assets/:id/price/timeseries`

Purpose:

- Retrieve simplified asset price history for a selected period.

Query type:

```ts
type GetAssetPriceTimeseriesQuery = {
  period: TimeSeriesPeriod;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetAssetPriceTimeseriesResponse = TimeSeriesPoint[];
```

Notes:

- Results are sorted by timestamp in ascending order.

## Pools API

### POST `/v1/pools/metrics`

Purpose:

- Retrieve ranked pool metrics for analytics, discovery, or comparison views.

Request type:

```ts
type PoolMetricsSortField = "volume_24h" | "volume_7d" | "liquidity";

type GetPoolMetricsRequest = {
  term?: string;
  limit?: number;
  only_verified?: boolean;
  search_after?: string[];
  sort_direction?: "asc" | "desc";
  sort_field: PoolMetricsSortField;
  protocols?: Array<"Minswap" | "MinswapV2" | "MinswapStable">;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type PoolMetricsListItem = {
  lp_asset: Asset;
  type: Protocol;
  asset_a: Asset;
  asset_b: Asset;
  liquidity_raw: number;
  liquidity_a_raw: number;
  liquidity_b_raw: number;
  trading_fee_tier: number[];
  trading_fee_apr?: number;
  volume_24h: number;
  volume_7d: number;
  trading_fee_24h: number;
  trading_fee_7d: number;
  liquidity: number;
  liquidity_a: number;
  liquidity_b: number;
};

type GetPoolMetricsResponse = {
  search_after: string[] | undefined;
  pool_metrics: PoolMetricsListItem[];
};
```

Notes:

- `term` default: `""`
- `limit` default: `20`, min `1`, max `100`
- `only_verified` default: `false`
- `sort_direction` default: `desc`
- `sort_field` is documented as required, with documented default `liquidity`
- `protocols` is limited to Minswap-hosted protocol variants
- The official docs type block labels `lp_asset`, `asset_a`, and `asset_b` as `AssetMetadata`, but the published examples use full `Asset`-shaped objects.

### GET `/v1/pools/:id/metrics`

Purpose:

- Retrieve detailed metrics for a single pool.

Query type:

```ts
type GetPoolMetricsByIdQuery = {
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetPoolMetricsByIdResponse = {
  lp_asset: Asset;
  type: Protocol;
  asset_a: Asset;
  asset_b: Asset;
  liquidity_raw: number;
  liquidity_a_raw: number;
  liquidity_b_raw: number;
  trading_fee_tier: number[];
  trading_fee_apr: number;
  volume_24h: number;
  volume_7d: number;
  trading_fee_24h: number;
  trading_fee_7d: number;
  liquidity: number;
  liquidity_a: number;
  liquidity_b: number;
};
```

Notes:

- The official docs type block labels `lp_asset`, `asset_a`, and `asset_b` as `AssetMetadata`, but the published example uses full `Asset`-shaped objects.
- Unlike the list response, `trading_fee_apr` is documented as non-optional here.

### GET `/v1/pools/:id/price/candlestick`

Purpose:

- Retrieve OHLCV price candlesticks for a single pool.

Query type:

```ts
type GetPoolPriceCandlestickQuery = {
  start_time?: number;
  end_time?: number;
  limit?: number;
  interval: CandlestickInterval;
};
```

Response type:

```ts
type GetPoolPriceCandlestickResponse = Ohlcv[];
```

Notes:

- `limit` default: `500`, min `1`, max `1000`
- Results are sorted by timestamp in ascending order.

### GET `/v1/pools/:id/price/timeseries`

Purpose:

- Retrieve simplified pool price history.

Query type:

```ts
type GetPoolPriceTimeseriesQuery = {
  period: TimeSeriesPeriod;
};
```

Response type:

```ts
type GetPoolPriceTimeseriesResponse = TimeSeriesPoint[];
```

Notes:

- Results are sorted by timestamp in ascending order.

### GET `/v1/pools/:id/volume/timeseries`

Purpose:

- Retrieve pool trading-volume history.

Query type:

```ts
type GetPoolVolumeTimeseriesQuery = {
  period: TimeSeriesPeriod;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetPoolVolumeTimeseriesResponse = TimeSeriesPoint[];
```

### GET `/v1/pools/:id/tvl/timeseries`

Purpose:

- Retrieve pool total-value-locked history.

Query type:

```ts
type GetPoolTvlTimeseriesQuery = {
  period: TimeSeriesPeriod;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetPoolTvlTimeseriesResponse = TimeSeriesPoint[];
```

### GET `/v1/pools/:id/fees/timeseries`

Purpose:

- Retrieve pool accumulated fee history.

Query type:

```ts
type GetPoolFeesTimeseriesQuery = {
  period: TimeSeriesPeriod;
  currency?: SupportedCurrency;
};
```

Response type:

```ts
type GetPoolFeesTimeseriesResponse = TimeSeriesPoint[];
```
