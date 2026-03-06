# Maverick Payments API Documentation

Complete REST API documentation for [Maverick Payments](https://maverickpayments.com/) payment gateway.

## Base URLs

- **Sandbox:** `https://sandbox-gateway.maverickpayments.com`
- **Production:** `https://gateway.maverickpayments.com`

## Authentication

Bearer Token in the `Authorization` header:

```
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Documentation Structure

| File | Description |
| --- | --- |
| [general-information.md](./general-information.md) | Authentication, errors, pagination, filtering |
| [card-payments.md](./card-payments.md) | Sale, Authorization, Capture, Refund, Tokenization, Webhooks |
| [customervault.md](./customervault.md) | Customer management, card storage, billing, shipping, recurring payments |
| [hosted-fields.md](./hosted-fields.md) | Client-side JavaScript tokenization (PCI-compliant) |
| [hosted-form.md](./hosted-form.md) | Server-side hosted payment form generation |
| [3dsecure.md](./3dsecure.md) | 3D Secure authentication flow |
| [response-codes.md](./response-codes.md) | CVV, AVS, and transaction response codes |
| [transaction-reporting.md](./transaction-reporting.md) | List and view transactions |
| [reporting.md](./reporting.md) | Authorizations, batches, payouts, chargebacks, statements |
| [ach-payments.md](./ach-payments.md) | ACH/bank transfer payments |
| [account-updater.md](./account-updater.md) | Automatic card update service |
| [gateway-test-cards.md](./gateway-test-cards.md) | Test card numbers for sandbox testing |
| [platforms.md](./platforms.md) | Platform integrator and reseller endpoints |

## Key Endpoints

### Card Payments
- `POST /payment/sale` — Charge a card
- `POST /payment/auth` — Authorize without capture
- `POST /payment/capture` — Capture an authorization
- `POST /payment/refund` — Refund a transaction
- `POST /payment/generate-token` — Tokenize a card without charging

### Customer Vault
- `POST /customer-vault/customer` — Create a customer
- `POST /customer-vault/card` — Add a card to a customer
- `POST /customer-vault/recurring-payment` — Set up recurring billing

### Hosted Fields
- Client-side JavaScript library for PCI-compliant card entry
- Tokenizes card data before it reaches your server

## Source

Extracted from the official [Maverick Payments Developer Documentation](https://developers.maverickpayments.com/).
