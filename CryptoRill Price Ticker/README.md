# CryptoRill Price Ticker

A live cryptocurrency price ticker built with the free
[`@cryptorill/web-components`](https://github.com/cryptorill/web-components)
library. It renders a price, 24-hour change, and sparkline for a single asset.

## Usage

Open [`index.html`](./index.html) in a browser, or copy the snippet:

```html
<script
  type="module"
  src="https://unpkg.com/@cryptorill/web-components@1"
></script>

<cryptorill-price-ticker
  symbol="BTC"
  name="Bitcoin"
  theme="dark"
></cryptorill-price-ticker>
```

## Notes

- The component fetches live market data from the public CryptoRill API.
- No API key, account, or payment information is required.
- Themes: `dark`, `light`, and `gradient`.
- See the [live demo](https://demo.cryptorill.com) and the
  [component documentation](https://github.com/cryptorill/web-components/tree/main/packages/web-components).
