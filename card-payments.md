# Card Payments

> 
In the payment gateway, your requests need to always include the system `terminal.id`. Within itself the system `terminal.id` contains DBA, MID, and terminal TID information, this way we always ensure that you are using the correct MID and TID if you have more than one.

## Card Payment Webhooks

### Payment Transaction Created

Notification upon the creation of a payment transaction.

{
    ...
    "module": "transaction",
    "action": "create",
    ...
}

### Refund Transaction Created

Notification upon refund creation.

{
    ...
    "module": "transaction",
    "action": "refund",
    ...
}

### Recurring Transaction Created

Notification upon recurring creation.  

{
    ...
    "module": "transaction",
    "action": "reccuring",
    ...
}

### High Risk Authorization Warning

High risk authorization events that you can subscribe to.

> 
Please note: the high risk authorization features must be enabled for your gateway's terminal. If utilizing the internal dashboard gateway, navigate to terminal settings and enable high risk validation. 

***High risk authorization objects.***

| Fields | Description | Type |
| --- | --- | --- |
| id | The unique ID assigned by our system to every event. | Integer |
| module | Event source or domain. For this payload: transaction. | String |
| action | Triggering action name. For this payload: highRiskAuthorizationWarning. | String |
| date | Timestamp when the event occurred (UTC). | String |
| data.merchant.dba | Merchant’s doing‑business‑as name. | String |
| data.merchant.mid | The Merchant Identification Number (MID) | Integer |
| data.previousAuthorization.amount | The amount of the authorization | Number |
| data.previousAuthorization.cardNumber | Masked PAN (BIN + masked digits + last 4). | String |
| data.previousAuthorization.transactionDate | Timestamp of the prior authorization. | String |
| data.previousAuthorization.url | The unique payment ID that is assigned per transaction from the system. | String |
| previousAuthorization.amount | The original transaction amount. | Number |
| data.previousAuthorization.url | Link to the prior authorization | String |
| data.priorChargeback[] | List of known chargebacks associated with the merchant or account that are relevant to the risk signal. | Array of Objects |
| data.priorChargeback[].date | Chargeback date/time. | String |
| data.priorChargeback[].reasonDesc | Chargeback reason description. | String |
| data.priorChargeback[].chargebackDetected | Direction/association of the chargeback (e.g., “Against You”). | String |
| data.priorChargeback[].url | Link to the chargeback record. | String |
***Example***

{
  "id": 999,
  "module": "transaction",
  "action": "highRiskAuthorizationWarning",
  "date": "2026-02-03 23:39:42",
  "data": {
    "merchant": {
      "dba": "Acme Corp",
      "mid": 123456789    },    
      "previousAuthorization": {
      "amount": 68,
      "cardNumber": "411111******1111",
      "transactionDate": "2026-02-03 23:39:42",
      "url": "http://examle.com"    },    
      "priorChargeback": [
      {
        "date": "2026-02-03 23:39:42",
        "reasonDesc": "Cancelled Recurring",
        "chargebackDetected": "Against You",
        "url": "http://example.com"
      }
    ]
  }
}

## POST Authorization

`POST https://gateway.maverickpayments.com/payment/auth`

The Auth method initializes an authorization-only transaction. Authorization-only transactions are not included in the batch for settlement.

A separate capture request must be submitted in order for the transaction to be settled.

> 
The suggested authorization period is **10 days**. You need to capture a payment within the authorization period to collect the funds of the transaction. Note, the authorization period can vary by issuer and/or card brand, it is your responsibility to ensure whatever window period is appropriate for your use case. 

> 
**It is important to note that these requests need to always include the system** **`terminal.id`** **for which you are making a payment.** 

**Object**

