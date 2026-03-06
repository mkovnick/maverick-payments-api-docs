# CustomerVault

Customer Vault securely stores sensitive customer billing information, allowing subsequent transactions to be processed without the need for you to recollect the information or store it on your own system. This makes for a quick and simple billing process.

The Customer Vault API offers the following capabilities:

- Create and modify customer profiles.
- Securely store customer payment information, such as card numbers, in the Customer Cards, and link it to the customer profile.
- Store multiple payment cards for each customer.
- Use tokens to process transactions.

You can **create**, **update**, and **delete** customer information from the customer vault.

Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the customer | Integer | Yes | No | Yes |
| dba | DBA Object | Object | No | Yes | No |
| dba.id | ID | Integer | Yes | Yes | No |
| firstName | First name | String | Yes | No | No |
| lastName | Last name | String | Yes | No | No |
| company | Company | String | Yes | No | No |
| email | Email | String | Yes | Yes | No |
| website | Website | String | No | No | No |
| phone | Phone | String | Yes | Yes | No |
| altPhone | Alt phone | String | No | No | No |
| identificator | Internal customer ID on the merchants platform | String | Yes | Yes | No |
| description | Description | String | No | No | No |
| archived | Yes or No | ENUM | Yes | No | Yes |
| updatedOn | Datetime of last update | Datetime | Yes | No | Yes |
| createdOn | Datetime of creation | Datetime | Yes | No | Yes |

## Sandbox

**IMPORTANT** Please be aware the CustomerVault URL is different than what is referenced above in the merchant section of this documentation. Please ensure to use the correct URL endpoint for CustomerVault as shown below.

### GET Sandbox Dashboard

`GET https://sandbox-dashboard.maverickpayments.com/<path>`

For testing purposes, please use our sandbox endpoint.

---

## Hosted Card Form

With our Customer Vault embedded hosted form functionality, you can achieve quick, efficient, and secure customer card tokenization without the worry of PCI compliance.

The overall process to generate and prepare a hosted customer vault card form is as follows.

- Create a POST request with the required parameters for your needs
- We will return the code of the hosted form and the URL in the response
- You can embed this form to collect customer card data in your vault securely.

Hosted Form Object

| Fields | Description | Type | Required |
| --- | --- | --- | --- |
| dba | Dba Object | Object | Yes |
| dba.id | DBA ID | Integer | Yes |
| terminal | Terminal Object | Object | Yes |
| terminal.id | Terminal ID | Integer | Yes |
| customerVault | Customer Vault Object | Object | No |
| customerVault.id | The id of the Customer in the Customer Vault | Integer | No |
| returnUrl | The return URL after payment completion (i.e success/error page) | String | No |
| returnUrlNavigation | How to redirect the URL (Inside/Outside of frame) top or self | ENUM | No |
> 
**IMPORTANT** If you do not supply `customerVault.id` , the generated code that we supply will include two additional parameters `customerVaultId` and `customerVaultToken` which you will need to dynamically provide when you are embeding the code. This information is needed to identify the correct customer in your Customer Vault. 

In the return URL we will pass the Customer ID and Card ID as well as the status. The parameters that we have are: **Success** and **Cancelled**

### POST Generate

`POST https://dashboard.maverickpayments.com/api/customer-vault-card/form`

```json
{
  "dba": {
    "id": 3
  },
  "terminal": {
    "id": 2
  },
  "customerVault": {
    "id": 1
  },
  "returnUrl": "",
  "returnUrlNavigation": ""
}
```

**Response: Generate** (Status 200)

