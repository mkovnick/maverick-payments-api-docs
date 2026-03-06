# Reporting

You can use this endpoint for all the available reports through our API.

## Sandbox

**IMPORTANT** Please be aware the reporting section URL is different than what is referenced above in the merchant section of this documentation. Please ensure to use the correct URL endpoint for reporting as shown below.

### GET Sandbox Dashboard

`GET https://sandbox-dashboard.maverickpayments.com/<path>`

For testing purposes, please use our sandbox endpoint.

---

## Authorizations

Returns a list of all authorizations for a specific `dba.id`

> 
**IMPORTANT** If no `date` is specified in the request as a filter we will return authorizations for the last 5 days from the current date. 

Authorizations Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Auth Identification Number | Integer | No | No | Yes |
| card | Card details | Object | No | No | Yes |
| card.number | Card number | Integer | Yes | No | Yes |
| card.bin | BIN Object | Object | No | No | Yes |
| card.bin.bin | Bank Identification Number | Integer | Yes | No | Yes |
| card.bin.brand | Brand of the card | String | Yes | No | Yes |
| card.bin.type | Debit, Credit or ChargeCard | ENUM | No | No | Yes |
| card.bin.category | Category of the card | String | No | No | Yes |
| card.bin.organization | Organization | String | No | No | Yes |
| card.bin.country | Country | Object | No | No | Yes |
| card.bin.country.name | Name of the country | String | No | No | Yes |
| card.bin.country.code | ISO Code of the country | String | No | No | Yes |
| amount | Authorized amount | Number | No | No | Yes |
| type | Debit, Credit or PIN Debit | ENUM | Yes | No | Yes |
| terminal | Terminal details | Object | No | No | Yes |
| terminal.id | Terminal system id | Integer | No | No | Yes |
| terminal.number | Terminal Identification Number | Integer | Yes | No | Yes |
| date | Datetime of the authorization | Datetime | Yes | No | Yes |
| status | Authorization Status | ENUM | Yes | No | Yes |
### Authorization Statuses
Below you can find some of the most common authorization statuses:

> 
Keep in mind that we may return other statuses as well this is just for your quick reference. 

| Status | Description |
| --- | --- |
| Successful approval/completion | The authorization has been successfully approved |
| Insufficient funds | The authorization was declined due to insufficient funds on the card |
| Do not honor | The authorization has been completely rejected by the issuing bank |
| Pick up card | The authorization has been Pick up card and needs to be held if possible. (Usually a stolen card) |
| Refer to Issuer | The authorization has been declined. The customer should contact their bank for more information |
| Invalid account number | The authorization has been declined. The card number has been incorrectly entered |

### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/authorizations/<dbaId>`

> 
**IMPORTANT** If no `date` is specified in the request as a filter we will return authorizations for the last 5 days from the current date.

**Response: List** (Status N/A)

```
 {
            "id": "22376031",
            "card": {
                "number": "473702XXXXXX6363",
                "bin": {
                    "bin": "473702",
                    "brand": "Visa",
                    "organization": "Wells Fargo Bank, N.a.",
                    "type": "Debit",
                    "category": "Classic",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": "0.01",
            "type": "Credit",
            "terminal": {
                "id": "14",
                "number": 7000
            },
            "date": "2020-03-24 00:10:26",
            "status": "Successful approval/completion"
        },
        {
            "id": "22375683",
            "card": {
                "number": "443048XXXXXX5662",
                "bin": {
                    "bin": "443048",
                    "brand": "Visa",
                    "organization": "Pnc Bank, N.a.",
                    "type": "Debit",
                    "category": "Classic",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": "29.99",
            "type": "Debit",
            "terminal": {
                "id": "14",
                "number": 7000
            },
            "date": "2020-03-24 00:31:25",
            "status": "Successful approval/completion"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/authorizations/1?page=1"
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

### GET List with Filters

`GET https://dashboard.maverickpayments.com/api/reporting/authorizations/<dbaId>?filter[card.bin.brand]=Visa&filter[terminal.number]=7000&filter[date][gte]=2020-03-24 00:00:00&filter[date][lte]=2020-03-24 23:59:59`

Example request to list all authorizations for a specific `dbaId`, `card.bin.brand.visa` and `terminal.number` between a date range

**Response: List with Filters** (Status N/A)

```
 {
            "id": "22375683",
            "card": {
                "number": "443048XXXXXX5662",
                "bin": {
                    "bin": "443048",
                    "brand": "Visa",
                    "organization": "Pnc Bank, N.a.",
                    "type": "Debit",
                    "category": "Classic",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": "0.01",
            "type": "Credit",
            "terminal": {
                "id": "14",
                "number": 7000
            },
            "date": "2020-03-24 00:31:25",
            "status": "Successful approval/completion"
        },
        {
            "id": "22375518",
            "card": {
                "number": "453825XXXXXX9026",
                "bin": {
                    "bin": "453825",
                    "brand": "Visa",
                    "organization": "Bank Of Nova Scotia",
                    "type": "Credit",
                    "category": "Business",
                    "country": {
                        "name": "Canada",
                        "code": "CA"
                    }
                }
            },
            "amount": "0.01",
            "type": "Credit",
            "terminal": {
                "id": "14",
                "number": 7000
            },
            "date": "2020-03-24 00:50:42",
            "status": "Successful approval/completion"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/authorizations/1?filter%5Bcard.bin.brand%5D=Visa&filter%5Bterminal.number%5D=7000&filter%5Bdate%5D%5Bgte%5D=2020-03-24+00%3A00%3A00&filter%5Bdate%5D%5Blte%5D=2020-03-24+23%3A59%3A59&page=1"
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

## Batches

View batches for a specific `dbaId`. You can view the full batch summary for a specific date or ID and also all the transactions that are included in that batch.

> 
**IMPORTANT** If no `batch.date` is specified in the request as a filter we will return results for the last 5 days from the current date. 

Batch Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Batch Identification Number | Integer | No | No | Yes |
| card | Card details | Object | No | No | Yes |
| card.number | Card number | Integer | Yes | No | Yes |
| card.bin | BIN Objecct | Objecct | No | No | Yes |
| card.bin.bin | Bank Identification Number | Integer | No | No | Yes |
| card.bin.brand | Brand of the card | String | Yes | No | Yes |
| card.bin.type | Debit, Credit or ChargeCard | ENUM | No | No | Yes |
| card.bin.category | Category of the card | String | No | No | Yes |
| card.bin.organization | Organization | String | No | No | Yes |
| card.bin.country | Country | Object | No | No | Yes |
| card.bin.country.name | Name of the country | String | No | No | Yes |
| card.bin.country.code | ISO Code of the country | String | No | No | Yes |
| amount | Captured amount | Number | Yes | No | Yes |
| adjustment | The adjusted amount between authorized and captured (Tip amount) | Number | No | No | Yes |
| type | Debit (sale) оrCredit(refund) transaction | ENUM | Yes | No | Yes |
| terminal | Terminal details | Object | No | No | Yes |
| terminal.vNumber | Terminal V# | Integer | Yes | No | Yes |
| terminal.id | Terminal System ID | Integer | No | No | Yes |
| terminal.number | Terminal Identification Number | Integer | Yes | No | Yes |
| batch | Batch details | Object | No | No | Yes |
| batch.id | Batch ID | String | Yes | No | Yes |
| batch.date | Batch date | Date | Yes | No | Yes |
| batch.sequence | Batch sequence | String | Yes | No | Yes |
| reject | Reject Object | Object | No | No | Yes |
| reject.code | Reject Code | String | Yes | No | Yes |
| reject.codeDescription | Reject Code Description | String | No | No | Yes |
| date | Date of the transaction | Date | Yes | No | Yes |

### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/batches/<dbaId>`