| Fields | Description | Type | Filterable | Required | Readonly | Level 1 | Level 2 | Level 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Unique ID of the payment record | Integer | Yes | No | Yes | No | No | No |
| terminal | Terminal Object | Object | No | Yes | No |  |  |  |
| terminal.id | Dashboard Terminal ID | Integer | Yes | Yes | No | Yes | Yes | Yes |
| amount | Payment amount | Number | No | Yes | No | Yes | Yes | Yes |
| source | Transaction source Internet, Phone and Mail | ENUM | Yes | Yes | No | Yes | Yes | Yes |
| origin | Origin of the transaction (i.e. Website, CRM, etc) | String | Yes | No | No | No | No | No |
| level | Desired level of the payment 1, 2 or 3 | ENUM | Yes | Yes | No | Yes | Yes | No |
| threeds | 3DS Object | Object | No | Yes | No |  |  |  |
| threeds.id | The ID that is returned from the 3DS response | Integer | No | Yes | No | Yes | Yes | Yes |
| card | Card details | Object | No | Yes | No |  |  |  |
| card.name | Cardholder name | String | No | Conditional | No | Yes | Yes | Yes |
| card.number | Card number | Integer | No | Conditional | No | Yes | Yes | Yes |
| card.cvv | Card security code / CVV | Integer | No | Conditional | No | Yes | Yes | Yes |
| card.exp | Card expiration date /Format: mm/yy | String | No | Conditional | No | Yes | Yes | Yes |
| card.save | Save the card details for future use Yes or No. This will return a token | ENUM | No | No | No | No | No | No |
| card.store | Yes or No. This indicates if the transaction is a Card On File (COF) or Merchant Initiated Transaction (MIT) type. For use with Visa only | ENUM | No | No | No | No | No | No |
| card.token | Card token. This is used for saved card and for future billing. | String | No | Conditional | No | No | No | No |
| card.verification | Verification object | Object | No | No | Yes |  |  |  |
| card.verification.cvv | The card security code verification response. | String | No | No | Yes | No | No | No |
| card.verification.address | The Address Verification System response. | String | No | No | Yes | No | No | No |
| card.address | Card billing address details | Object | No | No | No |  |  |  |
| card.address.country | Card billing country | String | No | No | No | Yes | Yes | Yes |
| card.address.state | Card billing state | String | No | No | No | Yes | Yes | Yes |
| card.address.city | Card billing city | String | No | No | No | Yes | Yes | Yes |
| card.address.street | Card billing street | String | No | No | No | Yes | Yes | Yes |
| card.address.zip | Card billing zip | String | No | No | No | Yes | Yes | Yes |
| card.networkTransactionId | This field is a unique network transaction identifier for all card types. If used in consecutive Visa/Mastercard transactions, it indicates the transaction is being processed using a card in the customer wallet. | String | No | No | Yes | Yes | Yes | Yes |
| contact | Contact object | Object | No | No | No |  |  |  |
| contact.name | Contact name | String | No | No | No | No | No | No |
| contact.phone | Contact phone | String | No | No | No | No | No | No |
| contact.email | Contact email | String | No | No | No | No | No | No |
| sendReceipt | Send receipt on Sale or Capture action. This parameter requires contact.email to be provided. Yes or No. | ENUM | No | No | No | No | No | No |
| externalId | Unique record identifiers from a system outside of Payment Gateway | String | Yes | No | No | No | No | No |
| isRecurring | Set this flag to Yes if the payment request comes from a recurring system | Boolean | No | No | No | No | No | No |
| split | If this is a split Tender transaction. This will return an ID that needs to be provided in the next sequence | Yes or No | String | No | No | No | Yes | Yes |
| ip | IP Object | Object | No | No | No |  |  |  |
| ip.address | Cardholder IP address | String | Yes | No | No | No | No | No |
| ip.isp | Internet Service Provider | String | No | No | No | No | No | No |
| ip.type | The type of the IP | String | No | No | No | No | No | No |
| ip.location | IP location Object | Object | No | No | No |  |  |  |
| ip.location.city | City | String | No | No | No | No | No | No |
| ip.location.state | State | String | No | No | No | No | No | No |
| ip.location.country | Country | String | No | No | No | No | No | No |
| ip.location.zip | ZIP Code | String | No | No | No | No | No | No |
| ip.info | Info | Object | No | No | No |  |  |  |
| ip.info.isAnonymous | Anonymous Check | Boolean | No | No | No | No | No | No |
| ip.info.isAnonymousVpn | Anonymous VPN | Boolean | No | No | No | No | No | No |
| ip.info.isPublicProxy | Public Proxy | Boolean | No | No | No | No | No | No |
| ip.info.isHostingProvider | Hosting Provider IP | Boolean | No | No | No | No | No | No |
| ip.info.isTorExitNode | Tor Exit Node of the IP | Boolean | No | No | No | No | No | No |
| order | Order details | Object | No | No | No |  |  |  |
| order.id | Purchase order | String | No | No | No | No | Yes | Yes |
| order.date | Purchase order date | Date | No | No | No | No | No | Yes |
| order.invoice | Order invoice number | String | No | No | No | No | No | Yes |
| order.summaryCommodityCode | The international description code of the overall goods/services being supplied. | String | No | No | No | No | No | Yes |
| order.description | Also referred to as Soft Descriptor. The text on the cardholder's statement that describes the purchase. If the order.description is sent, it will be forwarded in the authorization and capture for all card types. | String | No | No | No | No | Yes | Yes |
| order.supplierRefNo | Supplier reference number | String | No | No | No | No | Yes | No |
| order.customer | Customer details | Object | No | No | No |  |  |  |
| order.customer.identifier | Customer reference identifier | String | No | No | No | No | No | No |
| order.customer.vat | Customer's government assigned tax identification number | String | No | No | No | No | No | No |
| order.shipping | Order shipping details | Object | No | No | No |  |  |  |
| order.shipping.fromZip | Shipping from zip code | String | No | No | No | No | No | Yes |
| order.shipping.toZip | Destination zip code | String | No | No | No | No | Yes | Yes |
| order.shipping.toCountry | Destination county code | String | No | No | No | No | No | Yes |
| order.shipping.cost | Shipping cost | Number | No | No | No | No | No | Yes |
| order.shipping.dutyCost | Shipping duty cost | Number | No | No | No | No | No | Yes |
| order.tax | Order tax details | Object | No | No | No |  |  |  |
| order.tax.amount | Sales tax | Number | No | No | No | No | Yes | Yes |
| order.tax.details | Additional sales tax information | Array | No | No | No |  |  |  |
| order.tax.details.type | The type of sales tax applied | String | No | No | No | No | No | Yes |
| order.tax.details.amount | The sales tax amount applied to the order | Number | No | No | No | No | No | Yes |
| order.tax.details.rate | Tax rate (Allowed range 0.01-100) | Number | No | No | No | No | No | Yes |
| order.tax.details.category | Service, Duty, VAT, Alternate, National TaxExempt | ENUM | No | No | No | No | No | Yes |
| order.products | Array containing product objects. [Description of product object is shown below] | Array | No | No | No |  |  |  |
| order.discounts | Order discounts details | Object | No | No | No |  |  |  |
| order.discounts.amount | Discounts amount | Number | No | No | No | No | No | Yes |
| order.discounts.details | Discount | Object | No | No | No |  |  |  |
| order.discounts.details.name | Discount name | String | No | No | No | No | No | Yes |
| order.discounts.details.amount | Discount amount | Number | No | No | No | No | No | Yes |
| order.discounts.details.percentage | Discount percentage | Number | No | No | No | No | No | Yes |
| order.discounts.details.priority | Discount priority | Integer | No | No | No | No | No | Yes |
| feeTransaction | In cases where a fee is run as a separate transaction on another terminal | Object | No | No | Yes |  |  |  |
| feeTransaction.id | Fee Transaction ID | Integer | No | No | Yes | No | No | No |
| feeTransaction.type | The type of sales tax applied | String | No | No | Yes | No | No | No |
| feeTransaction.amount | The sales tax amount applied to the order | Number | No | No | Yes | No | No | No |
| batch | Object | Object | No | No | Yes |  |  |  |
| batch.id | Batch ID | Integer | Yes | No | Yes | No | No | No |
| batch.number | Batch Number | Integer | No | No | Yes | No | No | No |
| batch.batchedOn | Date when batch was generated | Datetime | No | No | Yes | No | No | No |
| status | Status Object | Object | No | No | Yes |  |  |  |
| status.status | Status | String | Yes | No | Yes | No | No | No |
| status.reason | Description | String | No | No | Yes | No | No | No |
> 
If you pass the `level` parameter in your request, we will validate the field requirements of the level you have requested. In the event of an incomplete validation we will return an error with the missing fields. 