```json
{
  "code": "<div id=\"customer-vault-add-card\"></div><script>(function() {const options = {\"data\": \"eyJkYmFJZCI6MywidGVybWluYWxJZCI6MiwiY3VzdG9tZXJWYXVsdElkIjoxMywiY3VzdG9tZXJWYXVsdFRva2VuIjoiRkNyakY3QzJ1Rmw0eDMxTXBrWkhmbE02UVpoVWF5ODYiLCJyZXR1cm5VcmwiOm51bGwsInJldHVyblVybE5hdmlnYXRpb24iOm51bGwsImhhc2giOiIzYTQ1NzQwNmQ0NjhhMWFhOGFkZWNhMWE5YTk0MDlkNmE5MDU1MTg3MDA2MjdmYWIyNDMxNDg4ZGJlZTg1ZWI3In0=\"};const e = document.createElement('script');const l = function() {new CustomerVaultAddCard({target: 'customer-vault-add-card',url: e.src,options: options});};if(typeof window.CustomerVaultCard === 'function')return l();window.webroot = \"https://dashboard.maverickpayments.com\";e.async = true;e.src = window.webroot + \"/js/customerVault/addCard.js?v=\" + Date.now();document.getElementsByTagName('head')[0].appendChild(e);e.onload = e.onreadystatechange = function() {l();}}());</script>",
  "url": "https://dashboard.maverickpayments.com/customerVault/public/form?data=eyJkYmFJZCI6MywidGVybWluYWxJZCI6MiwiY3VzdG9tZXJWYXVsdElkIjoxMywiY3VzdG9tZXJWYXVsdFRva2VuIjoiRkNyakY3QzJ1Rmw0eDMxTXBrWkhmbE02UVpoVWF5ODYiLCJyZXR1cm5VcmwiOm51bGwsInJldHVyblVybE5hdmlnYXRpb24iOm51bGwsImhhc2giOiIzYTQ1NzQwNmQ0NjhhMWFhOGFkZWNhMWE5YTk0MDlkNmE5MDU1MTg3MDA2MjdmYWIyNDMxNDg4ZGJlZTg1ZWI3In0="
}
```

---

## Customers

Use this endpoint to manage all of your customers in the Customer Vault.

### GET List

`GET https://dashboard.maverickpayments.com/api/customer-vault`

List all of your customers

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": "1",
      "dba": {
        "id": "1"
      },
      "firstName": "John",
      "lastName": "Wick",
      "company": null,
      "email": "johnwick@email.com",
      "website": null,
      "phone": "+1 818-774-0010",
      "altPhone": null,
      "identificator": "34",
      "description": "Description to help me identify the customer",
      "archived": "No",
      "updatedOn": "2021-06-02 09:43:30",
      "createdOn": "2021-06-02 09:43:30",
      "_links": {
        "self": {
          "href": "https://dashboard.maverickpayments.com/api/customer-vault?id=4"
        }
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/customers-vault?page=1"
    }
  },
  "_meta": {
    "totalCount": 1,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerId>`

Use this endpoint to view information for a specific customer.

**Response: View** (Status 200)

```
{
    {
    "id": "1",
    "dba": {
        "id": "1"
    },
    "firstName": "John",
    "lastName": "Wick",
    "company": null,
    "email": "johnwick@email.com",
    "website": null,
    "phone": "+1 818-774-0010",
    "altPhone": null,
    "identificator": "34",
    "description": "Description to help me identify the customer",
    "token": "ZfAyLUOVlK8znmu9irIHPAXlPft3bhFK",
    "archived": "No",
    "updatedOn": "2021-06-02 09:43:30",
    "createdOn": "2021-06-02 09:43:30",
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/customer-vault?id=1"
        }
    }
}
```

---

### POST Create

`POST https://dashboard.maverickpayments.com/api/customer-vault`

Creating a Customer can be achieved using this endpoint

```json
{
  "dba": {
    "id": "1"
  },
  "firstName": "John",
  "lastName": "Wick",
  "email": "johnwick@email.com",
  "phone": "+18187740010",
  "description": "Description to help me identify the customer"
}
```

**Response: Create** (Status 200)

```json
{
  "id": 1,
  "dba": {
    "id": 1
  },
  "firstName": "John",
  "lastName": "Wick",
  "company": null,
  "email": "johnwick@email.com",
  "website": null,
  "phone": "+1 818-774-0010",
  "altPhone": null,
  "identificator": null,
  "description": "Description to help me identify the customer",
  "token": "ZfAyLUOVlK8znmu9irIHPAXlPft3bhFK",
  "archived": null,
  "updatedOn": null,
  "createdOn": null
}
```

---

