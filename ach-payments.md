# ACH Payments

The Automated Clearing House (**ACH**) is an electronic funds-transfer system that facilitates payments in the U.S. The ACH is run by the National Automated Clearing House Association (**NACHA**).

- **Debit:** Removes funds from the customer account and funds to the business account.

- **Credit:** Removes funds from the business account to fund credit to the customer.

## General Information

We offer a secure, streamlined ACH payment processing system. This endpoint enables you to make secure bank-to-bank transfers. We offer one-time and recurring ACH payments for various payment scenarios including corporate, consumer, telephone, and web payments.

ACH Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the ACH record | Integer | Yes | No | Yes |
| amount | Amount of the transaction including tax | Number | Yes | Yes | No |
| tax | The tax included in the amount in absolute value | Number | No | No | No |
| checkNumber | Check Number | String | Yes | No | No |
| traceNumber | Trace Number | String | Yes | No | Yes |
| transactionID | Transaction ID | Integer | Yes | No | Yes |
| SECCode | PPD, CCD, WEB or TEL | ENUM | No | Yes | No |
| transactionType | Debit or Credit | ENUM | Yes | Yes | No |
| transactionDate | The desired date to submit the transaction. If itâ€™s empty, it takes the current date but never before. | Date | No | No | No |
| transactionStatus | Status of the transaction | ENUM | Yes | No | Yes |
| memo | Short note on your check | String | No | No | No |
| addendaText | Additional information for the transaction, to appear on the statement based on the banking institution. | String | No | No | No |
| file | File | Object | No | No | Yes |
| file.id | Origination File ID | Integer | Yes | No | Yes |
| file.date | Origination File Date | Datetime | Yes | No | Yes |
| dba | Doing Business As | Object | No | Yes | No |
| dba.id | ID of your DBA | Integer | Yes | Yes | No |
| dba.name | Name of the DBA | String | No | No | Yes |
| customer | Customer Details | Object | Yes | Yes | No |
| customer.id | Unique ID of the customer | String | Yes | No | No |
| customer.firstName | First name of the customer | String | No | No | No |
| customer.lastName | Last name of the customer | String | No | No | No |
| customer.phone | Phone number of the customer | String | No | No | No |
| customer.email | Email address of the customer | String | No | No | No |
| customer.address1 | Address of the customer line 1 | String | No | No | No |
| customer.address2 | Address of the customer line 2 | String | No | No | No |
| customer.city | City of the customer | String | No | No | No |
| customer.state | State of the customer. Example: NY, CA, etc... | String | No | No | No |
| customer.zipCode | Zip Code of the customer | String | No | No | No |
| customer.identifier | External Unique ID on a merchants platform | String | No | No | No |
| customer.sendReceipt | Send receipt to the customer. Yes or No default No | String | No | No | No |
| customer.save | Save customer info for further use. Yes or No | String | No | No | No |
| account | Customer Account Details | Object | No | No | No |
| account.id | Unique ID of the Customer Account | String | Yes | No | No |
| account.name | Name of the Account | String | Yes | Yes | No |
| account.type | Checking or Savings | ENUM | Yes | Yes | No |
| account.routingNumber | Bank Routing Number | String | Yes | Yes | No |
| account.accountNumber | Checking Account Number | String | Yes | Yes | No |
| account.save | Save customer account info for further use. Yes or No | String | No | No | No |
| recurring | Recurring Payment object concerned only for recurring.id. Everything else recurring.\\\\* is with the initializing transaction. | Object | No | No | No |
| recurring.id | The ID of the parent recurring transaction | Integer | Yes | No | No |
| recurring.init | Determine if this is a recurring transaction - Yes or No | String | Yes | No | No |
| recurring.every | Billing Every | Integer | No | No | No |
| recurring.frequency | Billing Frequency | ENUM | No | No | No |
| recurring.beginDate | Begin Date | Date | No | No | No |
| recurring.endAfter | Define the number of transactions after which recurring needs to end. If 0 will be unlimited. | Integer | No | No | No |
| recurring.status | The recurring transaction status: Active, Cancelled or Completed | String | Yes | No | Yes |
| verification | Verification Data | Object | No | No | Yes |
| verification.status | Verification Status | ENUM | Yes | No | Yes |
| verification.date | Datetime of last update | Datetime | No | No | Yes |
| source | Source | ENUM | No | No | Yes |
| return | Return Data | Object | No | No | Yes |
| return.code | Return Code | String | No | No | Yes |
| return.date | Return Date | Date | No | No | Yes |
| createdOn | Datetime of creation | Datetime | Yes | No | Yes |
| updatedOn | Datetime of last update | Datetime | Yes | No | Yes |

## Transactions

### SEC Codes

Standard Entry Class (SEC) code is a three letter code that describes how a customer or business authorized an ACH transaction.

You will need to provide the SEC Code when creating an ACH transaction.

Here is a list of SEC codes we support.

> 
**IMPORTANT** Note that some SEC codes do not allow addendaText 