> 
If a transaction has a `batch` information in the response, this means that this transaction has batched. 

Products Object

| Fields | Description | Type | Filterable | Required | Readonly | Level 1 | Level 2 | Level 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Product ID | String | No | No | No | No | No | Yes |
| name | Product Name | String | No | No | No | No | No | Yes |
| price | Product Price | Number | No | No | No | No | No | Yes |
| quantity | Product Quantity | Integer | No | No | No | No | No | Yes |
| measurementUnit | Product Measurment Unit | String | No | No | No | No | No | Yes |
| commodityCode | Product commodity code. It should contain a maximum of 12 characters. Only letters, numbers and space are allowed | String | No | No | No | No | No | Yes |

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "1.99",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5309572686772257,
    "exp": "12/30",
    "cvv": 998,
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  },
  "contact": {
    "email": "test@testemail.com"
  },
  "sendReceipt": "Yes"
}
```

**Response: Auth** (Status 200)

```json
{
  "id": 876,
  "amount": "1.99",
  "origin": null,
  "type": "Auth",
  "level": 1,
  "authCode": "VTLMC1",
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": "John Wick",
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "1212MCC111863**"
  },
  "contact": {
    "name": null,
    "phone": null,
    "email": "test@testemail.com"
  },
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": false,
  "history": [],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.183",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 15:23:44",
  "createdOn": "2023-05-09 15:23:44"
}
```

---

## POST Sale

`POST https://gateway.maverickpayments.com/payment/sale`

The Sale method creates a new authorization and a capture request by default.

> 
**It is important to note that these requests need to always include the system** **`terminal.id`** **for which you are making a payment.** 

Sale transactions are settled automatically while auth-only transactions are not included in the batch for settlement.

> 
Keep in mind the required fields in order to initiate a sale transaction. If you want to perform level 2 or level 3 the required fields are outlined below. 

