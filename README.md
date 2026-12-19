# miaPOS plugin for Claude

Add **miaPOS checkout** to an online shop or web app with Claude. Customers pay by QR code or jump straight into their banking app. The money moves account-to-account through **MIA**, Moldova's instant payment system.

The plugin knows the miaPOS e-commerce API and its pitfalls, and can test your integration end to end on the **miaPOS test environment**. Claude can create a test payment, simulate the buyer paying it and check the callback signature for you. **The plugin never moves real money:** its payment tools work only on the test environment.

| Market | Status |
|---|---|
| Moldova (MIA instant payments, MDL) | live |
| Romania (RoPay) | contact our team for integration support: [miapos.eu/en/support](https://miapos.eu/en/support?utm_source=claude-plugin&utm_campaign=ro) |

## Install (Claude Code)

```
/plugin marketplace add miapos/claude-plugin
/plugin install miapos@miapos
```

Then just ask, for example:

- "Add miaPOS checkout to my Express shop."
- "Set up the miaPOS WooCommerce module and test a payment in the sandbox."
- "Why does my miaPOS callback signature check fail?"
- "Review my miaPOS integration before we go live."
- "Take a test payment of 170 MDL for an order and tell me when the money has arrived." (no website needed)

## Use it in Lovable

The skill `miapos-lovable-checkout` teaches Lovable to add miaPOS checkout to an app: server code, a payments table, a signed callback route, a reconciliation job and a payments admin page, on the test environment first.

1. In Lovable, open **Account settings → Personal skills → Import skills** (or, as a workspace admin, **Workspace settings → Skills → Add → Import from GitHub**) and paste:
   `https://github.com/miapos/claude-plugin/tree/main/skills/miapos-lovable-checkout`
2. Optional: add `https://mcp.miapos.eu/mcp` as a custom MCP chat connector, with no authentication. Lovable can then look up the API and check callback signatures while it builds.
3. Ask: "Add payment with miaPOS to my app." Lovable stores four secrets. On the test environment it can set the public test values (base URL, merchant ID, terminal ID) itself; the secret key, for the test environment ([ask for one](https://miapos.eu/en/support)) and for production, goes only through its **Add secret** form. It is a large change: on Lovable's Free plan it used up a day's credits.
4. Publish the app, then pay a test order. miaPOS cannot reach the editor preview, so callbacks arrive only at the published address.

## What's inside

**Skills**

| Skill | Use it for |
|---|---|
| `integrate-miapos-checkout` | Choose a ready module (WooCommerce, OpenCart, CS-Cart), the PHP SDK or the HTTP API, then implement token → payment → redirect → callback → status → reconciliation. Also: take one payment without a website, by sending the buyer a link and polling the status |
| `verify-miapos-callback` | The exact signature algorithm, a real test vector, and handlers in Node.js, Python and PHP |
| `miapos-go-live` | Pre-launch audit of an integration: credentials, idempotency, reconciliation, test evidence |
| `miapos-lovable-checkout` | The same checkout in a Lovable app: secrets, payments table, server functions, the checkout widget, callback route, scheduled reconciliation, admin page. Its `references/shared/` is generated from the three skills above by `scripts/sync-shared.mjs` |

**MCP server** `https://mcp.miapos.eu/mcp`. No login. Payment tools work only on the test environment.

| Tool | What it does |
|---|---|
| `search_docs` | Search the miaPOS developer documentation |
| `get_api_reference` | Endpoints, fields, statuses and errors as observed on the live sandbox |
| `check_site` | Check a shop's site for checkout readiness (HTTPS, platform, plugin fit) |
| `sandbox_create_payment` | Create a test payment and get its checkout page and QR |
| `sandbox_simulate_payment` | Simulate the buyer paying the test payment (about 10 s). Hosts ask before running it: the final status cannot be undone |
| `sandbox_payment_status` | Current status, plus the signed callback the sandbox sent |
| `verify_callback_signature` | Check a callback body and signature against the sandbox key, or a key you provide |

## Ready modules and SDK

- WooCommerce: [miapos/mia-pay-gateway-for-woocommerce](https://github.com/miapos/mia-pay-gateway-for-woocommerce)
- OpenCart 3: [miapos/mia-pay-gateway-for-opencart](https://github.com/miapos/mia-pay-gateway-for-opencart)
- CS-Cart: [miapos/mia-pay-gateway-for-cscart](https://github.com/miapos/mia-pay-gateway-for-cscart)
- PHP SDK: [miapos/mia-pay-ecomm-php-sdk](https://github.com/miapos/mia-pay-ecomm-php-sdk), installed straight from GitHub:

  ```bash
  composer config repositories.miapos vcs https://github.com/miapos/mia-pay-ecomm-php-sdk
  composer require miapos/mia-pos-sdk
  ```

- Protocol docs: [miapos/mia-pay-ecomm-integration](https://github.com/miapos/mia-pay-ecomm-integration)

## Privacy

The MCP server needs no account. It processes only what you send it: test payment parameters, callback bodies, a site URL for `check_site`. It does not store your code. Details: [miapos.eu/en/legal/privacy](https://miapos.eu/en/legal/privacy).

## Support

[miapos.eu/en/support](https://miapos.eu/en/support) · info@miapos.eu

## License

MIT © Finergy Tech
