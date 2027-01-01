# Keymint Next.js Starter

A Next.js app with Keymint license management — create licenses, validate activations, and receive webhooks.

## Quick Start

```bash
npm install
cp .env.example .env.local   # then fill in your keys
npm run dev
```

## Configuration

Copy `.env.example` to `.env.local` and set:

| Variable | Description |
|---|---|
| `KEYMINT_ADMIN_API_KEY` | Admin API key (server-side license management). Must not be restricted to a product: the customer endpoints refuse product-restricted keys |
| `KEYMINT_CLIENT_API_KEY` | Client API key (activation/validation) |
| `KEYMINT_PRODUCT_ID` | Your product ID |
| `KEYMINT_WEBHOOK_SECRET` | Webhook signing secret: 64 hex characters, no prefix (the webhook route refuses requests until it is set) |
| `LICENSE_API_SECRET` | Shared secret for `POST /api/licenses` (the route refuses requests until it is set). Generate with `openssl rand -hex 32` |

## What's Included

- **License API route** — `POST /api/licenses` to create licenses with customer details. It uses your **admin** key, so it requires `Authorization: Bearer $LICENSE_API_SECRET` and is meant to be called from your own backend. In production, create licenses from your payment provider's webhook after a successful checkout instead of exposing this route.
- **Webhook receiver** — `POST /api/webhooks/keymint` with HMAC-SHA256 signature verification
- **License service** — create, block, unblock, query, and validate licenses
- **Dashboard page** — `/dashboard/licenses` with setup instructions

## Project Structure

```
src/
├── app/
│   ├── page.tsx                      # Landing page
│   ├── layout.tsx                    # Root layout
│   ├── api/
│   │   ├── licenses/route.ts        # License creation endpoint
│   │   └── webhooks/keymint/route.ts # Webhook receiver
│   └── dashboard/
│       └── licenses/page.tsx         # License management UI
└── lib/
    └── license-service.ts            # Keymint API wrapper
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/licenses` | Create a license (`customerEmail` required; `Authorization: Bearer $LICENSE_API_SECRET`) |
| `POST` | `/api/webhooks/keymint` | Receive Keymint webhook events |

## Links

- [Keymint — Software Licensing API](https://keymint.dev)
- [Keymint API docs](https://keymint.dev/docs)
- [Keymint Dashboard](https://app.keymint.dev)

## License

The code in this starter is under the [MIT License](LICENSE).