| Fields | Level 2 | Level 3 | Visa | Mastercard | AMEX (Level 2 Only) |
| --- | --- | --- | --- | --- | --- |
| order.id | No | Yes | Yes | Yes | No |
| order.date | No | Yes | Yes | No | No |
| order.invoice | No | Yes | Yes | No | No |
| order.summaryCommodityCode | No | Yes | Yes | No | No |
| order.description | No | No | No | No | Yes |
| order.supplierRefNo | No | No | No | No | Yes |
| order.customer.id | No | No | No | No | Yes |
| order.customer.vat | No | Yes | Yes | No | No |
| order.shipping.fromZip | No | Yes | Yes | Yes | No |
| order.shipping.toZip | No | Yes | Yes | Yes | Yes |
| order.shipping.toCountry | No | Yes | Yes | Yes | No |
| order.shipping.cost | No | Yes | Yes | Yes | No |
| order.shipping.dutyCost | No | Yes | Yes | Yes | No |
| order.tax.amount | Yes | Yes | Yes | Yes | Yes |
| order.tax.details.type | Yes | Yes | Yes | Yes | No |
| order.tax.details.amount | Yes | Yes | Yes | Yes | No |
| order.tax.details.rate | Yes | Yes | Yes | No | No |
| order.tax.details.category | Yes | Yes | Yes | Yes | No |
| order.products | No | Yes | Yes | Yes | No |
| order.discount.amount | No | Yes | Yes | Yes | No |
**Object**

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the payment record | Integer | Yes | No | Yes |
| terminal | Terminal Object | Object | No | Yes | No |
| terminal.id | Dashboard Terminal ID | Integer | Yes | Yes | No |
| amount | Payment amount | Number | No | Yes | No |
| source | Transaction source Internet, Phone and Mail | ENUM | Yes | Yes | No |
| origin | Origin of the transaction (i.e. Website, CRM, etc) | String | Yes | No | No |
| level | Desired level of the payment 1, 2 or 3 | ENUM | Yes | Yes | No |
| threeds | 3DS Object | Object | No | Yes | No |
| threeds.id | The ID that is returned from the 3DS response | Integer | No | Yes | No |
| card | Card details | Object | No | Yes | No |
| card.name | Cardholder name | String | No | Conditional | No |
| card.number | Card number | Integer | No | Conditional | No |
| card.cvv | Card security code / CVV | Integer | No | Conditional | No |
| card.exp | Card expiration date /Format: mm/yy | String | No | Conditional | No |
| card.save | Save the card details for future use Yes or No. This will return a token | ENUM | No | No | No |
| card.store | Yes or No. This indicates if the transaction is a Card On File (COF) or Merchant Initiated Transaction (MIT) type. For use with Visa only | ENUM | No | No | No |
| card.token | Card token. This is used for saved card and for future billing. | String | No | Conditional | No |
| card.verification | Verification object | Object | No | No | Yes |
| card.verification.cvv | The card security code verification response. | String | No | No | Yes |
| card.verification.address | The Address Verification System response. | String | No | No | Yes |
| card.address | Card billing address details | Object | No | No | No |
| card.address.country | Card billing country | String | No | No | No |
| card.address.state | Card billing state | String | No | No | No |
| card.address.city | Card billing city | String | No | No | No |
| card.address.street | Card billing street | String | No | No | No |
| card.address.zip | Card billing zip | String | No | No | No |
| card.networkTransactionId | This field is a unique network transaction identifier for all card types. If used in consecutive Visa/Mastercard transactions, it indicates the transaction is being processed using a card in the customer wallet. | String | No | No | Yes |
| contact | Contact object | Object | No | No | No |
| contact.name | Contact name | String | No | No | No |
| contact.phone | Contact phone | String | No | No | No |
| contact.email | Contact email | String | No | No | No |
| sendReceipt | Send receipt on Sale or Capture action. This parameter requires contact.email to be provided. Yes or No. | ENUM | No | No | No |
| externalId | Unique record identifiers from a system outside of Payment Gateway | String | Yes | No | No |
| isRecurring | Set this flag to Yes if the payment request comes from a recurring system | Boolean | No | No | No |
| split | Yes or NoIf this is a split Tender transaction. This will return an ID that needs to be provided in the next sequence | String | No | No | No |
| ip | IP Object | Object | No | No | No |
| ip.address | Cardholder IP address | String | Yes | No | No |
| ip.isp | Internet Service Provider | String | No | No | No |
| ip.type | The type of the IP | String | No | No | No |
| ip.location | IP location Object | Object | No | No | No |
| ip.location.city | City | String | No | No | No |
| ip.location.state | State | String | No | No | No |
| ip.location.country | Country | String | No | No | No |
| ip.location.zip | ZIP Code | String | No | No | No |
| ip.info | Info | Object | No | No | No |
| ip.info.isAnonymous | Anonymous Check | Boolean | No | No | No |
| ip.info.isAnonymousVpn | Anonymous VPN | Boolean | No | No | No |
| ip.info.isPublicProxy | Public Proxy | Boolean | No | No | No |
| ip.info.isHostingProvider | Hosting Provider IP | Boolean | No | No | No |
| ip.info.isTorExitNode | Tor Exit Node of the IP | Boolean | No | No | No |
| order | Order details | Object | No | No | No |
| order.id | Purchase order | String | No | No | No |
| order.date | Purchase order date | Date | No | No | No |
| order.invoice | Order invoice number | String | No | No | No |
| order.summaryCommodityCode | The international description code of the overall goods/services being supplied. | String | No | No | No |
| order.description | Also referred to as Soft Descriptor. The text on the cardholder's statement that describes the purchase. If the order.description is sent, it will be forwarded in the authorization and capture for all card types. | String | No | No | No |
| order.supplierRefNo | Supplier reference number | String | No | No | No |
| order.customer | Customer details | Object | No | No | No |
| order.customer.identifier | Customer reference identifier | String | No | No | No |
| order.customer.vat | Customer's government assigned tax identification number | String | No | No | No |
| order.shipping | Order shipping details | Object | No | No | No |
| order.shipping.fromZip | Shipping from zip code | String | No | No | No |
| order.shipping.toZip | Destination zip code | String | No | No | No |
| order.shipping.toCountry | Destination county code | String | No | No | No |
| order.shipping.cost | Shipping cost | Number | No | No | No |
| order.shipping.dutyCost | Shipping duty cost | Number | No | No | No |
| order.tax | Order tax details | Object | No | No | No |
| order.tax.amount | Sales tax | Number | No | No | No |
| order.tax.details | Additional sales tax information | Array | No | No | No |
| order.tax.details.type | The type of sales tax applied | String | No | No | No |
| order.tax.details.amount | The sales tax amount applied to the order | Number | No | No | No |
| order.tax.details.rate | Tax rate (Allowed range 0.01-100) | Number | No | No | No |
| order.tax.details.category | Service, Duty, VAT, Alternate, National TaxExempt | ENUM | No | No | No |
| order.products | Product/s details | Object | No | No | No |
| order.products.id | Product ID | String | No | No | No |
| order.products.name | Product name | String | No | No | No |
| order.products.price | Product price | Number | No | No | No |
| order.products.quantity | Product quantity | Integer | No | No | No |
| order.products.measurementUnit | Product measurement unit | String | No | No | No |
| order.products.commodityCode | Product commodity code | String | No | No | No |
| order.discount | Order discounts details | Object | No | No | No |
| order.discount.amount | Discounts amount | Number | No | No | No |
| order.discount.details | Discount | Object | No | No | No |
| order.discount.details.name | Discount name | String | No | No | No |
| order.discount.details.amount | Discount amount | Number | No | No | No |
| order.discount.details.percentage | Discount percentage | Number | No | No | No |
| order.discount.details.priority | Discount priority | Integer | No | No | No |
| feeTransaction | In cases where a fee is run as a separate transaction on another terminal | Object | No | No | Yes |
| feeTransaction.id | Fee Transaction ID | Integer | No | No | Yes |
| feeTransaction.type | The type of sales tax applied | String | No | No | Yes |
| feeTransaction.amount | The sales tax amount applied to the order | Number | No | No | Yes |
| batch | Object | Object | No | No | Yes |
| batch.id | Batch ID | Integer | Yes | No | Yes |
| batch.number | Batch Number | Integer | No | No | Yes |
| batch.batchedOn | Date when batch was generated | Datetime | No | No | Yes |
| status | Status Object | Object | No | No | Yes |
| status.status | Status | String | Yes | No | Yes |
| status.reason | Description | String | No | No | Yes |
> 
If you pass the `level` parameter in your request, we will validate the field requirements of the level you have requested. In the event of an incomplete validation we will return an error with the missing fields. 