### PUT Update

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerId>`

The update endpoint is used to modify the customer's information in the Customer Vault. You can modify personal details and company information of the customer in the vault.

```json
{
  "phone": "+18187267744"
}
```

**Response: Update** (Status 200)

```json
{
  "id": 1,
  "dba": {
    "id": 1
  },
  "firstName": "John",
  "lastName": "Wick",
  "company": null,
  "email": "johnwick@email.com",
  "website": null,
  "phone": "+1 818-726-7744",
  "altPhone": null,
  "identificator": null,
  "description": "Description to help me identify the customer",
  "token": "ZfAyLUOVlK8znmu9irIHPAXlPft3bhFK",
  "archived": "No",
  "updatedOn": "2021-06-02 09:58:46",
  "createdOn": "2021-06-02 09:43:30"
}
```

---

### DELETE Archive

`DELETE https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/archive`

When a specific customer in the vault has transactional history, that customer cannot be deleted. In this case, the customer needs to be archived.

> 
**NOTE** We allow a customer to be returned to active status from archived.



**Response: Archive** (Status 200)

```
{
    true
}
```

---

### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/customer-vault/<customerId>`

If a specific customer in the vault has no transactional history your can delete the customer using this endpoint.

> 
**IMPORTANT** You cannot restore a deleted customer. If you are unsure of future use we suggest archiving the customer.



**Response: Delete** (Status 200)

```
{
    true
}
```

---

## Cards

