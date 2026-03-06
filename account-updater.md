# Account Updater

Account Updater is a feature that automatically requests updates for tokenized cards on file in the event that a customer's card expires or is replaced. This will help you avoid or reduce billing issues.

> 
Account updater is not enabled on your account by default. Contact us so that we can set it up and ensure that this feature is configured in a way that best suits your business.

## Card Compatibility

Whether a card can be updated using Account Updater is solely dependent on the customer's issuing bank and that bank's participation in this service. Sometimes even if the customer's card is compatible, it might not be eligible for automatic updates if the issuing bank does not participate.

> 
Prepaid, gift cards and cards processed with ApplePay or GooglePay are not supported.

## How It Works

Account Updater works on a transaction level whether you initiate a **Sale**, **Auth**, or **Return**. The card needs to be tokenized, the `card.save` need to be `Yes` first, and then all future transactions are going to be checked for card updates, if any. In the event that the card has been updated, we will automatically charge the new card and will return the new details in the `card` object along with some additional status details.

### POST Sale with Account Updater

`POST https://gateway.maverickpayments.com/payment/sale`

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
    "number": 4000000000000051,
    "exp": "05/30",
    "cvv": "999",
    "save": "Yes",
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

**Response: Sale with Account Updater** (Status N/A)

```json
{
  "id": 894,
  "amount": "1.10",
  "origin": null,
  "type": "Auth",
  "level": 1,
  "authCode": "TAS183",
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
    "bin": 400000,
    "name": "John Wick",
    "number": 51,
    "exp": "2030-05-31",
    "verification": {
      "cvv": "M",
      "address": "Y"
    },
    "networkTransactionId": "000000000014910",
    "token": "IidC1AkxAyyz0051"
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
      "id": 895,
      "type": "Capture",
      "amount": "1.10",
      "createdOn": "2023-05-10 09:27:06"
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
    "address": "104.234.53.183",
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
      "isAnonymousVpn": "Yes",
      "isPublicProxy": "No",
      "isHostingProvider": "Yes",
      "isTorExitNode": "No"
    }
  },
  "status": {
    "status": "Approved",
    "reason": null
  },
  "updatedOn": "2023-05-10 09:27:07",
  "createdOn": "2023-05-10 09:27:04"
}
```

---