> 
If a transaction has a `batch` information in the response, this means that this transaction has batched.

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "2.10",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5309572686772257,
    "exp": "12/30",
    "cvv": 998,
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  },
  "contact": {
    "email": "test@testemail.com"
  },
  "sendReceipt": "Yes"
}
```

**Response: Sale** (Status 200)

```json
{
  "id": 874,
  "amount": "2.10",
  "origin": null,
  "type": "Auth",
  "level": 1,
  "authCode": "VTLMC1",
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": "John Wick",
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "1212MCC111736**"
  },
  "contact": {
    "name": null,
    "phone": null,
    "email": "test@testemail.com"
  },
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": true,
  "history": [
    {
      "id": 875,
      "type": "Capture",
      "amount": "2.10",
      "createdOn": "2023-05-09 15:03:50"
    }
  ],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.197",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 15:03:51",
  "createdOn": "2023-05-09 15:03:48"
}
```

**Response: Example Level 3 Request** (Status N/A)

```json
{
  "id": 206,
  "amount": "1.10",
  "origin": "API",
  "type": "Auth",
  "level": 3,
  "authCode": "TAS054",
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 481771
  },
  "threeds": {
    "id": null,
    "eci": null,
    "aav": null,
    "cavv": null
  },
  "card": {
    "bin": 453922,
    "name": "John Doe",
    "number": 4489,
    "exp": "2030-12-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "000000000007903"
  },
  "contact": {
    "name": "John Doe",
    "phone": "800-888-8888",
    "email": "jdoe@test.com"
  },
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": true,
  "history": [
    {
      "id": 207,
      "type": "Capture",
      "amount": "1.10",
      "createdOn": "2025-05-16 06:59:04"
    }
  ],
  "order": {
    "id": "00001",
    "date": "2023-06-08",
    "invoice": "INV001",
    "description": "Order Description",
    "note": null,
    "summaryCommodityCode": "1A b",
    "supplierRefNo": "SRN101",
    "tax": {
      "amount": "0.01",
      "details": [
        {
          "type": "Sales",
          "amount": "0.01",
          "rate": "10.00",
          "category": "VAT"
        }
      ]
    },
    "discount": {
      "amount": "0.05"
    },
    "customer": {
      "id": "Customer101",
      "vat": "Customer VAT"
    },
    "shipping": {
      "fromZip": "91770",
      "toZip": "90004",
      "toCountry": "USA",
      "cost": "0.01",
      "dutyCost": "0.01"
    }
  },
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "123.123.123.123",
    "isp": "China Unicom",
    "type": "residential",
    "location": {
      "city": "Beijing",
      "state": "BJ",
      "country": "CN",
      "zip": null
    },
    "info": {
      "isAnonymous": "No",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2025-05-16 06:59:05",
  "createdOn": "2025-05-16 06:59:02"
}
```

---

## POST Capture

`POST https://gateway.maverickpayments.com/payment/<id>/capture`