### GET List Cards

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/cards`

List all stored payment information for a customer. This will return an object of all the stored payment card records on file for a specific customer in the vault.

**Response: List Cards** (Status 200)

```json
{
  "items": [
    {
      "id": "2",
      "billing": {
        "id": "1"
      },
      "number": 4489,
      "bin": {
        "bin": 411111,
        "brand": "Visa",
        "organization": "Jpmorgan Chase Bank, N.a.",
        "type": "Credit",
        "category": null,
        "country": {
          "name": "United States",
          "code": "US"
        }
      },
      "exp": "2031-12-31",
      "token": "H3ViuS1XiX9w4489",
      "attempt": {
        "date": null,
        "retries": 0
      },
      "lastUsedOn": null,
      "order": 50,
      "status": "Active",
      "archived": "No",
      "note": null,
      "createdOn": "2021-06-02 13:47:30",
      "_links": {
        "index": {
          "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/cards"
        },
        "self": {
          "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/card/2"
        }
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/cards?%2Fapi%2Fcustomer-vault%2F1%2Fcards=&page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/cards?%2Fapi%2Fcustomer-vault%2F1%2Fcards=&page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/41cards?%2Fapi%2Fcustomer-vault%2F1%2Fcards=&page=1"
    }
  },
  "_meta": {
    "totalCount": 1,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<id>`

To view a single card record for a specific customer use the following:

**Response: View a specific payment card record** (Status 200)

```json
{
  "id": "2",
  "billing": {
    "id": "1"
  },
  "number": 4489,
  "bin": {
    "bin": 411111,
    "brand": "Visa",
    "organization": "Jpmorgan Chase Bank, N.a.",
    "type": "Credit",
    "category": null,
    "country": {
      "name": "United States",
      "code": "US"
    }
  },
  "exp": "2031-12-31",
  "token": "H3ViuS1XiX9w4489",
  "attempt": {
    "date": null,
    "retries": 0
  },
  "lastUsedOn": null,
  "order": 50,
  "status": "Active",
  "archived": "No",
  "note": null,
  "createdOn": "2021-06-02 13:47:30",
  "_links": {
    "index": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/cards"
    },
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/card/2"
    }
  }
}
```

---

### POST Add Card

`POST https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card`

```json
{
  "billing": {
    "id": 34
  },
  "terminal": {
    "id": 1593
  },
  "cvv": "996",
  "exp": "12/31",
  "holderName": "John Wick",
  "number": "6011421812165456"
}
```

**Response: Add Card** (Status 200)

```json
{
  "id": 1,
  "number": 5456,
  "bin": {
    "bin": 411111,
    "brand": "Visa",
    "organization": "Jpmorgan Chase Bank, N.a.",
    "type": "Credit",
    "category": null,
    "country": {
      "name": "United States",
      "code": "US"
    }
  },
  "exp": "2031-12-31",
  "token": "sThSWfACWMSp5456",
  "order": 50,
  "attempt": {
    "date": null,
    "retries": 0
  },
  "lastUsedOn": null,
  "status": "Active",
  "note": null,
  "createdOn": "2021-06-03 08:26:26"
}
```

---

### PUT Update Exp Date

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<cardId>/change-exp-date`

You can utilize this endpoint to update/change the expiration date of a stored and tokenized card in the Customer vault

> 
**IMPORTANT** Exp.Date Format [MM/YY]. 12/30

```json
{
  "exp": "12/30"
}
```

**Response: Update Exp Date** (Status 200)

```
{
    true
}
```

---

### PUT Update Status

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<cardId>/change-status`

By utilizing this endpoint Card Status can be changed to `Active` or `Inactive`.

> 
You cannot change status of an expired card.

```json
{
  "status": "Active"
}
```

**Response: Update Status** (Status 200)

```
{
    true
}
```

---

### DELETE Archive

`DELETE https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<id>/archive`

If a specific payment card record is present in the transactional history of a customer we do not allow for it to be deleted. In this case, you can archive the payment card information record.

> 
**NOTE** We allow a customer's payment card record to be returned to active status from archived - use our **Unarchive** endpoint.



**Response: Archive a payment card** (Status 200)

```
{
    true
}
```

---

### PUT Unarchive

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<id>/unarchive`

If you want to return an archived card to an active status use the following:



**Response: Unarchive a payment card** (Status 200)

```
{
    true
}
```

---

### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/card/<id>`

If a specific payment card is not present in the transactional history of a customer you can delete it.

> 
**IMPORTANT** You cannot restore a deleted payment card record.



**Response: Unarchive a payment card** (Status 200)

```
{
    true
}
```

---

## Billing Information

You can use this endpoint for customer billing-related operations in the customer vault. You can create, update, delete, or archive customer billing information.

Billing Information Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID | Integer | Yes | No | Yes |
| firstName | First name | String | Yes | Yes | No |
| lastName | Last name | String | Yes | Yes | No |
| address | Address | String | Yes | Yes | No |
| state | State Example: CA, NY, etc... | String | Yes | No | No |
| country | Country Example: US, UK, etc... | String | Yes | Yes | No |
| city | City | String | Yes | Yes | No |
| zip | ZIP code | String | Yes | Yes | No |
| archived | Yes or No | ENUM | Yes | No | Yes |
| createdOn | Datetime of creation | Datetime | Yes | No | Yes |

### GET List

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/billing-information`

This will return an object of all the billing information records on file for a specific customer in the vault.

**Response: List** (Status N/A)

```json
{
  "items": [
    {
      "id": "2",
      "firstName": "John",
      "lastName": "Wick",
      "address": "123 Street Name",
      "state": "California",
      "city": "Los Angeles",
      "zip": "91206",
      "country": "United States",
      "createdOn": "2021-06-02 12:37:12",
      "_links": {
        "index": {
          "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/billing-information"
        },
        "self": {
          "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/billing-information/2"
        }
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/billing-information?%2Fapi%2Fcustomer-vault%2F1%2Fbilling-information=&page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/billing-information?%2Fapi%2Fcustomer-vault%2F1%2Fbilling-information=&page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/customer-vault/1/billing-information?%2Fapi%2Fcustomer-vault%2F1%2Fbilling-information=&page=1"
    }
  },
  "_meta": {
    "totalCount": 1,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/billing-information/<id>`

Use this endpoint to view a single billing record for a specific customer

**Response: View** (Status N/A)

```json
{
  "id": 136,
  "firstName": "Marty",
  "lastName": "McFly",
  "address": "9303 Lyon Drive",
  "state": "California",
  "city": "Hill Valley",
  "zip": "95420",
  "country": "United States",
  "archived": "No",
  "createdOn": "2022-09-08 21:19:27"
}
```

---

### PUT Update

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/billing-information/<id>`

```json
{
  "firstName": "Emmett",
  "lastName": "Brown",
  "state": "CA"
}
```

**Response: Update** (Status N/A)

```json
{
  "id": 136,
  "firstName": "Emmett",
  "lastName": "Brown",
  "address": "9303 Lyon Drive",
  "state": "California",
  "city": "Hill Valley",
  "zip": "95420",
  "country": "United States",
  "archived": "No",
  "createdOn": "2022-09-08 21:19:27"
}
```

---

### POST Create

`POST https://dashboard.maverickpayments.com/api/customer-vault/<customerId>/billing-information`

```json
{
  "firstName": "John",
  "lastName": "Wick",
  "address": "123 Street Name",
  "city": "Los Angeles",
  "zip": "91206",
  "state": "CA",
  "country": "US"
}
```

**Response: Create** (Status N/A)

```json
{
  "id": "365",
  "firstName": "Marty",
  "lastName": "McFly",
  "address": "123 Street Name",
  "state": "California",
  "city": "Los Angeles",
  "zip": "91206",
  "country": "United States",
  "archived": null,
  "createdOn": null
}
```

---

## Shipping Information

### GET List

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerID> /shipping-information`

**Response: List** (Status N/A)

```
{
    "items": [
        {
            "id": 28,
            "firstName": "John",
            "lastName": "Wick",
            "address": "123 Sesame St",
            "state": "California",
            "city": "Los Angeles",
            "zip": "91206",
            "country": "United States",
            "note": "Example Note",
            "archived": "No",
            "createdOn": "2023-08-07 18:42:36"
        }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/customer-vault/<customerID>/shipping-information/<id>`

**Response: View** (Status N/A)

```json
{
  "id": 28,
  "firstName": "John",
  "lastName": "Wick",
  "address": "123 Sesame St",
  "state": "California",
  "city": "Los Angeles",
  "zip": "91206",
  "country": "United States",
  "note": "Example Note",
  "archived": "No",
  "createdOn": "2023-08-07 18:42:36"
}
```

---

### PUT Update

`PUT https://dashboard.maverickpayments.com/api/customer-vault/<customerID>/shipping-information/<id>`

```json
{
  "firstName": "John",
  "lastName": "Wick",
  "state": "CA"
}
```

**Response: Update** (Status N/A)

```json
{
  "id": 28,
  "firstName": "John",
  "lastName": "Wick",
  "address": "111 New Street Name",
  "state": "California",
  "city": "San Diego",
  "zip": "91206",
  "country": "United States",
  "note": "Example Note",
  "archived": "No",
  "createdOn": "2023-08-07 18:42:36"
}
```

---

### POST Create

`POST https://dashboard.maverickpayments.com/api/customer-vault/<customerID>/shipping-information`

```json
{
  "firstName": "John",
  "lastName": "Wick",
  "address": "123 Street Name",
  "city": "Los Angeles",
  "zip": "91206",
  "state": "CA",
  "country": "US"
}
```

**Response: Create** (Status N/A)

```json
{
  "id": "30",
  "firstName": "John",
  "lastName": "Wick",
  "address": "1234 Street Name",
  "state": "California",
  "city": "Paris",
  "zip": "91206",
  "country": "United States",
  "note": null,
  "archived": null,
  "createdOn": null
}
```

---

## Recurring Payment

#### Recurring Payments
Easily and securely set up billing that occurs at specific intervals. If you have a customer that decides to opt for recurring billing, the system can set up an order that recurs at the decided period and automatically uses the customer's payment details to process subsequent payments.

The recurring transaction can be set with its own start and end date and time, billing frequency (complete freedom with cron expressions) and total number of payments. When recurring is configured for a customer in the system, a new transaction is sent on the set date for every billing cycle for the requested duration, without any customer or merchant intervention.

### GET List

`GET https://dashboard.maverickpayments.com/api/customer-vault/38/recurring-payments`

**Response: List** (Status N/A)

```json
{
  "items": [
    {
      "id": 1,
      "name": "Monthly subscription",
      "description": "Cinema Membership",
      "amount": "3.11",
      "execute": {
        "frequency": 1,
        "period": "month"
      },
      "valid": {
        "from": "2020-01-01",
        "to": "2020-12-31"
      },
      "payment": {
        "next": "2020-02-01",
        "last": null,
        "max": 12,
        "attempt": {
          "date": null,
          "retries": 0
        }
      },
      "terminal": {
        "id": 1
      },
      "customer": {
        "id": 38,
        "card": {
          "id": 1,
          "number": 4489,
          "token": "H3ViuS1XiX9w4489",
          "exp": "2020-12-31",
          "order": 50,
          "status": "Expired"
        }
      },
      "status": "Active",
      "archived": "No"
    }
  ]
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/customer-vault/38/recurring-payment/1`

**Response: View** (Status N/A)

```json
{
  "id": 1,
  "name": "Monthly subscription",
  "description": "Cinema Membership",
  "amount": "3.11",
  "execute": {
    "frequency": 1,
    "period": "month"
  },
  "valid": {
    "from": "2020-01-01",
    "to": "2020-12-31"
  },
  "payment": {
    "next": "2020-02-01",
    "last": null,
    "max": 12,
    "attempt": {
      "date": null,
      "retries": 0
    }
  },
  "terminal": {
    "id": 1
  },
  "customer": {
    "id": 38,
    "card": {
      "id": 1,
      "number": 4489,
      "token": "H3ViuS1XiX9w4489",
      "exp": "2020-12-31",
      "order": 50,
      "status": "Expired"
    }
  },
  "status": "Active",
  "archived": "No"
}
```

---

### PUT Update

`PUT https://dashboard.maverickpayments.com/api/customer-vault/38/recurring-payment/1`

```json
{
  "name": "Monthly subscription",
  "description": "Cinema Membership",
  "amount": "3.11"
}
```

**Response: Update** (Status N/A)

```json
{
  "id": 1,
  "name": "Monthly subscription",
  "description": "Cinema Membership",
  "amount": "3.11",
  "execute": {
    "frequency": 1,
    "period": "month"
  },
  "valid": {
    "from": "2020-01-01",
    "to": "2020-12-31"
  },
  "payment": {
    "next": "2020-02-01 00:00:00",
    "last": null,
    "max": 12,
    "attempt": {
      "date": null,
      "retries": 0
    }
  },
  "terminal": {
    "id": 1
  },
  "customer": {
    "id": 38,
    "card": {
      "id": 1,
      "number": 4489,
      "token": "H3ViuS1XiX9w4489",
      "exp": "2020-12-31",
      "order": 50,
      "status": "Expired"
    }
  },
  "status": "Active",
  "archived": "No"
}
```

---

### POST Create

`POST https://dashboard.maverickpayments.com/api/customer-vault/38/recurring-payment`

```json
{
  "name": "Monthly subscription",
  "description": "Cinema Membership",
  "amount": 3,
  "execute": {
    "frequency": 1,
    "period": "month"
  },
  "valid": {
    "from": "2020-01-01",
    "to": "2020-12-31"
  },
  "payment": {
    "max": 12
  },
  "terminal": {
    "id": 1
  },
  "customer": {
    "id": 38,
    "card": {
      "id": 1
    }
  },
  "dba": {
    "id": 72
  }
}
```

**Response: Create** (Status N/A)

```json
{
  "id": "1",
  "name": "Monthly subscription",
  "description": "Cinema Membership",
  "amount": "3.00",
  "execute": {
    "frequency": 1,
    "period": "month"
  },
  "valid": {
    "from": "2020-01-01",
    "to": "2020-12-31"
  },
  "payment": {
    "next": "2020-02-01 00:00:00",
    "last": null,
    "max": 12,
    "attempt": {
      "date": null,
      "retries": null
    }
  },
  "terminal": {
    "id": 1
  },
  "customer": {
    "id": 38,
    "card": {
      "id": 1,
      "number": 4489,
      "token": "H3ViuS1XiX9w4489",
      "exp": "2020-12-31",
      "order": 50,
      "status": "Expired"
    }
  },
  "status": null,
  "archived": null
}
```

---

