# Maverick Payments API Documentation

Scraped from https://developers.maverickpayments.com/ (Postman collection) on 2026-03-06.

## Base URLs
- **Sandbox:** `https://sandbox-gateway.maverickpayments.com`
- **Production:** `https://gateway.maverickpayments.com`
- **Sandbox Dashboard:** `https://sandbox-dashboard.maverickpayments.com/login` (merchant@demo.com / Merchant20%)

## Authentication
Bearer Token in `Authorization` header. Tokens in project `.env` file.

## CDV Terminal IDs
- Sandbox: `20`
- Production: `639363`

## Files (read the one relevant to your task)

| File | What's in it | When to read |
|------|-------------|--------------|
| `card-payments.md` | Sale, Authorization, Capture, Refund, Partial Refund, Tokenization, Webhooks | Processing payments, charging cards, refunds |
| `customervault.md` | Customer CRUD, Card storage, Billing/Shipping, Recurring Payments | Storing tokenized cards, recurring billing |
| `hosted-fields.md` | Client-side JS tokenization (PCI-compliant card entry) | Building the public booking form |
| `hosted-form.md` | Hosted payment form generation | Alternative to hosted fields |
| `response-codes.md` | CVV, AVS, and transaction response codes | Interpreting payment results |
| `gateway-test-cards.md` | Test card numbers for sandbox | Testing payments |
| `3dsecure.md` | 3D Secure authentication flow | If 3DS is needed |
| `transaction-reporting.md` | List/view transactions via API | Transaction history |
| `reporting.md` | Authorizations, Batches, Payouts, Chargebacks, Statements | Financial reporting |
| `ach-payments.md` | ACH/bank transfer payments | If ACH is needed later |
| `account-updater.md` | Automatic card update service | Keeping stored cards current |
| `general-information.md` | Auth, errors, pagination, filters | General API usage |
| `postman-collection.json` | Raw Postman collection (structured JSON) | Programmatic reference |

## Key Endpoints for CDV

### Immediate needs (Phase 1):
1. **POST `/payment/sale`** — Charge a card (card-payments.md)
2. **POST `/payment/generate-token`** — Tokenize a card without charging (card-payments.md)
3. **POST `/payment/refund`** — Refund a transaction (card-payments.md)
4. **Hosted Fields JS** — PCI-compliant card entry on booking form (hosted-fields.md)
5. **CustomerVault** — Store tokenized cards for future charges (customervault.md)

### Current CFML flow (process_new.cfm):
- POST `/payment/sale` with raw card number, terminal.id, amount, card details, order details
- Response: `status.status` = "Approved"/"Declined", `status.reason`, `card.verification.cvv/address`
- Staff clicks Accept/Reject → updates invoices table

### New system flow (to build):
1. Guest enters card on booking form → Hosted Fields JS tokenizes → token stored (never raw card)
2. Staff clicks "Charge Deposit" → POST `/payment/sale` with token instead of card number
3. Response displayed → staff accepts/rejects → invoice + transaction updated