The capture method marks an Auth transaction for settlement, therefore the transaction ID is needed. This method also allows adjustments of the transaction amount.

> 
If your request does not include the `amount`, our system will settle the full transaction with no changes in the `amount` field and vice versa.

> 
You can perform **multiple capture requests** for a specific auth transaction until you reach the authorized amount. After that, you must submit a new authorization request to capture additional amounts.

Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the capture record | Integer | Yes | No | Yes |
| terminal | Terminal Object | Object | No | Yes | No |
| terminal.id | Dashboard Terminal ID | Integer | Yes | Yes | No |
| amount | Amount of the capture | Number | No | No | No |
| partial | Partial Object | Object | No | No | No |
| partial.total | Total payments | Integer | No | No | No |
| partial.sequence | Current payment sequence number | Integer | No | No | No |
| sendReceipt | Send receipt | Integer | No | No | No |

```json
{
  "amount": "1.99",
  "partial": {
    "total": null,
    "sequence": null
  }
}
```

**Response: Capture** (Status 200)

```json
{
  "amount": "1.99",
  "partial": {
    "total": null,
    "sequence": null
  }
}
```

---

## POST Partial Capture

`POST https://gateway.maverickpayments.com/payment/<id>/capture`

We provide the functionality to create partial captures.

If `partial` is included in the request the gateway marks the specified transaction amount for settlement.

> 
When performing partial capture it is required to pass the `sequence` and `total` to indicate how many partial captures will be performed.

```json
{
  "terminal": {
    "id": 24
  },
  "amount": 0.9,
  "partial": {
    "sequence": "1",
    "total": "2"
  }
}
```

**Response: Partial Capture** (Status 200)

```json
{
  "amount": "0.90",
  "partial": {
    "total": "2",
    "sequence": "1"
  }
}
```

---

## POST Refund

`POST https://gateway.maverickpayments.com/payment/<id>/refund
`

The refund method is used to refund/void an authorized or settled transaction. This method will void or reverse the transaction based on the card network.

> 
**Important:** We do not allow refunds without `transaction.id` and an `amount` that exceeds the captured of the original transaction. 

We support additional data for a refund request. If no amount is specified in the request, the system will return the full amount of the original transaction. You need to provide any discount and tax amount that was in the original transaction to perform a partial refund.

> 
**Important:** In a refund request if the `amount` is present but the `order.tax` and `order.discounts` amounts are not present, the `amount` must be less than or equal to the subtotal amount of the original order. 

The system will create a new transaction id for all refund transactions.

- If the original transaction has been settled, the new transaction id created by the return will be processed offline and will not generate an auth code.

- If the original transaction has not been settled, we link the original transaction to the return transaction. The gateway automatically reverses the transaction and an auth code will be generated.

Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the refund record | Integer | Yes | No | Yes |
| terminal | Terminal Object | Object | No | Yes | No |
| terminal.id | Dashboard Terminal ID | Integer | Yes | Yes | No |
| amount | Amount of the refund | Number | No | No | No |

```json
{
  "id": 883,
  "amount": "1.99",
  "origin": "API",
  "type": "Return",
  "level": 1,
  "authCode": null,
  "parent": {
    "id": 882
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": null,
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": null,
      "address": null
    },
    "networkTransactionId": null
  },
  "contact": null,
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": false,
  "history": [],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "216.73.161.60",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10013"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "Yes",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 15:51:36",
  "createdOn": "2023-05-09 15:51:36"
}
```

**Response: Refund** (Status 200)

```json
{
  "id": 883,
  "amount": "1.99",
  "origin": "API",
  "type": "Return",
  "level": 1,
  "authCode": null,
  "parent": {
    "id": 882
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": null,
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": null,
      "address": null
    },
    "networkTransactionId": null
  },
  "contact": null,
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": false,
  "history": [],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "216.73.161.60",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10013"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "Yes",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 15:51:36",
  "createdOn": "2023-05-09 15:51:36"
}
```

---

## POST Partial Refund

`POST https://gateway.maverickpayments.com/payment/<id>/refund
`