| Code | Debit | Credit | Addenda Text |
| --- | --- | --- | --- |
| PPD | Yes | Yes | Allowed |
| CCD | Yes | Yes | Allowed |
| WEB | Yes | No | Not Allowed |
| TEL | Yes | No | Not Allowed |
*Please note: The SEC codes that a merchant is able to process with is determined in underwriting of a merchant. If a SEC code is utilized that has not been approved for the merchant, then the transaction will be rejected. If additional SEC codes are needed, then a ticket may be opened in the dashboard to request the additional option from our underwriting team.*

### Statuses

When you have successfully created an ACH Transaction, it will be given one of the following statuses, depending on the case.

| Status | Description |
| --- | --- |
| Voided | The item was voided upon entry for various administrative purposes. This is very rare, and typically warrants an interactive login or call to support |
| Hold | The item was accepted but placed on hold. This can be common and typically occurs if your daily processing limits have been exceeded. A held item is typically held for a reason and can only be released by us. |
| Pending | This is the "so far so good" status which means your item will be processed soon. |
| Submitted | A variant of Pending, consider Pending and Submitted to be identical. This is the most common status you will see. |
Once your item has been accepted (status = **Pending** or **Submitted**) there are a few more statuses that get applied to it:

| Status | Description |
| --- | --- |
| Transmitted | This occurs when the item has been sent out to the ACH network. The most significant thing to know about this status is that your item can no longer be edited or VOIDED. |
| Settled | For DEBIT items, this means that the debited funds have been successfully settled in your account. For CREDIT items, this means that the pre-funding requirements for your credit have been met and the credit is "all good." |
| Returned | This status occurs when an item has been returned for one of many different reasons. |
> 
**Returned** is considered a "rested" status. Once a transaction has this status, it **never leaves it.** 

### Verification Statuses
We have internal advanced prescreen ACH payment tools and based on your account settings some transaction types will require verification. We use these to reduce the risk of fraud and returns. This service will process a submitted Routing and Account Number against our database containing positive and negative ACH/check writing history. It will validate the account is open and in good standing while also returning information about critical accounts and transactions.

In most cases, you will see your `verification.status` in **Pending**, meaning no additional verification was required, and if needed we can perform a manual check for a specific ACH transaction record.

> 
**IMPORTANT** If your account is setup with mandatory validation and your ACH transactions do not pass our validation tool we will not process them. 

| Status | Description |
| --- | --- |
| Pending | The transaction awaits verification. |
| APIError | There has been a problem with the verification API. If this occurs please contact us to investigate the problem. |
| Fail | The transaction has failed our verification processes. |
| Pass | The transaction has passed our verification processes. |
#### Sources
Every ACH transaction record in our dashboard has a source. These are the current sources:

| Source | Description |
| --- | --- |
| Dashboard | The transaction is initialized by the dashboard interface. |
| Imported | The transaction is initialized by the import CSV file. |
| Hosted | The transaction is initialized by the hosted form. |
| API | The transaction is initialized by the current ACH API. |

### Actions

Actions give you the possibility to update your ACH records in specific statuses.

The available actions are as follows

| Action | Description |
| --- | --- |
| void | This is used to void a transaction. This action will change the status of a transaction to voided. Keep in mind that void can't be used before a transaction is submitted for processing. |
| cancel | This is used to change a recurring transaction record to a "canceled" status. |
| verify | This is used to pre-verify a transaction before you submit it. We use several different algorithms for this verification process. |
> 
**IMPORTANT** You can void a transaction only in these statuses: 

- Held
- Pending
- Submitted

#### POST Action

`POST https://dashboard.maverickpayments.com/api/ach/<id>/<action>`

**Response: Void** (Status 200)

```json
[
  true
]
```

---

### History Log

Utilizing this endpoint you can see the full history log of an ACH transaction record.

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| date | Date and time of the log | Datetime | Yes | No | Yes |
| description | Description of the log | String | No | No | Yes |

#### GET Log

`GET https://dashboard.maverickpayments.com/api/ach/<id>/log`

**Response: Log** (Status 200)

```
{
    "items": [
        {
            "date": "2023-04-13 08:48:24",
            "description": "Transaction Settled"
        },
        {
            "date": "2023-04-12 21:07:35",
            "description": "Transaction sent to origination File ID: 22287"
        },
        {
            "date": "2023-04-12 21:05:53",
            "description": "Transaction released from submitted"
        },
        {
            "date": "2023-04-12 21:04:11",
            "description": "Transaction released to PENDING from SUBMITTED"
        },
        {
            "date": "2023-04-12 21:04:07",
            "description": "Transaction Created via Requester Service, SUBMITTED"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/ach/3669937/log?page=1"
        },
        "first": {
            "href": ""https://dashboard.maverickpayments.com/api/ach/3669937/log?page=1"
        },
        "last": {
            "href": "https://dashboard.maverickpayments.com/api/ach/3669937/log?page=1"
        }
    },
    "_meta": {
        "totalCount": 15,
        "pageCount": 1,
        "currentPage": 1,
        "perPage": 30
    }
}
```

---

### GET List

`GET https://dashboard.maverickpayments.com/api/ach`

