# Aggregator Widget Reference

## Contents

- Installation
- React setup
- HTML setup
- Props
- Wallet shape
- Asset rules
- Protocol values
- Display modes
- Theming

## Installation

Choose the package manager that matches the user's project.

```bash
npm install @minswap/aggregator-widget
```

```bash
yarn add @minswap/aggregator-widget
```

```bash
pnpm install @minswap/aggregator-widget
```

## React Setup

```tsx
import { Widget } from "@minswap/aggregator-widget";

function App() {
  return <Widget partnerCode="your-partner-code" displayMode="full" />;
}
```

## HTML Setup

Use this only for plain HTML pages or quick demos without a React build pipeline.

```html
<!DOCTYPE html>
<html>
  <head>
    <link
      rel="stylesheet"
      href="https://esm.sh/@minswap/aggregator-widget/dist/index.css"
    />
  </head>
  <body>
    <div id="minswap-widget"></div>
    <script type="importmap">
      {
        "imports": {
          "react": "https://esm.sh/react",
          "react-dom": "https://esm.sh/react-dom",
          "react-dom/": "https://esm.sh/react-dom/",
          "react/jsx-runtime": "https://esm.sh/react/jsx-runtime",
          "@minswap/aggregator-widget": "https://esm.sh/@minswap/aggregator-widget?external=react,react-dom"
        }
      }
    </script>
    <script type="module" src="https://esm.sh/tsx"></script>
    <script type="text/babel">
      import React from "react";
      import ReactDOMClient from "react-dom/client";
      import { Widget } from "@minswap/aggregator-widget";

      ReactDOMClient.createRoot(
        document.getElementById("minswap-widget")
      ).render(<Widget displayMode="full" partnerCode="your-partner-code" />);
    </script>
  </body>
</html>
```

## Props

| Prop | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `wallet` | `WalletApi` | No | - | Let the widget handle wallet connection when omitted. |
| `partnerCode` | `string` | No | - | Partner identifier from Minswap. |
| `defaultAsset` | `string` | No | - | Preselected native token. Do not use ADA here. |
| `selectableAssets` | `string[]` | No | All assets | ADA is always included. |
| `allowedProtocols` | `Protocol[]` | No | All protocols | Minswap protocols remain included. |
| `displayMode` | `"button" \| "full"` | No | `"full"` | Choose inline widget or launcher button. |
| `trigger` | `ReactNode` | No | - | Custom trigger for button mode. |

## Partner Code

Use `partnerCode` when the user wants partner attribution or revenue tracking.

To obtain it:

1. Visit `minswap.org/partners`.
2. Create a new application.
3. Copy the partner code from the dashboard.
4. Pass it to the widget as `partnerCode`.

## Wallet Shape

Use this wallet shape when the host app provides wallet integration:

```ts
type WalletApi = Pick<
  Cip30WalletApi,
  "getUnusedAddresses" | "getUsedAddresses" | "signTx"
> & {
  id: string;
};
```

Required fields:

- `getUnusedAddresses`
- `getUsedAddresses`
- `signTx`
- `id`

## Asset Rules

Use asset strings in the `<policyId><tokenNameHex>` format.

Examples:

```ts
const minToken =
  "29d222ce763455e3d7a09a665ce554f00ac89d2e99a1a83d267170c64d494e";
```

```ts
const selectableAssets = [
  "29d222ce763455e3d7a09a665ce554f00ac89d2e99a1a83d267170c64d494e",
  "af65a4734e8a22f43128913567566d2dde30d3b3298306d6317570f60014df104d494e20496e7465726e",
];
```

Rules:

- `defaultAsset` cannot be ADA.
- Use `"lovelace"` to represent ADA when needed.
- ADA stays available even when `selectableAssets` is restricted.

## Protocol Values

Supported protocol names:

```ts
type Protocol =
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
```

Example:

```ts
const allowedProtocols = ["MuesliSwap", "SundaeSwap", "VyFinance"];
```

Keep in mind that Minswap protocol variants remain available even when this list is restricted.

## Display Modes

Inline widget:

```tsx
<Widget partnerCode="your-partner-code" displayMode="full" />
```

Button launcher:

```tsx
<Widget
  partnerCode="your-partner-code"
  displayMode="button"
  trigger={<button className="custom-button">Open Swap</button>}
/>
```

## Theming

Available preset themes:

- `default-light`
- `default-dark`
- `green-light`
- `green-dark`
- `violet-light`
- `violet-dark`

Apply a preset theme by adding `data-ms-theme` to the root HTML element:

```html
<html data-ms-theme="green-dark">
  <!-- Your content -->
</html>
```

For custom theming, override widget CSS variables after the default stylesheet:

```css
:root {
  --ms-itr-tone-pri: #c4e1bc;
  --ms-itr-tone-hl: #4c7f3a;
  --ms-itr-tone-sub: #2f5025;
  --ms-bd-hl-df: #2f5025;
  --ms-itr-tentSec-df: #2f5025;
  --ms-itr-tentSec-sub: #2f5025;
}
```

Include the custom stylesheet after the widget CSS so it overrides the defaults:

```html
<head>
  <!-- Other stylesheets -->
  <link rel="stylesheet" href="your-custom-theme.css" />
</head>
```

The listed variables are only examples. For the full set, inspect the widget in browser DevTools and look for CSS variables with the `--ms-` prefix.