You are allowed to perform a partial refund by providing a lower `amount` than the original captured transaction if no `amount` is provided the transaction will be fully refunded. You need to provide any discount and tax amount that was in the original transaction to perform a partial refund.

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "1.10",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5146312200000035,
    "exp": "12/30",
    "cvv": "998",
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  },
  "ip": {
    "address": "123.123.123.123"
  }
}
```

**Response: Partial Refund** (Status 200)

```json
{
  "id": 884,
  "amount": "0.99",
  "origin": "API",
  "type": "Return",
  "level": 1,
  "authCode": null,
  "parent": {
    "id": 884
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": null,
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": null,
      "address": null
    },
    "networkTransactionId": null
  },
  "contact": null,
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": false,
  "history": [],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.192",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 15:56:59",
  "createdOn": "2023-05-09 15:56:59"
}
```

---

## POST Soft/Dynamic Descriptor

`POST https://gateway.maverickpayments.com/payment/sale`

Soft Descriptor or Dynamic Descriptor functionality gives you the ability to modify the statement descriptor on a per-transaction basis. Using this feature, you gain the ability to change this information according to your discretion and needs.

> 
In order to use this functionality always include `order.description` in your **Sale** or **Auth** requests.

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "9.99",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5146312200000035,
    "exp": "12/30",
    "cvv": "998",
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  },
  "order": {
    "description": "Grandmas Cookie Store"
  }
}
```

**Response: Sale with Dynamic Descriptor** (Status 200)

```json
{
  "id": 887,
  "amount": "9.99",
  "origin": null,
  "type": "Auth",
  "level": 1,
  "authCode": "VTLMC1",
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 514631,
    "name": "John Wick",
    "number": 35,
    "exp": "2030-12-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "1212MCC111168**"
  },
  "contact": {
    "name": null,
    "phone": null,
    "email": null
  },
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": true,
  "history": [
    {
      "id": 888,
      "type": "Capture",
      "amount": "9.99",
      "createdOn": "2023-05-09 16:02:30"
    }
  ],
  "order": {
    "identifier": null,
    "date": null,
    "invoice": null,
    "description": "Grandmas Cookie Store",
    "note": null,
    "summaryCommodityCode": null,
    "supplierRefNo": null,
    "tax": {
      "amount": null,
      "details": []
    },
    "discount": {
      "amount": null
    },
    "customer": {
      "id": null,
      "vat": null
    }
  },
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.198",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 16:02:32",
  "createdOn": "2023-05-09 16:02:29"
}
```

---

## POST Card Authentication

`POST https://gateway.maverickpayments.com/payment/card-authentication`

The Card authentication method supports a zero-dollar authorization. This way you can check that the credit card is valid, and if needed that the card has enough funds on it for the transaction. This type of authorization does not hold any funds on the cardholder account.

> 
A **zero dollar** authorization cannot be submitted for settlement or for return. 

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the payment record | Integer | Yes | No | Yes |
| terminal | Terminal Object | Object | No | Yes | No |
| terminal.id | Dashboard Terminal ID | Integer | Yes | Yes | No |
| amount | Amount of the payment | Number | No | Yes | No |
| source | Where the card details come from Internet or MOTO | ENUM | Yes | Yes | No |
| card | Card details | Object | No | Yes | No |
| card.name | Cardholder name | String | No | Yes | No |
| card.number | Card number | Integer | No | Yes | No |
| card.exp | Card expiration date mm/yy | String | No | Yes | No |
| card.save | Save the card details for future use Yes or No | ENUM | No | Yes | No |
| card.verification | Verification object | Object | No | No | Yes |
| card.verification.cvv | Returns the verification cvv code | String | No | No | Yes |
| card.verification.address | Returns the verification address code | String | No | No | Yes |
| card.address | Card billing address details | Object | No | Yes | No |
| card.address.country | Card billing country | String | No | Yes | No |
| card.address.state | Card billing state | String | No | No | No |
| card.address.city | Card billing city | String | No | Yes | No |
| card.address.street | Card billing street | String | No | Yes | No |
| card.address.zip | Card billing zip | String | No | Yes | No |

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "0.00",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5146312200000035,
    "exp": "12/30",
    "cvv": "998",
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  }
}
```

**Response: Card Authentication** (Status 200)

```json
{
  "amount": "0.00",
  "partial": {
    "total": null,
    "sequence": null
  }
}
```

---

## POST Card Tokenization

`POST https://gateway.maverickpayments.com/payment/generate-token`

Tokenization is the process of exchanging sensitive card data with a unique token without compromising its security when you desire to use this card for **future payments**. A token is up to 64-digit characters.

Keep in mind that when you are using a token for a transaction we also automatically include the `networkTransactionId` in the request.

> 
Tokenization can be performed during a **sale**, **auth** and **cardAuthentication** request when the value of `card.save` parameter is passed as `Yes`. We will generate a secure token for that card. The response will include the first six and the last four digits of the card number in the `card.number` field and a token in the `card.token` field, which can be used in the future in place of a card number.

Although you can tokenize a card in any **sale**, **auth**, and **cardAuthentication** request, as mentioned above, this endpoint can be utilized to generate a token-only request for your convenience.

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| terminal | Terminal Object | Object | No | Yes | No |
| terminal.id | Terminal ID | Integer | No | Yes | No |
| source | Where the card details come from Internet or MOTO | ENUM | No | Yes | No |
| card | Card details | Object | No | Yes | No |
| card.name | Cardholder name | String | No | Yes | No |
| card.number | Card number | Integer | No | Yes | No |
| card.exp | Card expiration date mm/yy | String | No | Yes | No |
| card.cvv | Card security code | Integer | No | Conditional | No |