Use this endpoint to list all the batches for a specific `dba.id`

> 
**IMPORTANT** If no `batch.date` is specified in the request as a filter we will return results for the last 5 days from the current date.

**Response: List** (Status 200)

```
{
    "items": [
        {
            "id": 123456789,
            "card": {
                "number": "531269******0736",
                "bin": {
                    "bin": 531259,
                    "brand": "Mastercard",
                    "organization": "Bank Of America, National Association",
                    "type": "Debit",
                    "category": "Enhanced",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": "10.00",
            "adjustment": "0.00",
            "type": "credit",
            "referenceNumber": "12345693222900012481321",
            "purchaseId": SSS-2023032405742994,
            "terminal": null,
            "batch": {
                "id": xxxxxxx,
                "date": "2020-03-22",
                "sequence": "446"
            },
             "reject": {
                "code": "0238",
                "description": "Excessive transaction amount"
            },
            "date": "2020-03-22"
        },
        {
            "id": 123456790,
            "card": {
                "number": "483312******8992",
                "bin": {
                    "bin": 483312,
                    "brand": "Visa",
                    "organization": "Jpmorgan Chase Bank, N.a.",
                    "type": "Debit",
                    "category": "Classic",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": "100.00",
            "adjustment": "0.00",
            "type": "debit",
            "referenceNumber": "123456213222900012457999",
            "purchaseId": null,
            "terminal": null,
            "batch": {
                "id": xxxxxxx,
                "date": "2020-03-22",
                "sequence": "447"
            },
             "reject": {
                "code": "0238",
                "description": "Excessive transaction amount"
            },
            "date": "2020-03-22"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/batches/56921?page=1"
        },
        "first": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/batches/56921?page=1"
        },
        "last": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/batches/56921?page=1"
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

### GET List with Filters

`GET https://dashboard.maverickpayments.com/api/reporting/batches/<dba id>?filter[card.bin.brand]=Visa&filter[date][gte]=2020-03-24&filter[date][lte]=2020-03-24`

Example request to list all the transactions the are included in a batch for a specific date

**Response: List with Filters** (Status 200)

```
 {
     "items": [
         {
            "id": "17385312",
            "card": {
                "number": "531259XXXXXX0736",
                "bin": {
                    "bin": "531259",
                    "brand": "Mastercard",
                    "organization": "Bank Of America, National Association",
                    "type": "Debit",
                    "category": "Enhanced",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": -0.01,
            "adjustment": 0,
            "type": "credit",
            "purchaseId": "SSS-2023032405742994",
            "terminal": {
                "vNumber": null,
                "id": null,
                "number": null
            },
            "batch": {
                "id": "xxxxxxx",
                "date": "2020-03-22",
                "sequence": "445"
            },
             "reject": {
                "code": "0238",
                "description": "Excessive transaction amount"
            },
            "date": "2020-03-22"
        },
        {
            "id": "17385309",
            "card": {
                "number": "483312XXXXXX8992",
                "bin": {
                    "bin": "483312",
                    "brand": "Visa",
                    "organization": "Jpmorgan Chase Bank, N.a.",
                    "type": "Debit",
                    "category": "Classic",
                    "country": {
                        "name": "United States",
                        "code": "US"
                    }
                }
            },
            "amount": -0.11,
            "adjustment": 0,
            "type": "credit",
            "purchaseId": "SSS-54552405742994",
            "terminal": {
                "vNumber": null,
                "id": null,
                "number": null
            },
            "batch": {
                "id": "xxxxxxx",
                "date": "2020-03-22",
                "sequence": "446"
            },
             "reject": {
                "code": "0238",
                "description": "Excessive transaction amount"
            },
            "date": "2020-03-22"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/batches/14?page=1"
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

### GET Summary

`GET https://dashboard.maverickpayments.com/api/reporting/batch-summary/<dba.id>/<batch.id> or <batch.date>`

**Response: Summary** (Status 200)

```json
{
  "debit": "148.16",
  "credit": "-48.00",
  "date": "2020-03-22",
  "sequence": "391",
  "splitFunding": "12.2",
  "amount": 100.16,
  "id": "r8nV0N"
}
```

---

## Payouts

You can utilize this endpoint to list all payout information for a specific `dba.Id`

Payouts List Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| processingDate | Date | Date | Yes | No | Yes |
| deposit | Deposit Amount | Number | No | No | Yes |
| feeTotalAmount | Fee Amount | Number | No | No | Yes |
| chargeback | Chargeback Object | Object | No | No | Yes |
| chargeback.totalCount | Chargeback Count | Integer | No | No | Yes |
| chargeback.totalAmount | Chargeback Amount | Number | No | No | Yes |
| reservedAmount | Reserve Amount | Number | No | No | Yes |
| releasedAmount | Released Amount | Number | No | No | Yes |
| batches | Batch Object | Object | No | No | Yes |
| batches.date | Batch Date | Date | No | No | Yes |
| batches.amount | Batch Amount | Number | No | No | Yes |
| batches.sequence | Batch ID / # | Integer | No | No | Yes |

### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/payouts/acq/<dbaId>?filter[processingDate][gte]=2023-04-01&filter[processingDate][lte]=2023-04-30`

> 
**NOTE** Keep in mind that running this request without specifying a processingDate filter will return all available records for the current month

**Response: List with Date Range** (Status 200)

```json
{
  "items": [
    {
      "processingDate": "2023-04-12",
      "deposit": 9731.14,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-12",
        "amount": "9731.14",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-11",
      "deposit": 11717.87,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-11",
        "amount": "11717.87",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-10",
      "deposit": 10473.83,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-10",
        "amount": "10473.83",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-09",
      "deposit": 5779.3,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-09",
        "amount": "8881.54",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-07",
      "deposit": 10971.79,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-07",
        "amount": "10971.79",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-06",
      "deposit": 12333.28,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-06",
        "amount": "12333.28",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-05",
      "deposit": 13538.1,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-05",
        "amount": "13538.10",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-04",
      "deposit": 15223,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-04",
        "amount": "15223.00",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-03",
      "deposit": 18818.1,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-03",
        "amount": "18818.10",
        "sequence": "391"
      }
    },
    {
      "processingDate": "2023-04-02",
      "deposit": 17091.86,
      "feeTotalAmount": 0,
      "chargeback": {
        "totalCount": 0,
        "totalAmount": 0
      },
      "reservedAmount": 0,
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-02",
        "amount": "27719.63",
        "sequence": "391"
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/reporting/payouts/acq/9?filter%5BprocessingDate%5D%5Bgte%5D=2023-04-01&filter%5BprocessingDate%5D%5Blte%5D=2023-04-30&page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/reporting/payouts/acq/9?filter%5BprocessingDate%5D%5Bgte%5D=2023-04-01&filter%5BprocessingDate%5D%5Blte%5D=2023-04-30&page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/reporting/payouts/acq/9?filter%5BprocessingDate%5D%5Bgte%5D=2023-04-01&filter%5BprocessingDate%5D%5Blte%5D=2023-04-30&page=1"
    }
  },
  "_meta": {
    "totalCount": 10,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET View

`GET https://dashboard.maverickpayments.com/api/reporting/payout/acq/<dbaId>/<processingDate>`

View detailed payout information for a specific date

Payouts View Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| processingDate | Date | Date | Yes | Yes | Yes |
| deposit | Deposit Amount | Number | No | No | Yes |
| fees | Fee Object | Object | No | No | Yes |
| fees.items | Fees Items Object | Object | No | No | Yes |
| fees.items.cardType | Fee Card Type | String | No | No | Yes |
| fees.items.amount | Fee Amount | Number | No | No | Yes |
| fees.totalAmount | Fees Total Amount | Number | No | No | Yes |
| chargebacks | Chargebacks Object | Object | No | No | Yes |
| chargebacks.items | Chargebacks Items Object | Object | No | No | Yes |
| chargebacks.items.referenceNumber | Chargeback Reference Number | String | No | No | Yes |
| chargebacks.items.amount | Chargeback Amount | Number | No | No | Yes |
| chargebacks.totalCount | Chargebacks Total Count | Integer | No | No | Yes |
| chargebacks.totalAmount | Chargebacks Amount | Number | No | No | Yes |
| reservedFunding | Reserved Funding Object | Object | No | No | Yes |
| reservedFunding.items | Reserved Funding Items Object | Object | No | No | Yes |
| reservedFunding.items.department | Reserve Department | String | No | No | Yes |
| reservedFunding.items.amount | Reserve Amount | Number | No | No | Yes |
| reservedFunding.totalAmount | Reserved Funding Amount | Number | No | No | Yes |
| releasedAmount | Released Amount | Number | No | No | Yes |
| batches | Batch Object | Object | No | No | Yes |
| batches.date | Batch Date | Date | No | No | Yes |
| batches.amount | Batch Amount | Number | No | No | Yes |
| batches.sequence | Batch ID / # | Integer | No | No | Yes |

**Response: View** (Status 200)

```json
{
  "items": [
    {
      "processingDate": "2023-04-05",
      "deposit": 732.79,
      "fees": {
        "items": [
          {
            "cardType": "MASTERCARD",
            "amount": "0.24"
          },
          {
            "cardType": "MC DEBIT",
            "amount": "17.34"
          },
          {
            "cardType": "VISA",
            "amount": "1.00"
          },
          {
            "cardType": "VISA DEBIT",
            "amount": "3.37"
          }
        ],
        "totalAmount": 21.95
      },
      "chargebacks": {
        "items": [
          {
            "referenceNumber": "90001705578",
            "amount": "-39.95"
          }
        ],
        "totalCount": 1,
        "totalAmount": -39.95
      },
      "reservedFunding": {
        "items": [
          {
            "department": "RISK - AXIOM",
            "amount": "83.86"
          }
        ],
        "totalAmount": 83.86
      },
      "releasedAmount": 0,
      "batches": {
        "date": "2023-04-05",
        "amount": "1212.05",
        "sequence": "391"
      }
    }
  ],
  "_meta": {
    "totalCount": 1,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

### GET Export

`GET https://dashboard.maverickpayments.com/api/reporting/request`

```json
{
  "name": "PayoutsExport",
  "params": {
    "format": "csv",
    "from": "2023-04-01",
    "to": "2023-04-10",
    "merchantAccountId": 1
  }
}
```

**Response: Export** (Status 200)

```json
{
  "id": 1
}
```

---

## Chargebacks

You can use this endpoint to manage all chargeback-related information.

You can do the following:

- List all chargebacks for a specific `dba.id`
- View specific chargeback information for `chargeback.id`
- Dispute a `case.id` for a specific `chargeback.id`

### How to use our Chargeback system
Our chargeback system is designed around chargeback cases. When the first case arrives we create a chargeback with an `id.`Every new case that arrives for a specific chargeback `id` updates the chargeback information and gets listed in the `cases` object.

> 
**IMPORTANT** A specific `chargeback.id` can have more than one cases associated with it, as new information can arrive. 

#### We suggest the current flow:

- List your chargebacks. If a certain `chargeback.id` has `attention`=Yes, you can dispute it and upload evidence.
- View the specific `chargeback.id`, this will list one or more cases associated with the chargeback. Make note of the `case.id` that has `attention`=Yes.
- Use our **Attachments** and upload temporary file/files for the dispute.
- **Create** a dispute to a `case.id` for a specific `chargeback.id`
- **Preview** the created dispute if needed before submitting it.
- Use the Dispute **Submit** endpoint to submit the dispute file to a specific `chargeback.id`

Chargeback Object

| Fields | Description | Type |
| --- | --- | --- |
| id | The unique ID that is assigned by our system to every chargeback | Integer |
| dba | Object | Object |
| dba.id | The ID of the DBA | Integer |
| type | Chargeback or Retrieval | ENUM |
| amount | The amount of the retrieval or chargeback. This is not always equal to the amount of the transaction. | Number |
| card | Object | Integer |
| card.brand | Card Brand | String |
| card.number | Card Number | String |
| date | Object | Object |
| date.posted | The post date as reported by the issuer. | Date |
| date.loaded | The date the retrieval request or chargeback was loaded in the system. | Date |
| date.lastLoaded | The date of the last case loaded in the system for the chargeback. | Date |
| date.disputed | Date when the dispute was submitted. | Date |
| reason | Object | Object |
| reason.code | Chargeback reason code | String |
| reason.description | Chargeback reason description | String |
| fraud | Yes or No | ENUM |
| attention | Yes or No If the merchant's attention is required. | ENUM |
| status | Processed, Won, Lost | ENUM |

### Disputes

By utilizing this endpoint you can dispute specific chargeback cases.

The process is as follows:

- First, use our standard [Attachments](#6937871f-3321-4ff1-a6f2-20a6f925c137) endpoint but you need to pass an additional URL parameter `temporary`. This will return a unique `id`.
- After you have your temporary file id you can create the Dispute for a specific `chargeback.id` and the desired `case.id`.

You can see the examples below

#### POST Upload a temporary file

`POST https://dashboard.maverickpayments.com/api/attachment/upload/temporary`

In order to upload a temporary file and submit a dispute to a chargeback case you need to utilize our standard Attachments endpoint and pass an additional URL parameter `temporary`

**Response: Upload a temporary file** (Status N/A)

```json
{
  "id": "47c2fd1ebac89e2d5244b847c9b869fb",
  "name": "disputeinfo.pdf",
  "type": "application/pdf",
  "size": 245311
}
```

---

#### POST Create a Dispute

`POST https://dashboard.maverickpayments.com/api/reporting/chargeback/<chargebackId>/dispute/<casesId>/create`

After uploading the file/files you need to create the dispute by assigning all the temporary `attachment.id` to the `case.id`.

**Response: Create a Dispute** (Status 200)

```json
{
  "disputeId": "2023101033545_20230516123226"
}
```

---

#### GET Preview

`GET https://dashboard.maverickpayments.com/api/reporting/chargeback/<chargebackId>/dispute/<casesId>/preview/<disputeId>`

Use this endpoint if you want to preview your dispute before submitting it.

**Response: Preview** (Status 200)

---

#### POST Submit

`POST https://dashboard.maverickpayments.com/api/reporting/chargeback/<chargebackId>/dispute/<casesId>/submit/<disputeId>`

Use this endpoint to submit your dispute

**Response: Submit** (Status 200)

```json
{
  "id": 5336147,
  "name": "IN_5671_CASES_2023101033545_20230516123226.pdf",
  "type": "application/pdf",
  "size": 16616,
  "createdOn": "2023-05-16 12:34:37"
}
```

---

### Webhooks

Use webhooks to be notified about events that happen in your account.

Webhook Object

| Fields | Description | Type |
| --- | --- | --- |
| id | Unique ID of the event | Integer |
| module | Event group | String |
| action | Event identifier | String |
| date | Date of the event | Datetime |
| data | Event Data | Object |
#### Example
{
    "id": "1",
    "module": "ach",
    "action": "create",
    "date": "2019-08-03 19:31:55",
    "data": {...}
}

#### Signatures

We sign the webhook events that are sent to your endpoints. We do so by including a signature in each event's `Webhook-Signature` header. This allows you to verify that the events were sent by us, not by a third party.

> 
**IMPORTANT** You are not required to implement this kind of signature check, but it's **strongly recommended**.

`Webhook-Signature` is a [SHA-512](https://en.wikipedia.org/wiki/SHA-2) sum of following fields `<webhookSignature><id><module><action><date>`

You can view and manage your **Webhook Signature** in your Dashboard. Keep in mind that every **Webhook URL** has its own `<webhookSignature>`

#### Events

Groups of events you can subscribe to.

##### Chargeback

Chargeback group of events you can subscribe to.

***Chargeback Object***

| Fields | Description | Type |
| --- | --- | --- |
| id | The unique ID assigned by our system to every case. | Integer |
| dba | Object | Object |
| dba.id | The ID of the DBA | Integer |
| identifier | The Merchant Identification Number (MID) | Integer |
| disputeId | We assign a unique ID to the first case of a dispute. Every related case update will have a unique id and the same disputeId. | Integer |
| merchantRefId | A reference number provided by merchant or their vendor for this transaction. | String |
| merchantEmail | Merchant email address | String |
| number | The unique number assigned by the bank system to every case. | String |
| type | Chargeback or Retrieval | ENUM |
| visaRDR | Yes or No Identifies if the chargeback is Visa RDR | ENUM |
| authCode | The authorization code passed with the settlement record | String |
| acquirerReferenceNumber | Unique number assigned to a credit card transaction as it moves through the payment flow. | String |
| gatewayId | Unique ID of the Payment Gateway | Integer |
| gatewayExternalId | Unique record identifiers from a system outside of Payment Gateway | String |
| amount | The amount of the retrieval or chargeback. This is not always equal to the amount of the transaction. | Number |
| transaction | Object | Object |
| transaction.number | The unique payment ID that is assigned per transaction from the system. | String |
| transaction.amount | The original transaction amount. | Number |
| transaction.date | Transaction Date | Date |
| transaction.card | Object | Object |
| transaction.card.brand | Card Brand | String |
| transaction.card.number | Card Number | String |
| date | Object | Object |
| date.posted | The post date as reported by the issuer. | Date |
| date.loaded | The date the retrieval request or chargeback was loaded in the system. | Date |
| date.disputed | Date when the dispute was submitted. | Date |
| date.receivedDate | Date the retrieval request or chargeback was submitted by the Issuer. | Date |
| date.lastActionDate | Date the case needs to be resolved. | Date |
| description | Case information. | String |
| fraud | Yes or No | ENUM |
| attention | Yes or No If the merchant's attention is required | ENUM |
| status | Processed, Won, Lost | ENUM |
***Example***

{
    "id": "200",
    "dba": {
        "id": "1217"
    },
    "identifier": "201100000000",
    "disputeId": "100",
    "merchantRefId": "0123456",
    "merchantEmail": "jhon@example.com",
    "number": "2019248118022",
    "type": "Chargeback",
    "visaRDR": "No",
    "authCode": "1233123R",
    "acquirerReferenceNumber": null,
    "gateway": {
        "id": 24,
        "externalId": null
    },
    "amount": 33.49,
    "transaction": {
        "number": "111119380905678",
        "amount": 33.49,
        "date": "2019-12-01",
        "card": {
            "brand": "Visa",
            "number": "412345XXXXXX1234"
        }
    },
    "date": {
        "posted": "2019-12-10",
        "loaded": "2019-12-15",
        "disputed": "2019-12-09",
        "receivedDate": "2019-12-09",
        "lastActionDate": "2019-12-19"
    },
    "description": "Cancelled Recurring Transaction",
    "fraud": "No",
    "attention": "Yes",
    "status": "Lost"
}

##### New Chargeback Record

Notification when a new Chargeback record is created.

***Event Identification***

{
    ...
    "module": "chargeback",
    "action": "create",
    "data": chargebackObject,
    ...
}

##### Chargeback Update

Notification when a Chargeback is updated.

***Event Identification***

{
    ...
    "module": "chargeback",
    "action": "update",
    "data": chargebackObject,
    ...
}

### View

#### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/chargebacks`

You can utilize this endpoint to list all chargebacks

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 5545,
      "dba": {
        "id": 9
      },
      "type": "Chargeback",
      "amount": "39.00",
      "card": {
        "number": "434257******9716",
        "brand": "Visa"
      },
      "date": {
        "posted": "2023-04-06",
        "loaded": "2023-04-12",
        "lastLoaded": "2023-04-12",
        "disputed": "2023-04-13 17:44:59"
      },
      "fraud": "Yes",
      "attention": "Yes",
      "status": "Lost"
    },
    {
      "id": 5528,
      "dba": {
        "id": 9
      },
      "type": "Chargeback",
      "amount": "39.00",
      "card": {
        "number": "402347******9171",
        "brand": "Visa"
      },
      "date": {
        "posted": "2023-04-09",
        "loaded": "2023-04-12",
        "lastLoaded": "2023-04-12",
        "disputed": "2023-04-13 17:49:00"
      },
      "fraud": "Yes",
      "attention": "Yes",
      "status": "Lost"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com//api/reporting/chargebacks?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com//api/reporting/chargebacks?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com//api/reporting/chargebacks?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com//api/reporting/chargebacks?page=1"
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

#### GET View

`GET https://dashboard.maverickpayments.com/api/reporting/chargeback/<id>`

By utilizing this endpoint you can view detailed information for a specific chargeback

| Fields | Description | Type |
| --- | --- | --- |
| id | The unique ID that is assigned by our system to every case. | Integer |
| dba | Object | Object |
| dba.id | The ID of the DBA | Integer |
| mid | The Merchant Identification Number (MID) | Integer |
| merchantRefId | A reference number provided by the merchant or their vendor for this transaction. | String |
| merchantEmail | Merchant email address | String |
| type | Chargeback or Retrieval | ENUM |
| visaRDR | Yes or No - Identifies if the chargeback is Visa RDR | ENUM |
| authCode | The authorization code passed with the settlement record | String |
| acquirerReferenceNumber | An identification number for a credit card transaction assigned by the acquirer. | Object |
| gateway | Object | Object |
| gateway.id | If using our internal gateway this is the unique payment ID that is assigned to every transaction | Integer |
| gateway.externalID | If using our internal gateway this is the externalID of the transaction | Integer |
| amount | The amount of the retrieval or chargeback. This is not always equal to the amount of the transaction. | Number |
| transaction | Object | Object |
| transaction.id | The unique payment ID that is assigned per transaction from the system. | String |
| transaction.amount | The original transaction amount or case amount if unable to find the original transaction | Number |
| transaction.date | Transaction Date | Date |
| transaction.card | Object | Object |
| transaction.card.brand | Card Brand | String |
| transaction.card.number | Card Number | String |
| transaction.reason | Object | Object |
| transaction.reason.code | Transaction Auth reason code | String |
| transaction.reason.description | Transaction Auth reason description | String |
| date | Object | Object |
| date.posted | The post date as reported by the issuer. | Date |
| date.loaded | The date the retrieval request or chargeback was loaded in the system. | Date |
| date.lastLoaded | The date of the last case loaded in the system for the chargeback. | Date |
| date.disputed | Date when the dispute was submitted. | Date |
| date.receivedDate | Date the retrieval request or chargeback was submitted by the Issuer. | Date |
| date.lastActionDate | Date the case needs to be resolved. | Date |
| reason | Object | Object |
| reason.code | Chargeback reason code | String |
| reason.description | Chargeback reason description | String |
| fraud | Yes or No | ENUM |
| attention | Yes or No If the merchant's attention is required | ENUM |
| cases | Array of objects | Array |
| cases.id | Unique case ID assigned by our system | Integer |
| cases.type | Chargeback or Retrieval | ENUM |
| cases.number | Unique case number assigned by the external system(bank) | Integer |
| cases.description | Case description | String |
| cases.date | Object | Object |
| cases.date.loaded | The date the case was loaded in the system. | Date |
| cases.date.disputed | The date and time of the last dispute uploaded to the case | Datetime |
| cases.fraud | Yes or No if the case is considered fraud | ENUM |
| cases.attention | Yes or No if the case requires merchants' attention | ENUM |
| cases.status | Processed, Won, Lost | ENUM |
| cases.attachments | Array of objects listing information for the last uploaded dispute | Array |
| status | Processed, Won, Lost | ENUM |

**Response: View** (Status 200)

```json
{
  "id": 5545,
  "dba": {
    "id": 9
  },
  "mid": 40111950369,
  "merchantRefId": "SSS-2023040518402732",
  "merchantEmail": "",
  "type": "Chargeback",
  "visaRDR": "No",
  "authCode": "049684",
  "acquirerReferenceNumber": "12345063096900012627661",
  "gateway": {
    "id": null,
    "externalId": null
  },
  "amount": "39.00",
  "transaction": {
    "id": "445595672279437",
    "amount": "39.00",
    "date": "2023-04-06",
    "card": {
      "number": "434257******9716",
      "brand": "Visa"
    },
    "reason": null
  },
  "date": {
    "posted": "2023-04-06",
    "loaded": "2023-04-12",
    "lastLoaded": "2023-04-12",
    "disputed": "2023-04-13 17:44:59",
    "receivedDate": "2023-04-11",
    "lastActionDate": "2023-05-07"
  },
  "reason": {
    "code": "10.4",
    "description": "Fraud Card Absent Environment"
  },
  "fraud": "Yes",
  "attention": "Yes",
  "cases": [
    {
      "id": 6233665,
      "type": "Chargeback",
      "number": 2023102015720,
      "description": "Visa Allocation case loaded into the system",
      "reason": {
        "code": "10.4",
        "description": "Fraud Card Absent Environment"
      },
      "date": {
        "loaded": "2023-04-12",
        "disputed": null,
        "receivedDate": "2023-04-11",
        "lastActionDate": "2023-05-07"
      },
      "fraud": "Yes",
      "attention": "Yes",
      "status": "Lost",
      "attachments": []
    }
  ],
  "status": "Lost"
}
```

---

## Statements

### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/statements/<dbaId>`

**Response: List** (Status N/A)

```
{
            "id": "122",
            "url": "https://dashboard.maverickpayments.com/api/reporting/statement/122",
            "date": "2020-02-28"
        },
        {
            "id": "142",
            "url": "https://dashboard.maverickpayments.com/api/reporting/statement/142",
            "date": "2020-01-31"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/statements/14?page=1"
        },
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

### GET Download

`GET https://dashboard.maverickpayments.com/api/reporting/statement/<statementId>`

To download a specific statement, use its corresponding `id`. All the statements are in pdf format.

**Response: Download** (Status 200)

---

## Reserve

You can use this endpoint to view reserve activity for a specific `dba.id`

Reserve Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Reserve id | Integer | No | No | Yes |
| type | Reserve amount activity type Debit or Credit | ENUM | No | No | Yes |
| amount | The amount that is either credited or debited to the reserve. | Number | No | No | Yes |
| reserve | Current accumulated reserve amount | Number | No | No | Yes |
| description | Reserve funding activity type | ENUM | No | No | Yes |
| date | Datetime of reserve activity | Datetime | No | No | Yes |
#### Reserve Descriptions
Below you can find all the reserve descriptions that we return

| Status | Description |
| --- | --- |
| Calculated Reserve | An amount has been withheld and added to the reserve |
| Calculated Release | An amount has been released from the reserve |
| One Time Reserve | One time amount has been withheld and added to the reserve |
| One Time Release | One time amount has been released from the reserve |
| Record Adjustment Reserve | One time adjustment amount has been withheld and added to the reserve (usually due to an accounting error) |
| Record Adjustment Release | One time adjustment amount has been released from the reserve (usually due to an accounting error) |
| Transfer Funds on Reserve | An amount has been transferred to the reserve. This is usually done when a merchant begins with a fixed reserve |

### GET List

`GET https://dashboard.maverickpayments.com/api/reporting/reserve/<dbaId>`

**Response: List** (Status N/A)

```
{
    "items": [
        {
            "id": "1700",
            "type": "Credit",
            "amount": "293.65",
            "reserve": "89908.71",
            "description": "Calculated Reserve",
            "date": "2018-06-06 20:22:22"
        },
        {
            "id": "1673",
            "type": "Credit",
            "amount": "313.62",
            "reserve": "89615.06",
            "description": "Calculated Reserve",
            "date": "2018-06-05 20:24:00"
        },
        {
            "id": "1647",
            "type": "Credit",
            "amount": "243.70",
            "reserve": "89301.44",
            "description": "Calculated Reserve",
            "date": "2018-06-04 20:27:21"
        },
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/reserve/1?page=1"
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

## Fraud Report

At the end of each month, we create a customized and highly detailed fraud report for each merchant. To download it use the following endpoint by providing the `dbaId` and `date` for the desired fraud report pdf.

### GET Generate

`GET https://dashboard.maverickpayments.com/api/reporting/fraud/<dbaId>/<year-month>`

**Response: Generate** (Status 200)

---

## Visa Verifi

**PRODUCT SUMMARY**

Once a Merchant obtains a merchant account (MID) through us and is registered through us on Verifi*, they can leverage this API to access Order Insight and Notification services to drive dispute prevention. This guide includes details needed to integrate with us and to leverage Verifi services. There are two ways you can integrate with us and utilize Visa Verifi’s services.

- Directly utilizing our Payment Gateway services

- Using an external third-party Payment service.

**please contact us if wanting to register as a merchant for Verifi services*

**PRODUCT OVERVIEW**

**Order Insight** provides Issuers and Cardholders with real-time information covering purchase details and Merchant information to enrich the Cardholder experience, eliminate billing confusion, and prevent friendly fraud. A single integration allows data to be shared and used for three distinct purposes – Cardholder digital experience, Call Center Experience, and pre-dispute Compelling Evidence fraud dispute deflection.

**Compelling Evidence** introduces new rules that help merchants combat first-party misuse (friendly fraud) by weighting a cardholder’s non-fraud prior transactions with the merchant as evidence of likely legitimacy of the disputed transaction. If a clear link between the merchant and the cardholder can be identified, the issuing bank is much more likely to rule the dispute in favor of the business; however, submitting evidence does not *guarantee* an auto-win as issuing banks still have discretion as to whether a dispute is ruled in favor of a merchant.

Visa’s qualifying criteria to demonstrate the link is as follows:

For all disputes with Visa reason code 10.4, merchants can increase their odds of winning by providing two prior transactions with the same cardholder where:

- No fraud activity has been reported

- The same payment credential was used

- Processing occurred more than 119 calendar days and fewer than 366 calendar days prior to the disputed transaction processing date

Merchants must provide:

- Product descriptions for the disputed charge and the two chosen transactions - reference product object table below.

- The device ID, device fingerprint or the IP address of the customer

- Proof that one or more of the following match across both non-fraud transactions and the disputed transaction:

Customer email

- Delivery address

- Device ID / device fingerprint

- IP address

Our systems will detect and prefill other required information and will upon receiving qualifying dispute query for previous transactions that meet the required criteria.

To increase chances of qualifying, update your integration to share information included in the following sections for the Verifi API.

### Submiting External Transactions

If you are not utilizing our payment gateway services and still wish to participate in the Visa Verifi program you can do so by sending us all of your transactions and the corresponding necessary information. To do so you can utilize this endpoint and leverage our systems to do the rest automatically. The transactions that you submit will become available for lookup through the Visa Verifi program.

#### POST Submit

`POST https://dashboard.maverickpayments.com/api/visa-verifi/<merchantAccountId>/transaction`

| Fields | Description | Type | Filterable | Required |
| --- | --- | --- | --- | --- |
| terminalId | ID of the terminal for which you're submitting external transaction | Integer | No | Yes |
| transactionId | Unique ID of the transaction in the external system | Integer | String | No |
| amount | Total Amount of the transaction | Decimal | No | Yes |
| date | Date of the transaction | Datetime | No | Yes |
| cardBin | The first six digits of the card used in the transaction | Integer | No | Yes |
| cardNumber | The last four digits of the card used in the transaction | Integer | No | Yes |
| cardExpDate | Card Expiration Date | Date | No | Yes |
| authCode | Transaction Auth Code | String | No | No |
| arn | Transaction ARN Number | String | No | No |
| ip | IP Address from which the transaction was made | String | No | Yes |
| order | Object with order information | Object | No | Yes |
| order.orderNumber | Number of order. If N/A you can provide the invoice number | String | Integer | No |
| order.invoice | Invoice Number | String | Integer | No |
| order.taxAmount | Total Amount of taxes for the order | Decimal | No | No |
| order.products | List of purchased products | [Object] | No | Yes |
| order.taxses | List of taxses | [Object] | No | Yes |
| order.billing | Information for customer billing | [Object] | No | Yes |
| order.shipping | Information for order shipping | [Object] | No | Yes |
| cardholder | Information for the cardholder | Object | No | Yes |
| cardholder.name | Cardholder Name | String | No | Yes |
| cardholder.country | Cardholder Country | String | No | Yes |
| cardholder.city | Cardholder city | String | No | Yes |
| cardholder.state | Cardholder state | String | No | No |
| cardholder.street | Cardholder street | String | No | Yes |
| cardholder.zip | Cardholder zip | String | Number | No |
| contact | Cardholder Contact | Object | No | Yes |
| contact.name | Contact Name | String | No | Yes |
| contact.phone | Contact Phone | String | No | Yes |
| contact.email | Contact Valid Email Address | String | No | Yes |
##### Product Object
This is the structure of each product object. When submitting the external transaction please provide a list of these objects inside `order.products` field.

| Fields | Description | Type | Filterable | Required |
| --- | --- | --- | --- | --- |
| name | Name of the purchased product | String | No | Yes |
| price | Price of а single product | Decimal | No | Yes |
| quantity | Quantity of purchased products | Integer | No | Yes |
###### Example Product Object
{
    "name": "Hosting",
    "price": "24.00",
    "quantity": "1.00",
}

##### Tax Object
This is the structure of each tax object. When submitting the external transaction please provide a list of these objects inside `order.taxses` field.

| Fields | Description | Type | Filterable | Required |
| --- | --- | --- | --- | --- |
| type | Type of tax | String | No | Yes |
| amount | Tax amount | Decimal | No | Yes |
| rate | Tax rate | Integer | No | Yes |
| category | Tax category | String | No | Yes |
###### Example Tax Object
{
    "type": "VAT",
    "amount": "2.40",
    "rate": "10.00",
    "category": "VAT"
}

##### Billing Object
This is the structure of the billing object. It provides data about the billed person. When submitting the external transaction please provide it under `order.billing` field.

| Fields | Description | Type | Filterable | Required |
| --- | --- | --- | --- | --- |
| name | Name of the billed person | String | No | Yes |
| country | Country | String | No | Yes |
| state | State | String | No | No |
| city | City | String | No | Yes |
| street | Street | String | No | Yes |
| zip | Zip | String | Number | No |
###### Example Billing Object
{
    "name": "Craig  Dewayne",
    "country": "United States",
    "state": "Arkansas",
    "city": "Pea Ridge",
    "street": "1302 Spruce St",
    "zip": "72751"
}

##### Shipping Object
This is the structure of the Shipping object. It provides data about the order shipping. When submitting the external transaction please provide it under `order.shipping` field.

| Fields | Description | Type | Filterable | Required |
| --- | --- | --- | --- | --- |
| fromZip | Shipping from zip | String | Number | No |
| toAddress | Delivery address information | String | No | Yes |
| toCity | Delivery city information | String | No | No |
| toZip | Shipping to zip | String | Number | No |
| toCountry | Shipping Country | String | No | Yes |
###### Example Shipping Object
{
    "toCountry": "United States",
    "toCity": "Pea Ridge",
    "toAddress": "1302 Spruce St",
    "toZip": "72751",
    "fromZip": "31151"
}

---

### GET List

`GET https://dashboard.maverickpayments.com/api/visa-verifi/<mercantAccountId>/order-insights`

You can utilize this endpoint to list all Visa Verifi requests either as OrderInsight or Compelling evidence

List all requests from Visa Verifi for a specific merchant's account for a specific period.

**Response Object**

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | ID | Integer | No | No | Yes |
| insightId | Insight ID in Visa System | Integer | No | No | Yes |
| source | Source of the request: OI=orderInsight, CI=compelling evidence | String | Yes | No | Yes |
| cardBin | The first 6 digits of the Card | Integer | No | No | Yes |
| cardLast4 | The last 4 digits of the Card | Integer | No | No | Yes |
| paymentType | Card Brand | String | No | No | Yes |
| transactionDate | TransactionDate according to VISA | Date | No | No | Yes |
| transactionAmount | Transaction amount | Decimal | No | No | Yes |
| acquirerBin | Visa-assigned Bank Identification Number | Integer | No | No | Yes |
| cardAcceptorId | Card Acceptor ID | Integer | No | No | Yes |
| linkedInsightId | Insight ID related to the current one | Integer | No | No | Yes |
| createdOn | The date on which the order insight was made | Date | No | No | Yes |
| transactionId | Internal ID of the transaction to which the order insight was matched | Integer | No | No | Yes |
| vNumber | vNumber of the terminal on which the transaction was made | String | No | No | Yes |
| cardHolder.name | Cardholder Name | String | No | No | Yes |
| cardHolder.country | Cardholder country | String | No | No | Yes |
| cardHolder.state | Cardholder state | String | No | No | Yes |
| cardHolder.city | Cardholder city | String | No | No | Yes |
| cardHolder.street | Cardholder street | String | No | No | Yes |
| cardHolder.zip | Cardholder zip | String | No | No | Yes |
| order.identificator | Order identificator | String | No | No | Yes |
| order.tax | Order Tax Amount | Decimal | No | No | Yes |
| order.discount | Order discount | Decimal | No | No | Yes |
| order.vat | Order VAT Amount | Decimal | No | No | Yes |
| order.invoice | Invoice number related to the order | String | No | No | Yes |
| order.products | List of products | Object | No | No | Yes |
| order.shipping.fromZip | Shipping from zip | String | No | No | Yes |
| order.shipping.toZip | Shipping to zip | String | No | No | Yes |
| order.shipping.toCountry | Shipping Country | String | No | No | Yes |
| order.shipping.cost | Shipping cost | Decimal | No | No | Yes |
| order.shipping.dutyCost | Shipping duty cost | Decimal | No | No | Yes |
| order.taxses.*.type | Type of tax | String | No | No | Yes |
| order.taxses.*.amount | Amount of tax | Decimal | No | No | Yes |
| order.taxses.*.rate | Tax rate | Decimal | No | No | Yes |
| order.taxses.*.category | Tax category | String | No | No | Yes |
| order.taxses.*.category | Tax category | String | No | No | Yes |
| order.billing.name | Billing name | String | No | No | Yes |
| order.billing.country | Billing country | String | No | No | Yes |
| order.billing.state | Billing State | String | No | No | Yes |
| order.billing.city | Billing City | String | No | No | Yes |
| order.billing.street | Billing street | String | No | No | Yes |
| order.billing.zip | Billing zip | String | No | No | Yes |
| notificationStatus | Status of request | String | No | No | Yes |
| notificationCaseType | FRAUD_NOTICE DISPUTE_NOTICE EXCEPTION_NOTICE CE_NOTICE DISPUTE | ENUM | No | No | Yes |
| caseStatus | OPEN PENDING CLOSED | ENUM | No | No | Yes |

**Response: List** (Status N/A)

```
{
    "items": [
        {
            "id": 8,
            "insightId": "efdc350e-5dcf-43ae-b925-5c076b558#19",
            "source": "OI",
            "cardBin": 453922,
            "cardLast4": "4489",
            "paymentType": "VISA",
            "transactionDate": "2023-08-23 11:28:22",
            "transactionAmount": "132.00",
            "acquirerBin": "412412",
            "cardAcceptorId": "3688383191",
            "linkedInsightId": null,
            "createdOn": "2023-09-04 09:13:33",
            "transactionId": 19,
            "order": {
                "id": 1,
                "identificator": "35616853",
                "tax": "6.00",
                "discount": null,
                "date": "2023-08-22",
                "vat": null,
                "invoice": "20230822-1",
                "summaryCommodityCode": null,
                "description": null,
                "products": [
                  {
                    "identifier": null,
                    "name": "Product Name",
                    "price": "120.00",
                    "quantity": "1.00",
                    "measurementUnit": "PR",
                    "commodityCode": null
                  }
                ],
                "shipping": [
                  {
                    "fromZip": "86334",
                    "toZip": "85614",
                    "toCountry": null,
                    "cost": "5.00",
                    "dutyCost": "1.00"
                  }
                ],
                "taxses": [
                  {
                    "type": "Service",
                    "amount": "6.00",
                    "rate": "5.00",
                    "category": "Service"
                  }
                ],
                "billing": {
                  "name": "Johny Richard",
                  "country": "United States",
                  "state": "Arizona",
                  "city": "Green Valley",
                  "street": "2322 E Mayview Dr",
                  "zip": "85614"
                }
            },
            "cardholder": {
                "name": "Johny Richard",
                "country": "United States",
                "state": "Arizona",
                "city": "Green Valley",
                "street": "2322 E Mayview Dr",
                "zip": "85614"
            },
            "vNumber": "V884230",
            "notificationStatus": null
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/visa-verifi/order-insights/2?page=1"
        },
        "first": {
            "href": "https://dashboard.maverickpayments.com/api/visa-verifi/order-insights/2?page=1"
        },
        "last": {
            "href": " https://dashboard.maverickpayments.com/api/visa-verifi/order-insights/2?page=1"
        }
    },
    "_meta": {
        "totalCount": 7,
        "pageCount": 1,
        "currentPage": 1,
        "perPage": 10
    }
}
```

---

## Other Reports

Based on the reports that are available to you, you can utilize this endpoint to export data-intensive reports from our system.

> 
**IMPORTANT** Reports are executed in background mode and you need to check the status of each report utilizing or Status Reports endpoint.  

**Reporting Object**

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| name | Unique Name of the report | String | No | Yes | No |
| params | Report parameters | Object | No | Yes | No |
| params.format | File format of the report. Example: csv, xlsx | ENUM | No | Yes | No |
| params.xxx | Other report parameters | String | No | No | No |

### GET Request a Report

`GET https://dashboard.maverickpayments.com/api/reporting/request`

```
{
    "name": "ResidualExport",
    "params": {
        "format": "csv",
        "date": "2022-02",
        "isPublished": "Yes",
        "isHeld": "No",
        "dbaId": 1,
    }

```

**Response: Request a Report** (Status 200)

```json
{
  "id": 1
}
```

---

### GET Check Status

`GET https://dashboard.maverickpayments.com/api/reporting/status/<reportId>`

Use this endpoint to check the status of a specific requested report.

**Response: Check Status** (Status N/A)

```json
{
  "status": "Done",
  "message": "Your report is ready to be downloaded."
}
```

---

### GET Download

`GET https://dashboard.maverickpayments.com/api/reporting/download/<reportId>`

After checking the status of a requested report and when it is ready to be downloaded, you can utilize this endpoint.

**Response: Download** (Status 200)

---