Use this endpoint to list all ACH transactions in your dashboard.

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 326,
      "amount": "9.99",
      "tax": "1.99",
      "SECCode": "PPD",
      "accountName": "Test Wick",
      "accountNumber": "XXXXX7890",
      "accountType": "Checking",
      "routingNumber": "123456789",
      "checkNumber": null,
      "traceNumber": null,
      "transactionID": null,
      "transactionType": "Debit",
      "transactionDate": "2023-04-29 16:57:36",
      "transactionStatus": null,
      "addendaText": null,
      "memo": null,
      "file": {
        "id": null,
        "date": null
      },
      "dba": {
        "id": 9,
        "name": "Demo DBA"
      },
      "customer": {
        "id": null,
        "firstName": null,
        "lastName": null,
        "phone": null,
        "email": "test@wick.com",
        "address1": null,
        "address2": null,
        "city": null,
        "state": null,
        "zipCode": null,
        "identifier": null,
        "sendReceipt": "No"
      },
      "recurring": {
        "id": null,
        "init": "No",
        "every": null,
        "frequency": null,
        "beginDate": null,
        "endAfter": null,
        "status": null
      },
      "verification": {
        "status": "Pending",
        "date": "2023-05-12 10:36:01"
      },
      "source": "API",
      "return": {
        "code": null,
        "date": null
      },
      "note": null,
      "updatedOn": "2023-05-12 10:36:01",
      "createdOn": "2023-04-29 16:57:36"
    },
    {
      "id": 325,
      "amount": "10.00",
      "tax": "1.99",
      "SECCode": "PPD",
      "accountName": "John Wick",
      "accountNumber": "XXXXX7890",
      "accountType": "Checking",
      "routingNumber": "123456789",
      "checkNumber": null,
      "traceNumber": null,
      "transactionID": null,
      "transactionType": "Debit",
      "transactionDate": "2023-04-29 16:43:37",
      "transactionStatus": null,
      "addendaText": null,
      "memo": null,
      "file": {
        "id": null,
        "date": null
      },
      "dba": {
        "id": 9,
        "name": "Demo DBA"
      },
      "customer": {
        "id": null,
        "firstName": null,
        "lastName": null,
        "phone": null,
        "email": "my@test.com",
        "address1": null,
        "address2": null,
        "city": null,
        "state": null,
        "zipCode": null,
        "identifier": null,
        "sendReceipt": "No"
      },
      "recurring": {
        "id": null,
        "init": "No",
        "every": null,
        "frequency": null,
        "beginDate": null,
        "endAfter": null,
        "status": null
      },
      "verification": {
        "status": "Pending",
        "date": null
      },
      "source": "API",
      "return": {
        "code": null,
        "date": null
      },
      "note": null,
      "updatedOn": "2023-04-29 16:43:37",
      "createdOn": "2023-04-29 16:43:37"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/ach?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/ach?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/ach?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/ach?page=1"
    }
  },
  "_meta": {
    "totalCount": 2,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/ach/325`

View specific ACH transaction records.

In the example we are viewing transaction with `id` 325

**Response: View** (Status 200)

```json
{
  "id": 325,
  "amount": "10.00",
  "tax": "1.99",
  "SECCode": "PPD",
  "accountName": "John Wick",
  "accountNumber": "XXXXX7890",
  "accountType": "Checking",
  "routingNumber": "123456789",
  "checkNumber": null,
  "traceNumber": null,
  "transactionID": null,
  "transactionType": "Debit",
  "transactionDate": "2023-04-29 16:43:37",
  "transactionStatus": null,
  "addendaText": null,
  "memo": null,
  "file": {
    "id": null,
    "date": null
  },
  "dba": {
    "id": 9,
    "name": "Demo DBA"
  },
  "customer": {
    "id": null,
    "firstName": null,
    "lastName": null,
    "phone": null,
    "email": "my@test.com",
    "address1": null,
    "address2": null,
    "city": null,
    "state": null,
    "zipCode": null,
    "identifier": null,
    "sendReceipt": "No"
  },
  "recurring": {
    "id": null,
    "init": "No",
    "every": null,
    "frequency": null,
    "beginDate": null,
    "endAfter": null,
    "status": null
  },
  "verification": {
    "status": "Pending",
    "date": null
  },
  "source": "API",
  "return": {
    "code": null,
    "date": null
  },
  "note": null,
  "updatedOn": "2023-04-29 16:43:37",
  "createdOn": "2023-04-29 16:43:37"
}
```

---

### POST Create ACH

`POST https://dashboard.maverickpayments.com/api/ach`

Use this endpoint to create ACH Transactions.

ACH Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the ACH record | Integer | Yes | No | Yes |
| amount | Amount of the transaction including tax | Number | No | Yes | No |
| tax | The tax included in the amount in absolute value | Number | No | No | No |
| checkNumber | Check Number | String | Yes | No | No |
| routingNumber | Routing Number | String | Yes | Yes | No |
| accountName | Name of the account | String | No | Yes | No |
| accountNumber | Access Number | String | Yes | Yes | No |
| accountType | Checking or Savings | ENUM | No | Yes | No |
| traceNumber | Trace Number | String | Yes | No | Yes |
| transactionID | Transaction ID | Integer | Yes | No | Yes |
| SECCode | PPD, CCD, WEB or TEL | ENUM | No | Yes | No |
| transactionType | Debit or Credit | ENUM | Yes | Yes | No |
| transactionDate | The desired date to submit the transaction. If itâ€™s empty, it takes the current date but never before. | Date | No | No | No |
| transactionStatus | Status of the transaction | ENUM | Yes | No | Yes |
| memo | Short note on your check | String | No | No | No |
| addendaText | Additional information for the transaction, to appear on the statement based on the banking institution. | String | No | No | No |
| file | File | Object | No | No | Yes |
| file.id | Origination File ID | Integer | Yes | No | Yes |
| file.date | Origination File Date | Datetime | Yes | No | Yes |
| dba | Doing Business As | Object | No | Yes | No |
| dba.id | ID of your DBA | Integer | Yes | Yes | No |
| dba.name | Name of the DBA | String | No | No | Yes |
| customer | Customer Details | Object | Yes | Yes | No |
| customer.id | Unique ID of the customer | String | Yes | No | No |
| customer.firstName | First name of the customer (32-character limit) | String | No | No | No |
| customer.lastName | Last name of the customer (32-character limit) | String | No | No | No |
| customer.phone | Phone number of the customer | String | No | No | No |
| customer.email | Email address of the customer | String | No | Yes | No |
| customer.address1 | Address of the customer line 1 | String | No | No | No |
| customer.address2 | Address of the customer line 2 | String | No | No | No |
| customer.city | City of the customer | String | No | No | No |
| customer.state | State of the customer. Example: NY, CA, etc... | String | No | No | No |
| customer.zipCode | Zip Code of the customer | String | No | No | No |
| customer.identifier | External Unique ID on a merchants platform | String | No | No | No |
| customer.sendReceipt | Send receipt to the customer. Yes or No default No | String | No | No | No |
| customer.save | Save customer info for further use. Yes or No | String | No | No | No |
| recurring | Recurring Payment object concerned only for recurring.id. Everything else recurring.\\\* is with the initializing transaction. | Object | No | No | No |
| recurring.id | The ID of the parent recurring transaction | Integer | Yes | No | No |
| recurring.init | Determine if this is a recurring transaction - Yes or No | String | Yes | No | No |
| recurring.every | Billing Every | Integer | No | No | No |
| recurring.frequency | Billing Frequency | ENUM | No | No | No |
| recurring.beginDate | Begin Date | Date | No | No | No |
| recurring.endAfter | Define the number of transactions after which recurring needs to end. If 0 will be unlimited. | Integer | No | No | No |
| recurring.status | The recurring transaction status: Active, Cancelled or Completed | String | Yes | No | Yes |
| verification | Verification Data | Object | No | No | Yes |
| verification.status | Verification Status | ENUM | Yes | No | Yes |
| verification.date | Datetime of last update | Datetime | No | No | Yes |
| source | Source | ENUM | No | No | Yes |
| return | Return Data | Object | No | No | Yes |
| return.code | Return Code | String | No | No | Yes |
| return.date | Return Date | Date | No | No | Yes |
| createdOn | Datetime of creation | Datetime | Yes | No | Yes |
| updatedOn | Datetime of last update | Datetime | Yes | No | Yes |

```json
{
  "amount": 55.95,
  "tax": 5.95,
  "routingNumber": "123123123",
  "accountName": "John Wick",
  "accountNumber": "1122334455",
  "accountType": "Checking",
  "transactionType": "Debit",
  "customer": {
    "email": "test@test.com"
  },
  "dba": {
    "id": "9"
  }
}
```

**Response: Create ACH** (Status 200)

```json
{
  "id": "327"
}
```

---

### POST Create ACH & Save Customer

`POST https://dashboard.maverickpayments.com/api/ach`

When creating a new ACH transaction record you have the ability to save the customer and payment information to your [ACH Customers](#15fc62a7-afdb-43bf-a8c1-ed7fddc475ff) for future payments. In order to do this you need to pass the `customer.save` as `Yes`.

> 
**IMPORTANT** When you want to save a customer from an initial transaction the `customer` object fields become required.

```json
{
  "amount": 9.99,
  "tax": 1.99,
  "SECCode": "PPD",
  "routingNumber": "123456789",
  "accountName": "Jack Wick's Account",
  "accountNumber": "1234567890",
  "accountType": "Checking",
  "transactionType": "Debit",
  "customer": {
    "save": "Yes",
    "firstName": "Jack",
    "lastName": "Wick",
    "phone": "818-727-1234",
    "address1": "9024 Some Ave",
    "address2": "",
    "city": "LA",
    "state": "CA",
    "zipCode": "90069",
    "email": "john.wick@example.com"
  },
  "dba": {
    "id": "9"
  }
}
```

**Response: Create ACH & Save Customer** (Status 200)

```json
{
  "id": 3642099,
  "amount": "9.99",
  "tax": "1.99",
  "SECCode": "PPD",
  "accountName": "John Wick's Account",
  "accountNumber": "XXXXX7890",
  "accountType": "Checking",
  "routingNumber": "123456789",
  "checkNumber": null,
  "traceNumber": null,
  "transactionID": null,
  "transactionType": "Debit",
  "transactionDate": "2023-05-15 11:36:14",
  "transactionStatus": null,
  "addendaText": null,
  "memo": null,
  "file": {
    "id": null,
    "date": null
  },
  "dba": {
    "id": 9,
    "name": "Demo DBA"
  },
  "customer": {
    "id": 145571,
    "firstName": "Jack",
    "lastName": "Wick",
    "phone": "+1 818-727-1234",
    "email": "john.wick@example.com",
    "address1": "9024 Some Ave",
    "address2": null,
    "city": "LA",
    "state": "CA",
    "zipCode": "90069",
    "identifier": null,
    "sendReceipt": "No"
  },
  "recurring": {
    "id": null,
    "init": "No",
    "every": null,
    "frequency": null,
    "beginDate": null,
    "endAfter": null,
    "status": null
  },
  "verification": {
    "status": "Pending",
    "date": null
  },
  "source": "API",
  "return": {
    "code": null,
    "date": null
  },
  "note": null,
  "updatedOn": "2023-05-15 11:36:14",
  "createdOn": "2023-05-15 11:36:14"
}
```

---

### POST Create ACH for an existing Customer

`POST https://dashboard.maverickpayments.com/api/ach`

An example request with an existing customer in the Customer Vault. Keep in mind that these are the minimum required parameters. Feel free to add any additional parameters as needed.

The Customer may has multiple accounts, when `account.id` is not passed, the system will get first available.

```json
{
  "amount": 9.95,
  "transactionType": "Debit",
  "dba": {
    "id": "9"
  },
  "customer": {
    "id": "42"
  }
}
```

**Response: Create ACH for an existing Customer** (Status 200)

```json
{
  "id": "332"
}
```

---

### POST Create ACH for an existing Customer and specific Account

`POST https://dashboard.maverickpayments.com/api/ach`

An example request with an existing customer account in the Customer Vault.

```
{
    "amount": 55.95,
    "transactionType": "Debit",
    "dba": {
        "id": "5"
    },
    "customer": {
        "id": "1"
    },
    "account": {
        "id": "2"
    }
```

**Response: Create ACH for an existing Customer and specific Account** (Status 200)

```json
{
  "id": "332"
}
```

---

### DELETE Remove

`DELETE https://dashboard.maverickpayments.com/api/ach/`

A transaction can be deleted if there is no status set to it from our system.

Once a transaction gets into these statuses **Pending, Submitted** or **Held** you can only perform a **VOID** action request.

> 
**IMPORTANT** If the transaction is in these statuses:
**Transmitted**, **Settled** or **Returned** you cannot perform any actions to it.

**Response: Delete** (Status 200)

```json
null
```

---

## Hosted Form

With our ACH embedded hosted form functionality you can achieve quick, efficient and secure online transactions.

The overall process to generate and prepare a hosted gateway payment form is as follows.

- Create a POST request with the required parameters for your needs.
- We will return the code of the hosted form, html form, html link and the url in the response.

| Field | Description | Type | Required |
| --- | --- | --- | --- |
| dba | DBA Object | Object | Yes |
| dba.id | DBA ID | Integer | Yes |
| amount | Payment Amount | Number | No |
| memo | Short note or memo | String | No |
| returnUrl | The return url after payment completion (i.e. success/error page) | String | No |
| useLogo | Use the logo of your merchant profile Yes or No | ENUM | No |
| sendReceipt | Send a customized receipt after successful payment Yes or No | ENUM | No |
| lock | Use this to lock certain fields. Available: amount, memo | Array | No |

### POST Example Request

`POST https://dashboard.maverickpayments.com/api/ach/hosted-form`

```json
{
  "dba": {
    "id": 1
  },
  "amount": 2,
  "memo": "Invoice 123",
  "returnUrl": "https://example.com",
  "useLogo": "Yes",
  "sendReceipt": "Yes"
}
```

**Response: Example Request** (Status N/A)

```json
{
  "url": "https://dashboard.maverickpayments.com/ach/public/form?data=eyJpZCI6MSwidGhlbWUiOiJsaWdodCIsImFtb3VudCI6MiwibWVtbyI6Ikludm9pY2UgMTIzIiwicmV0dXJuVVJMIjoiaHR0cHM6XC9cL2V4YW1wbGUuY29tIiwibG9nbyI6IjEiLCJsb2NrIjpbImFtb3VudCIsIm1lbW8iXSwic2VuZFJlY2VpcHQiOiIxIiwiaGFzaCI6IjRkZmYyNGEyOTc4M2M5YzVlYzk4ZDg5YTJiMWI2Njc3ZDdiYjc2ZWE1Yjk1NjNjODY1NWNhNGQ4NTE2OGU4YjkifQ%3D%3D",
  "htmlForm": "<form action=\"https://dashboard.maverickpayments.com/ach/public/form\" method=\"GET\"><input type=\"hidden\" name=\"id\" value=\"1\"/><input type=\"hidden\" name=\"amount\" value=\"2\" placeholder=\"Amount\"/><input type=\"hidden\" name=\"memo\" value=\"Invoice 123\" placeholder=\"Memo\"/><input type=\"hidden\" name=\"returnURL\" value=\"https://example.com\"/><input type=\"hidden\" name=\"theme\" value=\"light\"/><input type=\"hidden\" name=\"hash\" value=\"4dff24a29783c9c5ec98d89a2b1b6677d7bb76ea5b9563c8655ca4d85168e8b9\"/><input type=\"hidden\" name=\"logo\" value=\"1\"/><input type=\"hidden\" name=\"sendReceipt\" value=\"1\"/><input type=\"hidden\" name=\"lock[]\" value=\"amount\"><input type=\"hidden\" name=\"lock[]\" value=\"memo\"><button type=\"submit\">Make Payment</button></form>",
  "htmlLink": "<a href=\"https://dashboard.maverickpayments.com/public/form?data=eyJpZCI6MSwidGhlbWUiOiJsaWdodCIsImFtb3VudCI6MiwibWVtbyI6Ikludm9pY2UgMTIzIiwicmV0dXJuVVJMIjoiaHR0cHM6XC9cL2V4YW1wbGUuY29tIiwibG9nbyI6IjEiLCJsb2NrIjpbImFtb3VudCIsIm1lbW8iXSwic2VuZFJlY2VpcHQiOiIxIiwiaGFzaCI6IjRkZmYyNGEyOTc4M2M5YzVlYzk4ZDg5YTJiMWI2Njc3ZDdiYjc2ZWE1Yjk1NjNjODY1NWNhNGQ4NTE2OGU4YjkifQ%3D%3D\">Make Payment</a>",
  "hostedForm": "<div id=\"maverick\"></div><script>(function() {var l = function() { new MaverickClient({ target: 'maverick', url: e.src, options: {\"data\":\"eyJpZCI6MSwidGhlbWUiOiJsaWdodCIsImFtb3VudCI6MiwibWVtbyI6Ikludm9pY2UgMTIzIiwicmV0dXJuVVJMIjoiaHR0cHM6XC9cL2V4YW1wbGUuY29tIiwibG9nbyI6IjEiLCJsb2NrIjpbImFtb3VudCIsIm1lbW8iXSwic2VuZFJlY2VpcHQiOiIxIiwiaGFzaCI6IjRkZmYyNGEyOTc4M2M5YzVlYzk4ZDg5YTJiMWI2Njc3ZDdiYjc2ZWE1Yjk1NjNjODY1NWNhNGQ4NTE2OGU4YjkifQ==\"} }); };if(typeof window.MaverickClient === \"undefined\") {window.webroot = \"https://dashboard.maverickpayments.com\";var e = document.createElement('script'); e.async = true;e.src = window.webroot + \"/js/ach/client.js?v=\" + Date.now();document.getElementsByTagName('head')[0].appendChild(e);e.onload = e.onreadystatechange = function() { l(); }} else { l(); }}());</script>"
}
```

---

## Customers

Use this endpoint to store customer information in your dashboard for quick ACH payment management.

Customers Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the customer | String | Yes | No | Yes |
| firstName | First name of the customer | String | Yes | Yes | No |
| lastName | Last name of the customer | String | Yes | Yes | No |
| phone | Phone number of the customer | String | Yes | No | No |
| email | Email address of the customer | String | Yes | No | No |
| address1 | Address of the customer line 1 | String | No | Yes | No |
| address2 | Address of the customer line 2 | String | No | No | No |
| city | City of the customer | String | No | Yes | No |
| state | State of the customer. Example: NY, CA, etc... | String | No | Yes | No |
| zipCode | Zip Code of the customer | String | No | Yes | No |
| accountName | Name of the account | String | No | Yes | No |
| routingNumber | Routing Number | String | Yes | Yes | No |
| accountNumber | Access Number | String | Yes | Yes | No |
| accountType | Checking or Savings | ENUM | No | Yes | No |
| identifier | External Unique ID on a merchants platform | String | Yes | No | No |
| dba | Object | Object | - | - | - |
| dba.id | DBA ID | Integer | Yes | Yes | No |
| accounts | Array of Account  Objects | Object | Yes | Yes | No |

### GET List Customers

`GET https://dashboard.maverickpayments.com/api/ach/customer`



**Response: List Customers** (Status 200)

```
{
    "items": [
        {
            "id": 45,
            "firstName": "John",
            "lastName": "Wick",
            "phone": "+1 818-727-1234",
            "email": "john.wick@example.com",
            "address1": "9024 Some Ave",
            "address2": null,
            "city": "LA",
            "state": "CA",
            "zipCode": "90069",
            "accounts": [
				{
					"id": 1,
					"name": "John Wick",
					"type": "Checking",
					"accountNumber": "*****0101",
					"routingNumber": "202020202"
				}
			],
            "identifier": null,
            "dba": {
                "id": 22
            }
        },
        {
            "id": 44,
            "firstName": "Jack",
            "lastName": "Wick",
            "phone": "+1 818-727-1234",
            "email": "john.wick@example.com",
            "address1": "9024 Thrasher Ave",
            "address2": null,
            "city": "LA",
            "state": "CA",
            "zipCode": "90069",
            "accounts": [
				{
					"id": 2,
					"name": "Jack Wick's Account",
					"type": "Checking",
					"accountNumber": "******7890",
					"routingNumber": "123456789"
				}
			],
            "identifier": null,
            "dba": {
                "id": 9
            }
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer?page=1"
        },
        "first": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer?page=1"
        },
        "last": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer?page=1"
        },
        "next": {
            "href": https://dashboard.maverickpayments.com/api/ach/customer?page=1"
        }
    },
    "_meta": {
        "totalCount": 2,
        "pageCount": 1,
        "currentPage": 1,
        "perPage": 30
    }
}
```

---

### GET View specific Customer

`GET https://dashboard.maverickpayments.com/api/ach/customer/<id>`

**Response: View specific Customer** (Status N/A)

```json
{
  "id": 45,
  "firstName": "John",
  "lastName": "Wick",
  "phone": "+1 818-727-1234",
  "email": "john.wick@example.com",
  "address1": "9024 Some Ave",
  "address2": null,
  "city": "LA",
  "state": "CA",
  "zipCode": "90069",
  "accounts": [
    {
      "id": 1,
      "name": "John Wick",
      "type": "Checking",
      "accountNumber": "*****0101",
      "routingNumber": "202020202"
    }
  ],
  "identifier": null,
  "dba": {
    "id": 22
  }
}
```

---

### POST Create Customer

`POST https://dashboard.maverickpayments.com/api/ach/customer`

```json
{
  "firstName": "John",
  "lastName": "Wick",
  "phone": "+1 818-777-7777",
  "email": "john@wick.com",
  "address1": "26520 Agoura Road 1st Floor",
  "address2": "",
  "city": "CALABASAS",
  "state": "CA",
  "zipCode": "91302",
  "accountName": "John Wick",
  "accountNumber": "134567890",
  "accountType": "Checking",
  "routingNumber": "223456789",
  "dba": {
    "id": "9"
  }
}
```

**Response: Create Customer** (Status 200)

```json
{
  "id": "46",
  "firstName": "John",
  "lastName": "Smith",
  "phone": "+1 818-777-7777",
  "email": "john@wick.com",
  "address1": "123 Agoura Road 1st Floor",
  "address2": null,
  "city": "CALABASAS",
  "state": "CA",
  "zipCode": "91302",
  "identifier": "777",
  "dba": {
    "id": "9"
  },
  "accounts": [
    {
      "id": 32,
      "name": "John Wick",
      "type": "Checking",
      "accountNumber": "******7890",
      "routingNumber": "123456789"
    }
  ]
}
```

---

### PUT Update Customer

`PUT https://dashboard.maverickpayments.com/api/ach/customer/36`

```json
{
  "accountNumber": "1234567899",
  "routingNumber": "123456789",
  "address1": "26520 Agoura Road 1st Floor"
}
```

**Response: Update Customer** (Status N/A)

```json
{
  "id": 36,
  "accountName": "John Wick",
  "accountNumber": "******7899",
  "accountType": "Checking",
  "routingNumber": "123456789",
  "accounts": [
    {
      "id": 32,
      "name": "John Wick",
      "type": "Checking",
      "accountNumber": "******7899",
      "routingNumber": "123456789"
    }
  ],
  "dba": {
    "id": 1
  },
  "firstName": "John",
  "lastName": "Wick",
  "phone": "+1 818-777-7777",
  "email": "john@wick.com",
  "address1": "26520 Agoura Road 1st Floor",
  "address2": null,
  "city": "Calabasas",
  "state": "CA",
  "zipCode": "91302",
  "identifier": "7727"
}
```

---

### DELETE Delete a Customer

`DELETE https://dashboard.maverickpayments.com/api/ach/customer/<id>`

**Response: Delete a Customer** (Status 200)

```json
[]
```

---

## Customer Accounts

Account Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the account | String | Yes | No | Yes |
| name | Name of the account | String | Yes | Yes | No |
| type | Checking or Savings | ENUM | Yes | Yes | No |
| routingNumber | Routing Number | String | Yes | Yes | No |
| accountNumber | Access Number | String | Yes | Yes | No |

### GET List Customer Accounts

`GET https://dashboard.maverickpayments.com/api/ach/customer74/account`



**Response: List Customer Accounts** (Status 200)

```
{
    "items": [
        {
			"id": 32,
			"name": "John Wick",
			"type": "Checking",
			"accountNumber": "******7890",
			"routingNumber": "123456789"
		}
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer/74/account?page=1"
        },
        "first": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer/74/account?page=1"
        },
        "last": {
            "href": "https://dashboard.maverickpayments.com/api/ach/customer/74/account?page=1"
        },
    },
    "_meta": {
        "totalCount": 3,
        "pageCount": 1,
        "currentPage": 1,
        "perPage": 30
    }
}
```

---

### POST Create Customer Account

`POST https://dashboard.maverickpayments.com/api/ach/customer/74/account`

```json
{
  "name": "Jack Wick",
  "type": "Savings",
  "accountNumber": "987654321",
  "routingNumber": "123456789"
}
```

**Response: Create Customer Account** (Status 200)

```json
{
  "id": "36",
  "name": "Jack Wick",
  "type": "Savings",
  "accountNumber": "*****4321",
  "routingNumber": "123456789"
}
```

---

### PUT Update Customer Account

`PUT https://dashboard.maverickpayments.com/api/ach/customer/74/account/36`

```json
{
  "type": "Checking"
}
```

**Response: Update Customer Account** (Status N/A)

```json
{
  "id": 36,
  "name": "Jack Wick",
  "type": "Checking",
  "accountNumber": "*****4321",
  "routingNumber": "123456789"
}
```

---

### DELETE Delete a Customer Account

`DELETE https://dashboard.maverickpayments.com/api/ach/customer/74/account/36`

```json
{
  "name": "Jack Wick",
  "type": "Savings",
  "accountNumber": "987654321",
  "routingNumber": "123456789"
}
```

**Response: Delete a Customer Account** (Status 200)

```json
[]
```

---

## Bank Information

Utilizing this endpoing you can view/verify the bank inforamtion associated with an ABA/Routing Number.

ABA Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | ABA/Routing Number | Integer | Yes | No | Yes |
| bank | Name of the bank | String | No | No | Yes |

### GET View

`GET https://dashboard.maverickpayments.com/api/ach/aba/<aba>`

**Response: View** (Status 200)

```json
{
  "id": "011000015",
  "bank": "FEDERAL RESERVE BANK OF BOSTON"
}
```

---

## ACH Settlements

Utilizing this endpoint you can view your ACH settlement details

Settlement Object

| Fields | Description | Type |
| --- | --- | --- |
| settlement | Settlement Object | Object |
| settlement.id | Settlement ID | Integer |
| settlement.date | Settlement Date | DateTime |
| settlement.amount | Settlement Amount | Number |
| settlement.type | Settlement Type Origination File Settlement,Late Return,ATMVerify Fee Only Settlement,Reserved for Future Use,Reserve Release,Transaction Fee Only Settlement | ENUM |
| approvedDebits | Approved Debit Amount | Number |
| approvedCredits | Approved Credit Amount | Number |
| fees | Fees Object | Object |
| fees.debitCredit | Debit/Credit Fee Amount | Number |
| fees.noc | NOC Fee Amount | Number |
| fees.return | Return Fee Amount | Number |
| fees.lateReturn | Late Return Fee Amount | Number |
| fees.admin | Administrative Fee Amount | Number |
| reserve | Total Reserve Amount | Number |
| discount | Total Discount Amount | Number |
| lateReturns | Total Late Returns Amount | Number |
| hasDetails | Flag whether Details are attached Yes or No | ENUM |

### GET List

`GET https://dashboard.maverickpayments.com/api/ach/settlements/<dbaId>`

List settlements for a specific `dba.id`

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "settlement": {
        "id": 88757,
        "date": "2023-07-20 08:40:00",
        "amount": "3500.00",
        "type": "Origination File Settlement"
      },
      "approvedDebits": "3500.00",
      "approvedCredits": "0.00",
      "fees": {
        "debitCredit": "0.00",
        "noc": "0.00",
        "return": "0.00",
        "lateReturn": "0.00",
        "admin": "0.00"
      },
      "reserve": "0.00",
      "discount": "0.00",
      "lateReturns": "0.00",
      "hasDetails": "Yes"
    },
    {
      "settlement": {
        "id": 88329,
        "date": "2023-07-17 08:47:00",
        "amount": "10750.00",
        "type": "Origination File Settlement"
      },
      "approvedDebits": "10750.00",
      "approvedCredits": "0.00",
      "fees": {
        "debitCredit": "0.00",
        "noc": "0.00",
        "return": "0.00",
        "lateReturn": "0.00",
        "admin": "0.00"
      },
      "reserve": "0.00",
      "discount": "0.00",
      "lateReturns": "0.00",
      "hasDetails": "Yes"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732?page=1"
    }
  },
  "_meta": {
    "totalCount": 2,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/ach/settlements/<dbaId>/details/<settlementId>`

Get settlement details for the given `dba.id` and `settlement.id`

Settlement Details Object

| Fields | Description | Type | Filterable |
| --- | --- | --- | --- |
| transaction | Transaction Object | Object | No |
| transaction.id | Transaction ID | Integer | Yes |
| transaction.type | Transaction Type debit, credit | ENUM | No |
| amount | Total Amount | Number | Yes |
| customerId | Customer ID | String | No |
| accountName | Account Name | String | Yes |

**Response: View** (Status 200)

```json
{
  "items": [
    {
      "transaction": {
        "id": 92297509,
        "type": "credit"
      },
      "amount": "3500.00",
      "customerId": "D1732A4527467",
      "accountName": "Checking"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732/details/88757?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732/details/88757?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/ach/settlements/1732/details/88757?page=1"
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

## ACH Webhooks

All the ACH group of events you can subscribe to.

### New ACH Record

Notification when a new ACH record is created.

***Event Identification***

{
    ...
    "module": "ach",
    "action": "create",
    "data": achObject,
    ...
}

### ACH Status Update

Notification when an ACH status is updated.

***Event Identification***

{
    ...
    "module": "ach",
    "action": "updateStatus",
    "data": achObject,
    ...
}

### New ACH Customer

Notification when a new ACH Customer has been successfully added.

{
    ...
    "module": "ach",
    "action": "createCustomer",
    "data": achObject,
    ...
}