```json
{
  "terminal": {
    "id": 24
  },
  "source": "Internet",
  "card": {
    "name": "John Wick",
    "number": 5146312200000035,
    "exp": "12/30",
    "cvv": "998"
  }
}
```

**Response: Card Tokenization** (Status 200)

```json
{
  "id": "890",
  "amount": 0,
  "origin": "API",
  "type": "GenerateToken",
  "level": 1,
  "authCode": null,
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 514631,
    "name": "John Wick",
    "number": 35,
    "exp": "2030-12-31",
    "verification": {
      "cvv": null,
      "address": null
    },
    "networkTransactionId": "1212MCC111268**",
    "token": "1kDCZY8x9saJ0035"
  },
  "contact": null,
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": false,
  "history": [],
  "order": null,
  "feeTransaction": null,
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.182",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": null,
  "createdOn": "2023-05-09 16:17:30"
}
```

---

## POST Card Tokenization with Global Token

`POST https://gateway.maverickpayments.com/payment/token-exchange`

Currently we support two types of card tokens. Regular tokens and `Global Tokens`. The difference between the regular and the global token is that the regular token **can only be used on the terminal on which the card was tokenized** whereas the Global Token can be used across all of your terminals.

By default a card is tokenized with a regular token specifically issued for the terminal on which the payment was made. In order to receive `Global Tokens` instead of regular tokens the setting must be explicitly enabled in your terminal settings.

If you have regular token/s which you want to exchange for global tokens (or vice versa) you can use the **token-exchange** endpoint.

> 
To exchange a regular token for a global token, your terminal MUST have the Global Tokens Functionality Enabled. 

> 
**IMPORTANT** The token exchange functionality is not a tokenization endpoint. If you have a regular token issued while the Global Token functionality was disabled for your terminal, then you will not receive a global token for it. In order to do so, you have to tokenize the card again.

```json
{
  "terminal": {
    "id": 1
  },
  "token": "XXXiuS1XiX9w44XX"
}
```

**Response: Token Exchange** (Status 200)

```json
{
  "token": "gt_DOYqyrN888Ci5di0EdH8GhTKhfmzKhdT/7Lr.tnz/k0"
}
```

---

## POST Sale with a Fee Terminal

`POST https://gateway.maverickpayments.com/payment/sale`

In some cases, there can be 2 terminals involved in one transaction. We call this functionality a Fee Terminal.

You can utilize this endpoint if your merchant account is setup to have a separate fee terminal. The transaction will be divided into two separate authorizations and captures.

```json
{
  "terminal": {
    "id": 24
  },
  "amount": "20.99",
  "source": "Internet",
  "level": 1,
  "card": {
    "name": "John Wick",
    "number": 5309572686772257,
    "exp": "12/30",
    "cvv": 998,
    "address": {
      "country": "United State of America",
      "state": "CA",
      "city": "Calabasas",
      "street": "8320",
      "zip": "85284"
    }
  },
  "order": {
    "tax": {
      "amount": 0.23,
      "details": [
        {
          "category": "Service",
          "type": "ServiceFee",
          "amount": 0.23
        }
      ]
    }
  }
}
```

**Response: Sale with a Fee Terminal** (Status 200)

```json
{
  "id": 891,
  "amount": "20.76",
  "origin": null,
  "type": "Auth",
  "level": 1,
  "authCode": "VTLMC1",
  "parent": {
    "id": null
  },
  "terminal": {
    "id": 24
  },
  "threeds": {
    "id": null
  },
  "card": {
    "bin": 530957,
    "name": "John Wick",
    "number": 2257,
    "exp": "2030-12-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "1212MCC111330**"
  },
  "contact": {
    "name": null,
    "phone": null,
    "email": null
  },
  "externalId": null,
  "isRecurring": "No",
  "split": null,
  "refunded": false,
  "captured": true,
  "history": [
    {
      "id": 893,
      "type": "Capture",
      "amount": "20.76",
      "createdOn": "2023-05-09 16:24:04"
    }
  ],
  "order": null,
  "feeTransaction": {
    "id": 892,
    "type": "Sale",
    "amount": "0.23",
    "createdOn": "2023-05-09 16:24:03"
  },
  "batch": {
    "id": null,
    "number": null,
    "batchedOn": null
  },
  "ip": {
    "address": "173.239.211.191",
    "isp": "Ipxo Limited",
    "type": "hosting",
    "location": {
      "city": "New York",
      "state": "NY",
      "country": "US",
      "zip": "10118"
    },
    "info": {
      "isAnonymous": "Yes",
      "isAnonymousVpn": "No",
      "isPublicProxy": "No",
      "isHostingProvider": "No",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-09 16:24:06",
  "createdOn": "2023-05-09 16:24:01"
}
```

---

