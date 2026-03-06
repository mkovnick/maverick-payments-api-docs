# Platforms

API endpoints for platform integrators and resellers.

## Sandbox

### GET Sandbox Dashboard

`GET https://sandbox-dashboard.maverickpayments.com/<path>`

For testing purposes, please use our sandbox endpoint.

---

## Onboarding

For platforms, such as resellers which generally include ISO and ISV partners, this enables the ability to systematically onboard merchants via our API. This enables platforms to better manage the interface and experience for boarding their merchants to our system.

### Boarding Applications

This endpoint provides an interface for working with Boarding Applications. Each application belongs to a pre-created campaign. A campaign controls several aspects of a Boarding Application, such as pricing fees, the type of processing and several other parameters.

The overall boarding process is as follows:

- Create a Boarding Application and get the Boarding Application `id`

- Update the Boarding Application data using the `id`

Update Principal using the `principals.id`

- Add Principals or Mass Update/Insert Principals if needed

- Update the Processing/ACH section

- Upload necessary documents and assign them to the Boarding Application

- Update Fee where necessary

- Request **eSign** or use **AutoSign** functionality to get needed signatures from principals.

- Update application `status` to `Underwriting` or use **AutoUnderwriting** functionality

- Check application `status` for changes.

[Expand Flow Chart](https://content.pstmn.io/3d2a7a10-4aa9-4fbe-9ec6-3293c2d01ac1/R3JvdXAgNDMgKDEpLnBuZw==)

> Keep in mind that after creating an application you can get the `url` and send it for merchant completion. The link will initiate a web interface which allows the Boarding Application to be completed by the merchant online.

Application Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the Boarding Application | Integer | Yes | No | Yes |
| processingMethod | Acquiring, ACH, All | ENUM | Yes | Yes | Yes |
| campaign | Object | Object | No | Yes | Yes |
| campaign.id | Unique ID of the Campaign to which the Boarding Application is assigned | Integer | Yes | Yes | Yes |
| company | Object | Object | No | Yes | Yes |
| company.name | Corporate / Legal Name | String | Yes | Yes | No |
| company.type | Individual, Partnership, Corporation, Government, LLC, Non-Profit, Publicly-Traded | ENUM | No | Yes | No |
| company.stockSymbol | If the company.type is of type Publicly-Traded the stock symbol is required | String | No | Conditional | No |
| company.federalTaxId | Federal Tax ID/EIN | Integer | No | Yes | No |
| company.address | Object | Object | No | Yes | No |
| company.address.street | Street address | String | No | Yes | No |
| company.address.city | City | String | No | Yes | No |
| company.address.zip | Zip code | String | No | Yes | No |
| company.address.state | Object | Object | No | Yes | No |
| company.address.state.id | State ID | Integer | No | Yes | No |
| company.address.country | Object | Object | No | Yes | No |
| company.address.country.id | Country ID | Integer | No | Yes | No |
| company.founded | The date when the business was founded | Date | No | Yes | No |
| dba | Object | Object | No | Yes | No |
| dba.sameAsCompany | Set as Yes if DBA information is the same as legal/corporate else No | ENUM | No | Yes | No |
| dba.name | DBA Name | String | Yes | Conditional | No |
| dba.address | Object | Object | No | Conditional | No |
| dba.address.street | Street address | String | No | Conditional | No |
| dba.address.city | City | String | No | Conditional | No |
| dba.address.zip | Zip code | String | No | Conditional | No |
| dba.address.state | Object | Object | No | Conditional | No |
| dba.address.state.id | State ID | Integer | No | Conditional | No |
| dba.address.country | Object | Object | No | Conditional | No |
| dba.address.country.id | Country ID | Integer | No | Conditional | No |
| website | Business website | String | No | No | No |
| serviceDescription | Describe your products and services | String | No | Yes | No |
| mailingAddress | dba, legal (Preference where to receive mail) | ENUM | No | Yes | No |
| businessLocation | Object | Object | No | Yes | No |
| businessLocation.buildingType | Shopping Center, Office Building, Industrial Building, Residence | ENUM | No | Yes | No |
| businessLocation.numberOfLocations | Number of business locations | Integer | No | No | No |
| businessLocation.buildingOwnership | Owns, Rents | ENUM | No | Yes | No |
| businessLocation.areaZoned | Commercial, Industrial, Residential | ENUM | No | Yes | No |
| businessLocation.squareFootage | 0-500,501-2500,2501-5000,5001-10000,10000+ | ENUM | No | Yes | No |
| customerServiceContact | Object | Object | No | No | No |
| customerServiceContact.phone | Customer service phone number | String | No | Yes | No |
| customerServiceContact.email | Customer service email | String | No | No | No |
| corporateContact | Object | Object | No | No | No |
| corporateContact.phone | Corporate phone number | String | No | No | No |
| corporateContact.fax | Corporate fax number | String | No | No | No |
| corporateContact.email | Corporate email | String | No | No | No |
| bankruptcy | Object | Object | No | Yes | No |
| bankruptcy.hasBankruptcy | Business Bankruptcy, Personal Bankruptcy, Never | ENUM | No | Yes | No |
| bankruptcy.description | If applicable, explain bankruptcy reason | String | No | Conditional | No |
| principals | Array of Objects | Object | No | Yes | No |
| principals.id | Unique ID of principal | Integer | Yes | No | Yes |
| principals.title | CEO, CFO, Chairman, Co-owner, Controller, Director, General Manager, Office Manager, Owner, Partner, President, Treasurer, Vice President, COO | ENUM | No | Yes | No |
| principals.name | Object | Object | No | Yes | No |
| principals.name.first | First name | String | No | Yes | No |
| principals.name.last | Last name | String | No | Yes | No |
| principals.dayOfBirth | Date of Birth | Date | No | No | No |
| principals.ssn | Social Security Number | String | No | Yes | No |
| principals.driverLicense | Object | Object | No | Yes | No |
| principals.driverLicense.number | Driver's License Number | String | No | Yes | No |
| principals.driverLicense.expiration | Driver's License Expiration Date | Date | No | Yes | No |
| principals.driverLicense.state | Object | Object | No | Yes | No |
| principals.driverLicense.state.id | The ID of the Driver's License State | Integer | No | Yes | No |
| principals.address | Object | Object | No | Yes | No |
| principals.address.street | Street address | String | No | Yes | No |
| principals.address.city | City | String | No | Yes | No |
| principals.address.zip | Zip code | String | No | Yes | No |
| principals.address.state | Object | Object | No | Yes | No |
| principals.address.state.id | State ID | String | No | Yes | No |
| principals.address.country | Object | Object | No | Yes | No |
| principals.address.country.id | Country ID | String | No | Yes | No |
| principals.phone | Object | Object | No | Yes | No |
| principals.email | Country ID | String | No | Yes | No |
| principals.ownershipPercentage | Percentage of ownership | Integer | No | Yes | No |
| principals.isManagement | Yes, No (If this is the individual you want to list as a Management) | ENUM | No | Yes | No |
| principals.isSigner | Yes, No (If this is the individual you want to list as a Signer) | ENUM | No | Yes | No |
| principals.isPersonalGuarantee | Yes, No (If this is the individual you want to list as a Guarantee) | ENUM | No | Yes | No |
| processing | Object | Object | No | Yes | No |
| processing.bank | Object (Business bank account information where funds are to be deposited) | Object | No | Yes | No |
| processing.bank.accountNumber | Bank Account Number | Integer | No | Yes | No |
| processing.bank.routingNumber | Bank Routing Number | Integer | No | Yes | No |
| processing.banks | Bank Details | Object | No | No | Yes |
| processing.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| processing.banks.type | The Bank Account type All Debits Deposits | ENUM | No | No | Yes |
| processing.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| processing.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| processing.volumes | Object | Object | No | Yes | No |
| processing.volumes.monthlyTransactionAmount | Monthly Volume | Integer | No | Yes | No |
| processing.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | Yes | No |
| processing.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | Yes | No |
| processing.sales | Object | Object | No | Yes | No |
| processing.sales.swiped | Percentage of card-present transactions | Integer | No | Yes | No |
| processing.sales.mail | Percentage of mail/phone card not present transactions | Integer | No | Yes | No |
| processing.sales.internet | Percentage of internet/eCommerce card not present transactions | Integer | No | Yes | No |
| processing.alreadyProcessing | Object | String | No | Yes | No |
| processing.alreadyProcessing.isProcessing | Yes, No (If this business currently accept credit/debit cards) | ENUM | No | Yes | No |
| processing.alreadyProcessing.processor | If applicable who is the current processor | String | No | Conditional | No |
| processing.terminated | Object | Object | No | Yes | No |
| processing.terminated.isTerminated | Yes, No (If business or any principal has ever been terminated from accepting bank cards) | ENUM | No | Yes | No |
| processing.terminated.description | If applicable Explain Terminated Reason | String | No | Conditional | No |
| processing.customers | Object | Object | No | Conditional | No |
| processing.customers.type | Object | Object | No | Conditional | No |
| processing.customers.type.individual | Percentage of sales to individual customers | Integer | No | Conditional | No |
| processing.customers.type.business | Percentage of sales to business customers | Integer | No | Conditional | No |
| processing.customers.type.government | Percentage of sales to government customers | Integer | No | Conditional | No |
| processing.customers.location | Object | Object | No | Conditional | No |
| processing.customers.location.local | Percentage of local sales | Integer | No | Conditional | No |
| processing.customers.location.national | Percentage of national sales | Integer | No | Conditional | No |
| processing.customers.location.international | Percentage of international sales | Integer | No | Conditional | No |
| processing.fulfillmentPolicy | Object | Object | No | Conditional | No |
| processing.fulfillmentPolicy.fulfillment | 24-hours,2-days,3-10-days,11-30-days,31-90-days,90-plus-days,other | ENUM | No | Conditional | No |
| processing.fulfillmentPolicy.fulfillmentOther | If your fulfillment policy is not listed above explain it briefly here | String | No | Conditional | No |
| processing.fulfillmentPolicy.delivery | 24-hours, 2-5-days, 6-10-days, 11-plus-days, other | ENUM | No | Conditional | No |
| processing.fulfillmentPolicy.deliveryOther | If your delivery policy is not listed above explain it briefly here | String | No | Conditional | No |
| processing.recurringPayments | Object | Object | Yes | Conditional | No |
| processing.recurringPayments.hasRecurring | Yes, No | ENUM | Yes | Conditional | Yes |
| processing.recurringPayments.description | Explain if offered any subscriptions, memberships, recurring plans etc. | String | No | Conditional | No |
| processing.intendedUsage | Object (Which payments would you like to accept?) | String | No | Yes | No |
| processing.intendedUsage.creditCards | Yes, No | ENUM | No | Yes | No |
| processing.intendedUsage.pinDebit | Yes, No | ENUM | No | Yes | No |
| processing.intendedUsage.ebt | Yes, No | ENUM | No | Yes | No |
| processing.intendedUsage.fns | EBT - EBT FNS Number | String | No | Conditional | No |
| processing.intendedUsage.notes | Intended usage notes | String | No | No | No |
| processing.seasonalBusiness | Object | Object | No | No | No |
| processing.seasonalBusiness.isSeasonal | Yes, No (Is business seasonal?) | ENUM | No | No | No |
| processing.seasonalBusiness.months | Jan, Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec | ENUM | No | No | No |
| processing.inventory | Object (Where is inventory maintained) | Object | No | No | No |
| processing.inventory.onSite | Yes, No (Inventory maintained On-Site) | ENUM | No | Yes | No |
| processing.inventory.offSite | Yes, No (Inventory maintained Off-Site, Warehouse) | ENUM | No | Yes | No |
| processing.inventory.offSiteAddress | If inventory is maintained off-site provide the address | String | No | Conditional | No |
| processing.inventory.thirdParty | Yes, No (If you are using 3rd Party Fulfillment Center) | ENUM | No | Yes | No |
| processing.inventory.serviceOnly | Yes, No (Service only business, no product sold) | ENUM | No | Yes | No |
| processing.retailLocation | Confirm Physical Address of retail location | String | No | Conditional | No |
| processing.externalFulfillment | Yes, No (If there are any other external companies involved in fulfillment) | String | No | No | No |
| processing.customerCharged | time-offer-order, upon-shipment (When is the customer charged) | String | No | No | No |
| processing.equipmentUsed | List equipment and/or software used to process cards (point-of-sale, terminal, payment gateway, etc.) | String | No | Yes | No |
| processing.advertise | How do you advertise (internet, magazines, tv, etc.) | String | No | Conditional | No |
| processing.refundPolicy | Describe your refund and return policy | String | No | Yes | No |
| ach | Object | String | No | Yes | No |
| ach.bank | Object (Business bank account information where funds are to be deposited) | Object | No | Yes | No |
| ach.bank.accountNumber | Bank Account Number | Integer | No | Yes | No |
| ach.bank.routingNumber | Bank Routing Number | Integer | No | Yes | No |
| ach.banks | Bank Details | Object | No | No | Yes |
| ach.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| ach.banks.type | The Bank Account type All Debits Credits Billing | ENUM | No | No | Yes |
| ach.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| ach.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| ach.volumes | Object | Object | No | Yes | No |
| ach.volumes.monthlyTransactions | Number Of Monthly Transactions | Integer | No | Yes | Yes |
| ach.volumes.monthlyTransactionAmount | Monthly Volume | Integer | No | Yes | No |
| ach.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | Yes | No |
| ach.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | Yes | No |
| ach.volumes.monthlyReturn | Monthly Return | Integer | No | Yes | No |
| ach.alreadyProcessing | Object | String | No | Yes | No |
| ach.alreadyProcessing.isProcessing | Yes, No (If this business currently processes ACH payments) | ENUM | No | Yes | No |
| ach.alreadyProcessing.isProcessing.processor | If applicable who is the current processor | String | No | Conditional | No |
| ach.terminated | Object | Object | No | Yes | No |
| ach.terminated.isTerminated | Yes, No (If business or any principal has ever been terminated from accepting bank cards) | ENUM | No | Yes | No |
| ach.terminated.description | If applicable Explain Terminated Reason | String | No | Conditional | No |
| ach.customers | Object | Object | No | Conditional | No |
| ach.customers.type | Object | Object | No | Conditional | No |
| ach.customers.type.individual | Percentage of sales to individual customers | Integer | No | Conditional | No |
| ach.customers.type.business | Percentage of sales to business customers | Integer | No | Conditional | No |
| ach.customers.type.government | Percentage of sales to government customers | Integer | No | Conditional | No |
| ach.customers.location | Object | Object | No | Conditional | No |
| ach.customers.location.local | Percentage of local sales | Integer | No | Conditional | No |
| ach.customers.location.national | Percentage of national sales | Integer | No | Conditional | No |
| ach.customers.location.international | Percentage of international sales | Integer | No | Conditional | No |
| ach.fulfillmentPolicy | Object | Object | No | Conditional | No |
| ach.fulfillmentPolicy.delivery | 24-hours, 2-days, 3-10-days, 11-30-days, 31-90-days, 90-plus-days | ENUM | No | Conditional | No |
| ach.recurringPayments | Object | Object | Yes | Conditional | No |
| ach.recurringPayments.hasRecurring | Yes, No (Do you charge any sort of recurring fees for ongoing) | ENUM | Yes | Conditional | Yes |
| ach.recurringPayments.description | Explain if offered any subscriptions, memberships, recurring plans/fees etc. | String | No | Conditional | No |
| ach.issueCredits | Object | Object | Yes | Conditional | No |
| ach.issueCredits.hasissueCredit | Yes, No (Will you need to issue credits) | ENUM | Yes | Conditional | Yes |
| ach.issueCredits.description | Provide details if you need to issue credits | String | No | Conditional | No |
| ach.secCodes | Object | Object | Yes | Conditional | No |
| ach.secCodes.ccd | Percentage of CCD ACH transactions | Integer | No | Yes | No |
| ach.secCodes.ppd | Percentage of PPD ACH transactions | Integer | No | Yes | No |
| ach.secCodes.tel | Percentage of TEL ACH transactions | Integer | No | Yes | No |
| ach.secCodes.web | Percentage of WEB ACH transactions | Integer | No | Yes | No |
| ach.customerCharged | time-offer-order, upon-shipment (When is the customer charged) | ENUM | No | No | No |
| ach.refundPolicy | Describe your refund and return policy | String | No | Yes | No |
| documents | Array of attachment ID's | Array | No | Yes | No |
| agent | Object | String | No | Yes | No |
| agent.id | Unique id of the agent to whom the Boarding Application is assigned | Integer | Yes | Yes | Yes |
| signature | Object | Object | No | Yes | No |
| signature.status | Unsigned, Partially Signed, Signed, Rejected | ENUM | Yes | No | Yes |
| signature.via | eSign, DocuSign, PrintedPDF (How was the application signed) | ENUM | No | No | Yes |
| status | New, Pending, Underwriting, Approved, Declined, Cancelled | ENUM | Yes | Yes | No |
| updatedOn | Date and Time of last update on the Boarding Application | Datetime | Yes | No | Yes |
| createdOn | Date and Time when the Boarding Application was created | Datetime | Yes | No | Yes |

#### Campaigns

A Boarding Application always starts by choosing a campaign and `processingMethod`. We have two main types of campaigns `Standard` or `Other`.

A standard campaign is a pre-fixed system campaign with standard pricing fees (Interchange or 3 Tier). Other is used for all the other types of campaigns where we do special conditions, pricing fees etc. The `processingMethod` determines the method of processing that a merchants wants to apply for.

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the campaign | Integer | Yes | No | Yes |
| name | Name of the campaign | String | Yes | No | Yes |
| type | Standard or Other | ENUM | Yes | No | Yes |
| processingMethod | Acquiring, ACH or All | ENUM | Yes | No | Yes |
| createdOn | Date and Time of creation | DateTime | Yes | No | Yes |

##### GET List

`GET https://dashboard.maverickpayments.com/api/boarding-application/campaigns`

Use this endpoint to list all Campaigns

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": "2",
      "name": "3 Tier",
      "type": "Standard",
      "processingMethod": "All",
      "createdOn": "2019-02-05 19:27:49"
    },
    {
      "id": "1",
      "name": "Interchange Plus",
      "type": "Standard",
      "processingMethod": "Acquiring",
      "createdOn": "2019-02-05 19:27:49"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/campaigns?page=1"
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

#### Equipment

You can utilize this endpoint to perform several operations in the Equipment section of the Boarding Application

Equipment Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| equipment | Equipment Info | Object | No | No | No |
| equipment.used | Equipment Used Object | Object | No | No | No |
| equipment.used.value | Equipment Used Value | String | No | No | No |
| equipment.used.locked | Equipment Used Locked Flag Yes or No | Enum | No | No | No |
| equipment.note | Equipment Note Object | Object | No | No | No |
| equipment.note.value | Equipment Note Value | String | No | No | No |
| equipment.note.locked | Equipment Note Locked Flag Yes or No | Enum | No | No | No |
| equipment.providedBy | Equipment Provided By Object | Object | No | No | No |
| equipment.providedBy.value | ISO,Deployment Center or Reprogram | String | No | No | No |
| equipment.providedBy.locked | Equipment Provided By Locked Flag Yes or No | Enum | No | No | No |
| varRequired | Var Required Object | Object | No | No | No |
| varRequired.value | Var Required Value Yes or No | Enum | No | No | No |
| varRequired.locked | Var Required Locked Flag Yes or No | Enum | No | No | No |
| discountPeriod | Discount Period Object | Object | No | No | No |
| discountPeriod.value | Discount Period Value Daily or Monthly | Enum | No | No | No |
| discountPeriod.locked | Discount Period Locked Flag Yes or No | Enum | No | No | No |
| fundingPeriod | Funding Period Object | Object | No | No | No |
| fundingPeriod.value | Funding Period Value TwoBusinessDays, NextDay, SameDay | Enum | No | No | No |
| fundingPeriod.locked | Funding Period Locked Flag Yes or No | Enum | No | No | No |
| type | Type Object | Object | No | No | No |
| type.value | Type Value NoHardware or PhysicalHardware | Enum | No | No | No |
| type.locked | Type Locked Flag Yes or No | Enum | No | No | No |
| emv | Emv Object | Object | No | No | No |
| emv.value | Emv Value Yes or No | Enum | No | No | No |
| emv.locked | Emv Locked Flag Yes or No | Enum | No | No | No |
| mobileTerminal | Mobile Terminal Object | Object | No | No | No |
| mobileTerminal.value | Mobile Terminal Value Yes or No | Enum | No | No | No |
| mobileTerminal.locked | Mobile Terminal Locked Flag Yes or No | Enum | No | No | No |
| externalPinPad | External Pin Pad Object | Object | No | No | No |
| externalPinPad.value | External Pin Pad Value Yes or No | Enum | No | No | No |
| externalPinPad.locked | External Pin Pad Locked Flag Yes or No | Enum | No | No | No |
| contactless | Contactless Object | Object | No | No | No |
| contactless.value | Contactless Value Yes or No | Enum | No | No | No |
| contactless.locked | Contactless Locked Flag Yes or No | Enum | No | No | No |
| existingTID | Existing TID Object | Object | No | No | No |
| existingTID.value | Existing TID Value Yes or No | Enum | No | No | No |
| existingTID.locked | Existing TID Locked Flag Yes or No | Enum | No | No | No |
| existingTID.terminals | Existing TID Boarding Application Terminals Object | Object | No | No | No |
| serialNumberSettings | Serial Number Settings Object | Object | No | No | No |
| serialNumberSettings.value | Serial Number Settings Value | String | No | No | No |
| serialNumberSettings.locked | Serial Number Settings Locked Flag Yes or No | Enum | No | No | No |
| pinDebitPad | Pin Debit Pad Object | Object | No | No | No |
| pinDebitPad.value | Pin Debit Pad Value Internal or External | Enum | No | No | No |
| pinDebitPad.locked | Pin Debit Pad Locked Flag Yes or No | Enum | No | No | No |
| ebtFnsNumber | EBT FNS Number | Object | No | No | No |
| ebtFnsNumber.value | EBT FNS Number Value | String | No | No | No |
| ebtFnsNumber.locked | EBT By Locked Flag Yes or No | Enum | No | No | No |
| terminal | Terminal Object | Object | No | No | No |
| terminal.paidBy | Terminal Paid By Object | Object | No | No | No |
| terminal.paidBy.value | Terminal Paid By Value ISO, Deployment Center, Merchant, NA | Enum | No | No | No |
| terminal.paidBy.locked | Terminal Paid By Locked Flag Yes or No | Enum | No | No | No |
| terminal.paidAmount | Terminal Paid Amount Object | Object | No | No | No |
| terminal.paidAmount.value | Terminal Paid Amount Value | Number | No | No | No |
| terminal.paidAmount.locked | Terminal Paid Amount Locked Flag Yes or No | Enum | No | No | No |
| terminal.shipTo | Terminal Ship To Object | Object | No | No | No |
| terminal.shipTo.value | Terminal Ship To Value ISO, Sub-Agent, Merchant | Enum | No | No | No |
| terminal.shipTo.locked | Terminal Ship To Locked Flag Yes or No | Enum | No | No | No |
| terminal.shipping | Terminal Shipping Object | Object | No | No | No |
| terminal.shipping.address | Terminal Shipping Address Object | Object | No | No | No |
| terminal.shipping.address.value | Terminal Shipping Address Value | String | No | No | No |
| terminal.shipping.address.locked | Terminal Shipping Address Locked Flag Yes or No | Enum | No | No | No |
| terminal.shipping.method | Terminal Shipping Method Object | Object | No | No | No |
| terminal.shipping.method.value | Terminal Shipping Method Value Overnight, OvernightAm, SecondDay, FedexExpressSaver | Enum | No | No | No |
| terminal.shipping.method.locked | Terminal Shipping Method Locked Flag Yes or No | Enum | No | No | No |
| terminal.communication | Terminal Communication Object | Object | No | No | No |
| terminal.communication.value | Terminal Communication Value Dial, Ethernet, Wireless | Enum | No | No | No |
| terminal.communication.locked | Terminal Communication Locked Flag Yes or No | Enum | No | No | No |
| terminal.batch | Terminal Batch Object | Object | No | No | No |
| terminal.batch.type | Terminal Batch Type Object | Object | No | No | No |
| terminal.batch.type.value | Terminal Batch Type Value Auto or Manual | Enum | No | No | No |
| terminal.batch.type.locked | Terminal Batch Type Locked Flag Yes or No | Enum | No | No | No |
| terminal.batch.period | Terminal Batch Period Object | Object | No | No | No |
| terminal.batch.period.value | Terminal Batch Period Value | Time | No | No | No |
| terminal.batch.period.locked | Terminal Batch Period Locked Flag Yes or No | Enum | No | No | No |
| terminal.header | Terminal Header Object | Object | No | No | No |
| terminal.header.value | Terminal Header Value | String | No | No | No |
| terminal.header.locked | Terminal Header Locked Flag Yes or No | Enum | No | No | No |
| terminal.footerLine | Terminal Footer Line Object | Object | No | No | No |
| terminal.footerLine.value | Terminal Footer Line Value One, Two, Three, Four | Enum | No | No | No |
| terminal.footerLine.locked | Terminal Footer Line Locked Flag Yes or No | Enum | No | No | No |
| terminal.surcharge | Terminal Surcharge Object | Object | No | No | No |
| terminal.surcharge.feeDescription | Terminal Surcharge Fee Description Object | Object | No | No | No |
| terminal.surcharge.feeDescription.value | Terminal Surcharge Fee Description Value | String | No | No | No |
| terminal.surcharge.feeDescription.locked | Terminal Surcharge Fee Description Locked Flag Yes or No | Enum | No | No | No |
| terminal.surcharge.percentage | Terminal Surcharge Percentage Object | Object | No | No | No |
| terminal.surcharge.percentage.value | Terminal Surcharge Percentage Value | Number | No | No | No |
| terminal.surcharge.percentage.locked | Terminal Surcharge Percentage Locked Flag Yes or No | Enum | No | No | No |
| terminal.surcharge.bypassOption | Terminal Surcharge Bypass Option Object | Object | No | No | No |
| terminal.surcharge.bypassOption.value | Terminal Surcharge Bypass Option Value Yes or No | Enum | No | No | No |
| terminal.surcharge.bypassOption.locked | Terminal Surcharge Bypass Option Locked Flag Yes or No | Enum | No | No | No |
| terminal.surcharge.notes | Terminal Surcharge Notes Object | Object | No | No | No |
| terminal.surcharge.notes.value | Terminal Surcharge Notes Value | String | No | No | No |
| terminal.surcharge.notes.locked | Terminal Surcharge Notes Locked Flag Yes or No | Enum | No | No | No |
| terminal.tip | Terminal Tip Object | Object | No | No | No |
| terminal.tip.line | Terminal Tip Line Object | Object | No | No | No |
| terminal.tip.line.value | Terminal Tip Line Value Yes or No | Enum | No | No | No |
| terminal.tip.line.locked | Terminal Tip Line Locked Flag Yes or No | Enum | No | No | No |
| terminal.tip.prompt | Terminal Tip Prompt Object | Object | No | No | No |
| terminal.tip.prompt.value | Terminal Tip Prompt Value Yes or No | Enum | No | No | No |
| terminal.tip.prompt.locked | Terminal Tip Prompt Locked Flag Yes or No | Enum | No | No | No |
| terminal.tip.suggestion | Terminal Tip Suggestion Object | Object | No | No | No |
| terminal.tip.suggestion.value | Terminal Tip Suggestion Value Yes or No | Enum | No | No | No |
| terminal.tip.suggestion.locked | Terminal Tip Suggestion Locked Flag Yes or No | Enum | No | No | No |
| terminal.tip.suggestion.percentages | Terminal Tip Suggestion Percentages Object | Object | No | No | No |
| terminal.tip.suggestion.percentages.value | Terminal Tip Suggestion Percentages Value | String | No | No | No |
| terminal.tip.suggestion.percentages.locked | Terminal Tip Suggestion Percentages Locked Flag Yes or No | Enum | No | No | No |
| lastEquipmentUpdated | Last Date Equipment Updated | Datetime | No | No | No |
| lastAgentReview | Last Date Reviewed By Agent | Datetime | No | No | No |

##### Terminals

When creating a boarding application we give you the ability to add existing terminals.

By utilizing this endpoint you can perform several operations with the Existing terminals section of the Boarding Application.

> 
**IMPORTANT** You can only create, update, and delete Terminals information on pre-approved
applications. 

Equipment Terminal Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| tid | TID | Integer | No | No | No |
| vnumber | V# | String | No | No | No |
| gateway | Internal or Other | ENUM | No | No | No |
| note | Note | String | No | No | No |

##### GET List

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/equipment/terminals`

List all terminals that have been added to a Boarding Application. These terminals will be sent to the merchant when the application is approved.

**Response: List** (Status 200)

```
{
    "tid": 7000,
    "vnumber": "1",
    "gateway": "Internal",
    "note": "Gateway 1"
},
{
    "tid": 7001,
    "vnumber": "2",
    "gateway": "Other",
    "note": "Gateway 2"
},
{
    "tid": 7003,
    "vnumber": "3",
    "gateway": "Internal",
    "note": "test"
}
```

---

##### GET View

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/equipment/terminal/<tid>`

View a specific Terminal in the Equipment section of the Boarding Application

**Response: View** (Status 200)

```json
{
  "tid": 7000,
  "vnumber": "1",
  "gateway": "Internal",
  "note": "Gateway 1"
}
```

---

##### GET View

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/equipment`

Use this endpoint to view the equipment settings on a Boarding Application.

**Response: View** (Status 200)

```json
{
  "equipment": {
    "used": {
      "value": "",
      "locked": "No"
    },
    "note": {
      "value": "",
      "locked": "No"
    },
    "providedBy": {
      "value": null,
      "locked": "No"
    }
  },
  "varRequired": {
    "value": "No",
    "locked": "No"
  },
  "discountPeriod": {
    "value": "Daily",
    "locked": "No"
  },
  "fundingPeriod": {
    "value": "TwoBusinessDays",
    "locked": "No"
  },
  "type": {
    "value": "StageOnly",
    "locked": "No"
  },
  "emv": {
    "value": null,
    "locked": "No"
  },
  "mobileTerminal": {
    "value": null,
    "locked": "No"
  },
  "externalPinPad": {
    "value": null,
    "locked": "No"
  },
  "contactless": {
    "value": null,
    "locked": "No"
  },
  "existingTID": {
    "value": "No",
    "locked": "No",
    "terminals": [
      {
        "tid": 7000,
        "vNumber": null,
        "gateway": "Other",
        "note": null
      }
    ]
  },
  "serialNumberSettings": {
    "value": null,
    "locked": "No"
  },
  "pinDebitPad": {
    "value": null,
    "locked": "No"
  },
  "ebtFnsNumber": {
    "value": null,
    "locked": "No"
  },
  "terminal": {
    "paidBy": {
      "value": null,
      "locked": "No"
    },
    "paidAmount": {
      "value": null,
      "locked": "No"
    },
    "shipTo": {
      "value": null,
      "locked": "No"
    },
    "shipping": {
      "address": {
        "value": "",
        "locked": "No"
      },
      "method": {
        "value": null,
        "locked": "No"
      }
    },
    "communication": {
      "value": null,
      "locked": "No"
    },
    "batch": {
      "type": {
        "value": null,
        "locked": "No"
      },
      "period": {
        "value": "",
        "locked": "No"
      }
    },
    "header": {
      "value": "",
      "locked": "No"
    },
    "footerLine": {
      "value": null,
      "locked": "No"
    },
    "surcharge": {
      "feeDescription": {
        "value": "",
        "locked": "No"
      },
      "percentage": {
        "value": null,
        "locked": "No"
      },
      "bypassOption": {
        "value": null,
        "locked": "No"
      },
      "notes": {
        "value": "",
        "locked": "No"
      }
    },
    "tip": {
      "line": {
        "value": "No",
        "locked": "No"
      },
      "prompt": {
        "value": "No",
        "locked": "No"
      },
      "suggestion": {
        "value": "No",
        "locked": "No",
        "percentages": {
          "value": "",
          "locked": "No"
        }
      }
    }
  },
  "lastEquipmentUpdated": "2023-05-11 13:19:41",
  "lastAgentReview": null
}
```

---

##### PUT Update

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>/equipment`

Use this endpoint the update the equipment section of a Boarding Application

Just as in the dashboard, most of the fields are lockable.

Depending on permission you might not be able to update locked fields.

> 
**Important:** Attempting to update a locked field or a lock flag without the appropriate permissions will simply return the old values for these fields as they won't be updated.

```json
{
  "equipment": {
    "used": {
      "value": "Equipment Name"
    },
    "note": {
      "value": "note"
    },
    "providedBy": {
      "value": "Deployment Center"
    }
  },
  "discountPeriod": {
    "value": "Daily"
  },
  "fundingPeriod": {
    "value": "TwoBusinessDays"
  },
  "type": {
    "value": "2"
  }
}
```

**Response: Update** (Status N/A)

```json
{
  "equipment": {
    "used": {
      "value": "Equipment Name",
      "locked": "No"
    },
    "note": {
      "value": "note",
      "locked": "No"
    },
    "providedBy": {
      "value": "Deployment Center",
      "locked": "No"
    }
  },
  "varRequired": {
    "value": "No",
    "locked": "No"
  },
  "discountPeriod": {
    "value": "Daily",
    "locked": "No"
  },
  "fundingPeriod": {
    "value": "TwoBusinessDays",
    "locked": "No"
  },
  "type": {
    "value": "2",
    "locked": "No"
  },
  "emv": {
    "value": null,
    "locked": "No"
  },
  "mobileTerminal": {
    "value": null,
    "locked": "No"
  },
  "externalPinPad": {
    "value": null,
    "locked": "No"
  },
  "contactless": {
    "value": null,
    "locked": "No"
  },
  "existingTID": {
    "value": "No",
    "locked": "No",
    "terminals": [
      {
        "tid": 7000,
        "vNumber": null,
        "gateway": "Other",
        "note": null
      }
    ]
  },
  "serialNumberSettings": {
    "value": null,
    "locked": "No"
  },
  "pinDebitPad": {
    "value": null,
    "locked": "No"
  },
  "ebtFnsNumber": {
    "value": null,
    "locked": "No"
  },
  "terminal": {
    "paidBy": {
      "value": "Merchant",
      "locked": "No"
    },
    "paidAmount": {
      "value": null,
      "locked": "No"
    },
    "shipTo": {
      "value": null,
      "locked": "No"
    },
    "shipping": {
      "address": {
        "value": "",
        "locked": "No"
      },
      "method": {
        "value": null,
        "locked": "No"
      }
    },
    "communication": {
      "value": null,
      "locked": "No"
    },
    "batch": {
      "type": {
        "value": null,
        "locked": "No"
      },
      "period": {
        "value": null,
        "locked": "No"
      }
    },
    "header": {
      "value": "",
      "locked": "No"
    },
    "footerLine": {
      "value": null,
      "locked": "No"
    },
    "surcharge": {
      "feeDescription": {
        "value": null,
        "locked": "No"
      },
      "percentage": {
        "value": null,
        "locked": "No"
      },
      "bypassOption": {
        "value": null,
        "locked": "No"
      },
      "notes": {
        "value": null,
        "locked": "No"
      }
    },
    "tip": {
      "value": null,
      "locked": "No",
      "suggestion": {
        "value": "No",
        "locked": "No"
      }
    }
  },
  "lastEquipmentUpdated": "2024-02-15 12:44:47",
  "lastAgentReview": null
}
```

---

#### List

Use this endpoint to list all Boarding Applications that you have available.

##### GET List Boarding Applications

`GET https://dashboard.maverickpayments.com/api/boarding-application`

**Response: List Boarding Applications** (Status 200)

```json
{
  "items": [
    {
      "id": 606,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-16 13:13:02",
      "createdOn": "2023-03-16 14:57:16"
    },
    {
      "id": 605,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-10 13:13:02",
      "createdOn": "2023-03-10 11:05:22"
    },
    {
      "id": 603,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-10 13:13:02",
      "createdOn": "2023-03-10 10:52:25"
    },
    {
      "id": 601,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-10 13:13:02",
      "createdOn": "2023-03-10 10:33:17"
    },
    {
      "id": 600,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-10 13:13:02",
      "createdOn": "2023-03-10 10:29:43"
    },
    {
      "id": 599,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-04-06 13:13:02",
      "createdOn": "2023-03-04 16:26:12"
    },
    {
      "id": 597,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Signed"
      },
      "status": "Cancelled",
      "updatedOn": "2023-03-23 13:13:01",
      "createdOn": "2023-02-20 18:15:14"
    },
    {
      "id": 596,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-03-23 13:13:01",
      "createdOn": "2023-02-20 18:14:59"
    },
    {
      "id": 595,
      "processingMethod": "Acquiring",
      "company": {
        "name": null
      },
      "dba": {
        "name": null
      },
      "campaign": {
        "id": 1
      },
      "agent": {
        "id": 14
      },
      "signature": {
        "status": "Unsigned"
      },
      "status": "Cancelled",
      "updatedOn": "2023-03-18 13:13:01",
      "createdOn": "2023-02-15 10:28:59"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application?page=1"
    }
  },
  "_meta": {
    "totalCount": 7,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

#### Create

An application needs to be created first before proceeding to updating with the necessary fields. We have 3 types of Boarding Applications based on the processing type that the merchant is applying for.

- An Acquiring Boarding Application

- An ACH Boarding Application

- A hybrid, Acquiring and ACH Boarding Application.

> 
Keep in mind that the number of required fields are dependent on the `processingMethod`. For example if the Boarding Application is for Acquiring there is no need to send ACH section. Also for an Acquiring Boarding Application based on the `processing.sales` values we might require additional fields if the merchant has 70% or more `processing.sales.mail` + `processing.sales.internet`. 

> 
When creating a boarding application via AppConnect token, you must explicitly provide an **agent id**. 

The Agent ID which you want to set on the boarding application must have authorized the AppConnect. Example:

...
"agent": {
    "id": 654
}

##### POST Create Boarding Application

`POST https://dashboard.maverickpayments.com/api/boarding-application`

Creating an Acquiring Boarding Application from a standard Campaign with `ID` 206 as an example.

```json
{
  "campaign": {
    "id": 206
  },
  "processingMethod": "Acquiring"
}
```

**Response: Create Boarding Application** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": null,
      "routingNumber": null
    },
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "Yes",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "amex": {
        "optBlue": "Yes",
        "esa": ""
      },
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": null,
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

---

#### Delete

You can use this endpoint to Delete a boarding application.

> 
**NOTE** This functionality is permission based, and in some case we might return an exception

##### DELETE Delete Boarding Application

`DELETE https://dashboard.maverickpayments.com/api/boarding-application/<id>`

**Response: Delete Boarding Application** (Status 200)

```json
[]
```

---

#### View

You can either view the full Boarding Application or only a specific section.

> 
Keep in mind that based on the `processingMethod` the Processing/ACH section can be null. 

The sections of the Boarding Application that are available to be viewed/updated separately are as follows:

- **Principals**
- **Processing**
- **ACH**
- **Documents**
- **Fees**

Each section and all endpoints associated with it are described in detail in our developers documentation

##### GET View Boarding Application

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>`

You can utilize this endpoint for viewing the full Boarding Application

View Boarding Application with `id` 607

**Response: View Boarding Application** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes",
      "isSigner": "Yes",
      "isPersonalGuarantee": "No"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": null,
      "routingNumber": null
    },
    "banks": [],
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "No",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": null,
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

---

#### Update

For testing purposes, please use our sandbox endpoint below.

##### PUT Update Boarding Application

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608`

In the below example, we are updating only the `company.name` of the Boarding Application.

```json
{
  "processingMethod": "Acquiring",
  "mcc": {
    "id": "123"
  },
  "campaign": {
    "id": 206
  },
  "company": {
    "name": "Demo Company 2"
  }
}
```

**Response: Update Boarding Application** (Status 200)

---

#### Principals

You can use this endpoint to execute all necessary operations in the Principals section of the Boarding Application. You can do the following:

- List all Principals
- Create an additional Principal
- Update Principal informaion
- Delete a Principal

##### GET List Principals

`GET https://dashboard.maverickpayments.com/api/boarding-application/608/principals`

List all Principals for Boarding Application 608.

**Response: List Principals** (Status 200)

```json
{
  "items": [
    {
      "id": 740,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes",
      "isSigner": "Yes",
      "isPersonalGuarantee": "No"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com//api/boarding-application/608/principals?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com//api/boarding-application/608/principals?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com//api/boarding-application/608/principals?page=1"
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

##### POST Create Principal

`POST https://dashboard.maverickpayments.com/api/boarding-application/608/principal`

Add a second Principal to Boarding Application 608

```json
{
  "title": "CEO",
  "name": {
    "first": "Robert",
    "last": "Smith"
  },
  "dayOfBirth": "1986-10-18",
  "ssn": null,
  "nationalId": null,
  "nationality": {
    "id": 199
  },
  "driverLicense": {
    "number": null,
    "expiration": null,
    "state": {
      "id": 5
    }
  },
  "address": {
    "street": "123 Str Name",
    "city": "Calabasas",
    "zip": "91302",
    "state": {
      "id": 5
    },
    "country": {
      "id": 199
    }
  },
  "phone": null,
  "email": null,
  "ownershipPercentage": 50,
  "isManagement": "Yes",
  "isSigner": "Yes",
  "isPersonalGuarantee": "No"
}
```

**Response: Create Principal** (Status 200)

```json
{
  "id": 741,
  "title": "CEO",
  "name": {
    "first": "Robert",
    "last": "Smith"
  },
  "dayOfBirth": "1986-10-18",
  "ssn": null,
  "nationalId": null,
  "nationality": {
    "id": 199
  },
  "driverLicense": {
    "number": null,
    "expiration": null,
    "state": {
      "id": 5
    }
  },
  "address": {
    "street": "123 Str Name",
    "city": "Calabasas",
    "zip": "91302",
    "state": {
      "id": 5
    },
    "country": {
      "id": null
    }
  },
  "phone": null,
  "email": null,
  "ownershipPercentage": 50,
  "isManagement": "Yes",
  "isSigner": "Yes",
  "isPersonalGuarantee": "No"
}
```

---

##### PUT Update a Single Principal

`PUT https://dashboard.maverickpayments.com/api/boarding-application/607/principal/741`

You can utilize this endpoint to update information on a single principal in the Principals section of the Boarding Application.

Updating the `dayOfBirth` for Principal with `id` 741 for Boarding Application 607.

> 
**NOTE** Only send the parameters that you want to update, there is no need to send a full request with all the parameters for the Principal.

```json
{
  "dayOfBirth": "1986-10-21"
}
```

**Response: Update Principals** (Status 200)

```json
[
  {
    "id": 741,
    "title": "CEO",
    "name": {
      "first": "Robert",
      "last": "Smith"
    },
    "dayOfBirth": "1986-10-21",
    "ssn": null,
    "nationalId": null,
    "nationality": {
      "id": 199
    },
    "driverLicense": {
      "number": null,
      "expiration": null,
      "state": {
        "id": 5
      }
    },
    "address": {
      "street": "123 Str Name",
      "city": "Calabasas",
      "zip": "91302",
      "state": {
        "id": 5
      },
      "country": {
        "id": 199
      }
    },
    "phone": null,
    "email": null,
    "ownershipPercentage": 50,
    "isManagement": "No",
    "isSigner": "Yes",
    "isPersonalGuarantee": "No"
  }
]
```

---

##### PUT Mass update Principals

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/principals`

You can utilize this endpoint to mass add, update or delete principal information.

> 
**IMPORTANT** Only send the parameters that you want to update for a specific principal, there is no need to send a full request with all the parameters for the Principal. However, if you have more than one principal on the Boarding Application you will need to provide all the Principal id's even if there are no changes to them or else those id's that are not provided in the request will be deleted.

```json
[
  {
    "id": 744,
    "dayOfBirth": "1986-10-21"
  }
]
```

**Response: Update Principals** (Status 200)

```json
[
  {
    "id": 744,
    "title": "CEO",
    "name": {
      "first": "Robert",
      "last": "Smith"
    },
    "dayOfBirth": "1986-10-21",
    "ssn": null,
    "nationalId": null,
    "nationality": {
      "id": 199
    },
    "driverLicense": {
      "number": null,
      "expiration": null,
      "state": {
        "id": 5
      }
    },
    "address": {
      "street": "123 Str Name",
      "city": "Calabasas",
      "zip": "91302",
      "state": {
        "id": 5
      },
      "country": {
        "id": 199
      }
    },
    "phone": null,
    "email": null,
    "ownershipPercentage": 50,
    "isManagement": "No",
    "isSigner": "Yes",
    "isPersonalGuarantee": "Yes"
  },
  {
    "id": 745,
    "title": "CEO",
    "name": {
      "first": "John",
      "last": "Wick"
    },
    "dayOfBirth": "1988-10-21",
    "ssn": null,
    "nationalId": null,
    "nationality": {
      "id": 199
    },
    "driverLicense": {
      "number": null,
      "expiration": null,
      "state": {
        "id": 5
      }
    },
    "address": {
      "street": "123 Str Name",
      "city": "Calabasas",
      "zip": "91302",
      "state": {
        "id": 5
      },
      "country": {
        "id": 199
      }
    },
    "phone": null,
    "email": null,
    "ownershipPercentage": 50,
    "isManagement": "No",
    "isSigner": "Yes",
    "isPersonalGuarantee": "No"
  }
]
```

---

##### DELETE Delete Principal

`DELETE https://dashboard.maverickpayments.com/api/boarding-application/607/principal/741`

Delete Principal with `id` 741 for Boarding Application 607.



**Response: Delete Principal** (Status 200)

```json
true
```

---

#### Processing

You can use this endpoint to execute all necessary operations in the Processing section of the Boarding Application. You can do the following:

- View all the information in the Processing section

- Update information in the Processing section

`IMPORTANT: If you want to update multiple Bank Accounts read the` [Bank Accounts](#93120886-54c2-400f-880b-64486fb8cf1c) `section.`

##### GET View Processing section

`GET https://dashboard.maverickpayments.com/api/boarding-application/607/processing`

You can use this endpoint to view the necessary information in the Processing section of the Boarding Application.

Viewing only the Processing section of Boarding Application with `id` 607

**Response: View Processing section** (Status 200)

```json
{
  "bank": {
    "accountNumber": null,
    "routingNumber": null
  },
  "volumes": {
    "monthlyTransactionAmount": null,
    "avgTransactionAmount": null,
    "maxTransactionAmount": null
  },
  "sales": {
    "swiped": null,
    "mail": null,
    "internet": null
  },
  "alreadyProcessing": {
    "isProcessing": "No",
    "processor": null
  },
  "terminated": {
    "isTerminated": null,
    "description": null
  },
  "customers": {
    "type": {
      "individual": null,
      "business": null,
      "government": null
    },
    "location": {
      "local": null,
      "national": null,
      "international": null
    }
  },
  "fulfillmentPolicy": {
    "fulfillment": null,
    "fulfillmentOther": null,
    "delivery": null,
    "deliveryOther": null
  },
  "recurringPayments": {
    "hasRecurring": "No",
    "description": null
  },
  "intendedUsage": {
    "creditCards": "Yes",
    "pinDebit": "No",
    "ebt": "No",
    "fns": null,
    "amex": {
      "optBlue": "Yes",
      "esa": ""
    },
    "notes": null
  },
  "seasonalBusiness": {
    "isSeasonal": "No",
    "months": []
  },
  "inventory": {
    "onSite": "No",
    "offSite": "No",
    "offSiteAddress": null,
    "thirdParty": "No",
    "serviceOnly": "No"
  },
  "retailLocation": null,
  "externalFulfillment": "No",
  "customerCharged": null,
  "equipmentUsed": null,
  "advertise": null,
  "refundPolicy": null,
  "feeSchedule": {
    "fees": [
      {
        "id": 19357,
        "type": {
          "id": 1
        },
        "value": "1.00001"
      },
      {
        "id": 19358,
        "type": {
          "id": 2
        },
        "value": "0.00002"
      },
      {
        "id": 19359,
        "type": {
          "id": 3
        },
        "value": "0.00003"
      },
      {
        "id": 19360,
        "type": {
          "id": 4
        },
        "value": "0.00004"
      },
      {
        "id": 19361,
        "type": {
          "id": 5
        },
        "value": "0.00005"
      },
      {
        "id": 19362,
        "type": {
          "id": 6
        },
        "value": "0.00000"
      },
      {
        "id": 19363,
        "type": {
          "id": 7
        },
        "value": "0.00000"
      },
      {
        "id": 19364,
        "type": {
          "id": 8
        },
        "value": "0.00000"
      },
      {
        "id": 19365,
        "type": {
          "id": 9
        },
        "value": "0.00000"
      },
      {
        "id": 19366,
        "type": {
          "id": 10
        },
        "value": "0.00000"
      },
      {
        "id": 19367,
        "type": {
          "id": 11
        },
        "value": "0.00000"
      },
      {
        "id": 19368,
        "type": {
          "id": 12
        },
        "value": "0.00000"
      },
      {
        "id": 19369,
        "type": {
          "id": 13
        },
        "value": "0.00000"
      },
      {
        "id": 19370,
        "type": {
          "id": 14
        },
        "value": "0.00000"
      },
      {
        "id": 19371,
        "type": {
          "id": 15
        },
        "value": "0.00000"
      },
      {
        "id": 19372,
        "type": {
          "id": 16
        },
        "value": "0.00000"
      },
      {
        "id": 19373,
        "type": {
          "id": 17
        },
        "value": "0.00000"
      },
      {
        "id": 19374,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19375,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19376,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19377,
        "type": {
          "id": 19
        },
        "value": "0.00000"
      },
      {
        "id": 19378,
        "type": {
          "id": 20
        },
        "value": "0.00000"
      },
      {
        "id": 19379,
        "type": {
          "id": 21
        },
        "value": "0.00000"
      },
      {
        "id": 19380,
        "type": {
          "id": 22
        },
        "value": "0.00000"
      }
    ],
    "note": null
  }
}
```

---

##### PUT Update Processing section

`PUT https://dashboard.maverickpayments.com/api/boarding-application/607/processing`

You can use this endpoint to update the necessary information in the Processing section of the Boarding Application.

Update the `bank.accountNumber` and `bank.routingNumber` in the Processing section of Boarding Application with `id` 607

> 
**NOTE** You do not need to send the all the parameters in the Processing section. You can send only the parameters that you are updating.

```json
{
  "bank": {
    "accountNumber": "222222233",
    "routingNumber": "444444444"
  }
}
```

**Response: Update Processing section** (Status 200)

```json
{
  "bank": {
    "accountNumber": "222222233",
    "routingNumber": "444444444"
  },
  "banks": [
    {
      "id": 357,
      "type": "All",
      "accountNumber": "222222233",
      "routingNumber": "444444444"
    }
  ],
  "volumes": {
    "monthlyTransactionAmount": null,
    "avgTransactionAmount": null,
    "maxTransactionAmount": null
  },
  "sales": {
    "swiped": null,
    "mail": null,
    "internet": null
  },
  "alreadyProcessing": {
    "isProcessing": "No",
    "processor": null
  },
  "terminated": {
    "isTerminated": null,
    "description": null
  },
  "customers": {
    "type": {
      "individual": null,
      "business": null,
      "government": null
    },
    "location": {
      "local": null,
      "national": null,
      "international": null
    }
  },
  "fulfillmentPolicy": {
    "fulfillment": null,
    "fulfillmentOther": null,
    "delivery": null,
    "deliveryOther": null
  },
  "recurringPayments": {
    "hasRecurring": "No",
    "description": null
  },
  "intendedUsage": {
    "creditCards": "Yes",
    "pinDebit": "No",
    "ebt": "No",
    "fns": null,
    "amex": {
      "optBlue": "Yes",
      "esa": ""
    },
    "notes": null
  },
  "seasonalBusiness": {
    "isSeasonal": "No",
    "months": []
  },
  "inventory": {
    "onSite": "No",
    "offSite": "No",
    "offSiteAddress": null,
    "thirdParty": "No",
    "serviceOnly": "No"
  },
  "retailLocation": null,
  "externalFulfillment": "No",
  "customerCharged": null,
  "equipmentUsed": null,
  "advertise": null,
  "refundPolicy": null,
  "feeSchedule": {
    "fees": [
      {
        "id": 19357,
        "type": {
          "id": 1
        },
        "value": "1.00001"
      },
      {
        "id": 19358,
        "type": {
          "id": 2
        },
        "value": "0.00002"
      },
      {
        "id": 19359,
        "type": {
          "id": 3
        },
        "value": "0.00003"
      },
      {
        "id": 19360,
        "type": {
          "id": 4
        },
        "value": "0.00004"
      },
      {
        "id": 19361,
        "type": {
          "id": 5
        },
        "value": "0.00005"
      },
      {
        "id": 19362,
        "type": {
          "id": 6
        },
        "value": "0.00000"
      },
      {
        "id": 19363,
        "type": {
          "id": 7
        },
        "value": "0.00000"
      },
      {
        "id": 19364,
        "type": {
          "id": 8
        },
        "value": "0.00000"
      },
      {
        "id": 19365,
        "type": {
          "id": 9
        },
        "value": "0.00000"
      },
      {
        "id": 19366,
        "type": {
          "id": 10
        },
        "value": "0.00000"
      },
      {
        "id": 19367,
        "type": {
          "id": 11
        },
        "value": "0.00000"
      },
      {
        "id": 19368,
        "type": {
          "id": 12
        },
        "value": "0.00000"
      },
      {
        "id": 19369,
        "type": {
          "id": 13
        },
        "value": "0.00000"
      },
      {
        "id": 19370,
        "type": {
          "id": 14
        },
        "value": "0.00000"
      },
      {
        "id": 19371,
        "type": {
          "id": 15
        },
        "value": "0.00000"
      },
      {
        "id": 19372,
        "type": {
          "id": 16
        },
        "value": "0.00000"
      },
      {
        "id": 19373,
        "type": {
          "id": 17
        },
        "value": "0.00000"
      },
      {
        "id": 19374,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19375,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19376,
        "type": {
          "id": 18
        },
        "value": "0.00000"
      },
      {
        "id": 19377,
        "type": {
          "id": 19
        },
        "value": "0.00000"
      },
      {
        "id": 19378,
        "type": {
          "id": 20
        },
        "value": "0.00000"
      },
      {
        "id": 19379,
        "type": {
          "id": 21
        },
        "value": "0.00000"
      },
      {
        "id": 19380,
        "type": {
          "id": 22
        },
        "value": "0.00000"
      }
    ],
    "note": null
  }
}
```

---

#### Merchant Category Codes (MCCs)

In the finance ecosystem, Merchant Category Codes (also known as MCCs) are used to classify businesses by the type of products or services they provide.

For example, restaurants, hospitals and grocery stores have different MCCs. These MCC codes are used for calculating interchange fees, authorizing payments, and preventing fraud.

The MCC of sellers get configured during onboarding; it’s important that your sellers have MCCs that match the services they're offering.

The below endpoint provides a list of MCCs numbers, their description and associated system identifier.

##### GET List MCCs

`GET https://dashboard.maverickpayments.com/api/boarding-application/mcc`

**Response: List MCCs** (Status N/A)

```
{
    "items": [
        {
            "id": 1030,
            "number": "7994",
            "description": "Sweepstakes and social games"
        },
        {
            "id": 1027,
            "number": "7994",
            "description": "Video Game Arcades/Establishments"
        },
    ]
}
```

---

#### ACH

You can use this endpoint to execute all necessary operations in the ACH section of the Boarding Application. You can do the following:

- View all the information in the ACH section

- Update information in the ACH section

`IMPORTANT: If you want to update multiple Bank Accounts read the` [Bank Accounts](#93120886-54c2-400f-880b-64486fb8cf1c) `section.`

##### GET View ACH section

`GET https://dashboard.maverickpayments.com/api/boarding-application/609/ach`

You can use this endpoint to view the necessary information in the ACH section of the Boarding Application.

Viewing only the ACH section of Boarding Application with `id` 609

**Response: View ACH section** (Status 200)

```json
{
  "bank": {
    "accountNumber": null,
    "routingNumber": null
  },
  "volumes": {
    "monthlyTransactions": null,
    "monthlyTransactionAmount": null,
    "avgTransactionAmount": null,
    "maxTransactionAmount": null,
    "monthlyReturn": null
  },
  "alreadyProcessing": {
    "isProcessing": "No",
    "processor": null
  },
  "terminated": {
    "isTerminated": "No",
    "description": null
  },
  "customers": {
    "type": {
      "individual": null,
      "business": null,
      "government": null
    },
    "location": {
      "local": null,
      "national": null,
      "international": null
    }
  },
  "fulfillmentPolicy": {
    "delivery": null,
    "deliveryOther": null
  },
  "recurringPayments": {
    "hasRecurring": "No",
    "description": null
  },
  "issueCredits": {
    "hasIssueCredits": null,
    "description": null
  },
  "secCodes": {
    "ccd": null,
    "ppd": null,
    "tel": null,
    "web": null
  },
  "customerCharged": null,
  "refundPolicy": null,
  "feeSchedule": {
    "fees": [
      {
        "id": 19417,
        "type": {
          "id": 25
        },
        "value": "0.00000"
      },
      {
        "id": 19418,
        "type": {
          "id": 26
        },
        "value": "0.00000"
      },
      {
        "id": 19419,
        "type": {
          "id": 27
        },
        "value": "0.00000"
      },
      {
        "id": 19420,
        "type": {
          "id": 28
        },
        "value": "0.00000"
      },
      {
        "id": 19421,
        "type": {
          "id": 29
        },
        "value": "0.00000"
      },
      {
        "id": 19422,
        "type": {
          "id": 30
        },
        "value": "0.00000"
      },
      {
        "id": 19423,
        "type": {
          "id": 31
        },
        "value": "0.00000"
      },
      {
        "id": 19424,
        "type": {
          "id": 32
        },
        "value": "0.00000"
      },
      {
        "id": 19425,
        "type": {
          "id": 33
        },
        "value": "0.00000"
      },
      {
        "id": 19426,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      },
      {
        "id": 19427,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      },
      {
        "id": 19428,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      }
    ],
    "note": null
  }
}
```

---

##### PUT Update ACH section

`PUT https://dashboard.maverickpayments.com/api/boarding-application/609/ach`

You can use this endpoint to update the necessary information in the ACH section of the Boarding Application.

Update the `bank.accountNumber` and `bank.routingNumber` in the ACH section of Boarding Application with `id` 609

**NOTE** You do not need to send all the parameters in the Ach section. You can send only the parameters that you are updating.

```json
{
  "bank": {
    "accountNumber": "1122334455",
    "routingNumber": "112233440"
  }
}
```

**Response: Update ACH section** (Status 200)

```json
{
  "bank": {
    "accountNumber": "1122334455",
    "routingNumber": "112233440"
  },
  "volumes": {
    "monthlyTransactions": null,
    "monthlyTransactionAmount": null,
    "avgTransactionAmount": null,
    "maxTransactionAmount": null,
    "monthlyReturn": null
  },
  "alreadyProcessing": {
    "isProcessing": "No",
    "processor": null
  },
  "terminated": {
    "isTerminated": "No",
    "description": null
  },
  "customers": {
    "type": {
      "individual": null,
      "business": null,
      "government": null
    },
    "location": {
      "local": null,
      "national": null,
      "international": null
    }
  },
  "fulfillmentPolicy": {
    "delivery": null,
    "deliveryOther": null
  },
  "recurringPayments": {
    "hasRecurring": "No",
    "description": null
  },
  "issueCredits": {
    "hasIssueCredits": null,
    "description": null
  },
  "secCodes": {
    "ccd": null,
    "ppd": null,
    "tel": null,
    "web": null
  },
  "customerCharged": null,
  "refundPolicy": null,
  "feeSchedule": {
    "fees": [
      {
        "id": 19417,
        "type": {
          "id": 25
        },
        "value": "0.00000"
      },
      {
        "id": 19418,
        "type": {
          "id": 26
        },
        "value": "0.00000"
      },
      {
        "id": 19419,
        "type": {
          "id": 27
        },
        "value": "0.00000"
      },
      {
        "id": 19420,
        "type": {
          "id": 28
        },
        "value": "0.00000"
      },
      {
        "id": 19421,
        "type": {
          "id": 29
        },
        "value": "0.00000"
      },
      {
        "id": 19422,
        "type": {
          "id": 30
        },
        "value": "0.00000"
      },
      {
        "id": 19423,
        "type": {
          "id": 31
        },
        "value": "0.00000"
      },
      {
        "id": 19424,
        "type": {
          "id": 32
        },
        "value": "0.00000"
      },
      {
        "id": 19425,
        "type": {
          "id": 33
        },
        "value": "0.00000"
      },
      {
        "id": 19426,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      },
      {
        "id": 19427,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      },
      {
        "id": 19428,
        "type": {
          "id": 35
        },
        "value": "0.00000"
      }
    ],
    "note": null
  }
}
```

---

#### Documents

This endpoint is used for all the supporting documents on a Boarding Application. There are several things to consider with documents on a Boarding Application.

- The process begins by utilizing one of our upload methods via the [Attachments](#6937871f-3321-4ff1-a6f2-20a6f925c137) endpoint.
- Each attachment needs to be assigned to a Boarding Application and categorized with `about.id`. (See [Attachment About](#99a0c2d7-eb9d-4342-aebf-3d3ef245aafb)) Assigning an `about.id` tells us what the attached document contains.

> 
**IMPORTANT** It is important to note that the drivers license category with `about.id` 6 needs an additional `principal.id`, since more than one principals can exist on a Boarding Application. 

> 
**NOTE** We allow more than one `about.id` to be set to an attachment when you are uploading a larger document that has more information in it. 

Documents Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| attachment | Object | Object | No | No | Yes |
| attachment.id | Relation to the ID of the attachment | Integer | No | No | Yes |
| about | Object | Object | No | No | Yes |
| about.id | ID of the about | String | No | No | Yes |
| principal | Object | String | No | No | Yes |
| principal.id | Principal ID on the Boarding Application | String | No | No | Yes |
You can use this endpoint to execute all necessary operations in the Documents section of the Boarding Application. You can do the following:

- View all assigned documents to a Boarding Application
- Assign documents to a Boarding Application
- Update documents to a Boarding Application
- Delete documents in a Boarding Application

##### Attachment About

The Attachment-about endpoint is used for the categorization of all the supporting documents that can be assigned to a Boarding Application. We have a list of several categories that are used to tell us what the document on a Boarding Application contains.

> 
**IMPORTANT** Always add `about.id` to your documents when assigning them to a Boarding Application. This will speed up the Underwriting process. We allow more than one `about.id` to be added to a document when you have more information in it. 

Attachment About Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | ID of the about | Integer | No | No | Yes |
| name | Description of the about | String | No | No | Yes |
| owner | true or false | ENUM | No | No | Yes |
| forMerchant | true or false | ENUM | No | No | Yes |
| forStaff | true or false | ENUM | No | No | Yes |

##### GET List All Document Categories

`GET https://dashboard.maverickpayments.com/api/boarding-application/attachments/about`

**Note:** Keep in mind that the `about.id` differs from our Sandbox and Production environments. Please ensure to use and assign the correct `about.id` with their corresponding environment.

**Response: List All Document Categories** (Status 200)

```json
[
  {
    "name": "Voided Check / Bank Letter",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 2
  },
  {
    "name": "Fulfillment Agreement",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 5
  },
  {
    "name": "Driver’s License",
    "owner": true,
    "forMerchant": true,
    "forStaff": true,
    "id": 6
  },
  {
    "name": "Bank Statement",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 4
  },
  {
    "name": "Processing Statement",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 3
  },
  {
    "name": "Processing Statement - 3 months",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 128
  },
  {
    "name": "Financials",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 10
  },
  {
    "name": "Tax Returns",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 9
  },
  {
    "name": "Corporation Documents",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 11
  },
  {
    "name": "PCI",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 16
  },
  {
    "name": "Other",
    "owner": false,
    "forMerchant": true,
    "forStaff": true,
    "id": 1
  }
]
```

---

##### GET View all documents

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/documents`

You can utilize this endpoint to list all uploaded documents to a boarding application.

**Response: View all documents** (Status 200)

```json
{
  "items": [
    {
      "attachment": {
        "id": 1913
      },
      "about": [
        2
      ],
      "principal": {
        "id": null
      }
    },
    {
      "attachment": {
        "id": 1912
      },
      "about": [
        6
      ],
      "principal": {
        "id": 744
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/documents?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/documents?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/documents?page=1"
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

##### GET MPA

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/download-signed-document/<type>`

Once a boarding application has been signed, you can utilize this endpoint to download the merchant agreement.

| Type | Description |
| --- | --- |
| ach | The signed ACH merchant agreement pdf |
| acquiring | The signed Acquiring merchant agreement pdf |
| certificate | The e-signed certificate pdf |
| all | This will download all MPA related documents in a zip file |

**Response: Download MPA** (Status 200)

---

##### POST Assign a single document

`POST https://dashboard.maverickpayments.com/api/boarding-application/607/document`

In this example, we will add one document and categorize it by adding to it `about.id` [1,2] for "Other" and "Voided Check"

> 
**NOTE** We allow more than one `about.id` to be set to an attachment when you are uploading a larger document that has more information in it.

```json
{
  "attachment": {
    "id": 1916
  },
  "about": [
    1,
    2
  ]
}
```

**Response: Assign a single document** (Status 200)

```json
{
  "attachment": {
    "id": 1916
  },
  "about": [
    1,
    2
  ],
  "principal": {
    "id": null
  }
}
```

---

##### PUT Assign multiple documents

`PUT https://dashboard.maverickpayments.com/api/boarding-application/607/documents`

In this example, we will add

- One document and categorize it by adding to it `about.id` 2 for "Voided Check"
- And another document and categorize it by adding to it `about.id` 6 for "Driver’s License" and additionally adding a `principal.id` so that we can provide additional detail to which principal this driver's license belongs.

> 
**IMPORTANT** Again it is important to mention that `principal.id` is needed if the `about.owner` is true. See our **Attachment About** endpoint.

```json
[
  {
    "attachment": {
      "id": 1916
    },
    "about": [
      2
    ]
  },
  {
    "attachment": {
      "id": 1915
    },
    "about": [
      6
    ],
    "principal": {
      "id": 744
    }
  }
]
```

**Response: Assign multiple documents** (Status 200)

```json
[
  {
    "attachment": {
      "id": 1915
    },
    "about": [
      6
    ],
    "principal": {
      "id": 744
    }
  },
  {
    "attachment": {
      "id": 1916
    },
    "about": [
      2
    ],
    "principal": {
      "id": null
    }
  }
]
```

---

##### PUT Update a single document

`PUT https://dashboard.maverickpayments.com/api/boarding-application/607/document/1916`

In this example, we will update the `about.id` for document with `id`1916

```json
{
  "about": [
    2,
    4
  ]
}
```

**Response: Update a single document** (Status 200)

```json
{
  "attachment": {
    "id": 1916
  },
  "about": [
    2,
    4
  ],
  "principal": {
    "id": null
  }
}
```

---

##### DELETE Delete a single document

`DELETE https://dashboard.maverickpayments.com/api/boarding-application/607/document/1916`

In this example, we will delete document with `id`1916



**Response: Delete a single document** (Status 200)

```json
[]
```

---

#### Fees

You can use this endpoint to execute all necessary operations in the Fee section of the Boarding Application. You can do the following:

- List all the fees in the Fee section

- View a single fee in the Fee section

- Update a single or multiple fees in the Fee section (except Other Fees)

Fee Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the fee line item for the specific Boarding Application | Integer | No | Yes | Yes |
| type | Object | Object | No | No | Yes |
| type.id | This is a relation to the ID of fee line item Fees | Integer | No | No | Yes |
| type.name | Name of the Fee | String | No | No | Yes |
| type.type | Fee value type percent, amount, boolean | ENUM | No | No | No |
| value | The value for the fee line item on the specific Boarding Application | Integer | No | Yes | No |

##### Types

Use this endpoint to list all the system fee types with their corresponding detailed information.

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | ID of the fee | Integer | No | No | Yes |
| name | Fee name | String | No | No | Yes |
| type | percent or amount | ENUM | No | No | Yes |
| period | Year,Month, Week,Day,OneTime,Transaction | ENUM | No | No | Yes |
| processingMethod | Acquiring or Ach | ENUM | No | No | Yes |

##### GET List

`GET https://dashboard.maverickpayments.com/api/fees`

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 1,
      "name": "Pass Through CBN Plus",
      "type": "percent",
      "period": "Year",
      "processingMethod": "Acquiring"
    },
    {
      "id": 2,
      "name": "PIN Debit Rate",
      "type": "percent",
      "period": "Transaction",
      "processingMethod": "Acquiring"
    },
    {
      "id": 3,
      "name": "EBT Rate",
      "type": "percent",
      "period": "Month",
      "processingMethod": "Acquiring"
    },
    {
      "id": 4,
      "name": "Transaction Fee",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "Acquiring"
    },
    {
      "id": 5,
      "name": "Authorization Fee",
      "type": "amount",
      "period": "Year",
      "processingMethod": "Acquiring"
    },
    {
      "id": 6,
      "name": "AVS",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 7,
      "name": "Voice Authorization",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 8,
      "name": "PIN Debit Authorization Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 9,
      "name": "EBT Authorization Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 10,
      "name": "Monthly Online Access Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 11,
      "name": "Monthly PCI Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 12,
      "name": "Monthly Minimum Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 13,
      "name": "Application Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 14,
      "name": "Annual Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 15,
      "name": "Batch Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 16,
      "name": "Chargeback Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 17,
      "name": "Retrieval Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 18,
      "name": "Other",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 19,
      "name": "Qualified Rate",
      "type": "percent",
      "period": "OneTime",
      "processingMethod": "Acquiring"
    },
    {
      "id": 20,
      "name": "Monthly Fee",
      "type": "amount",
      "period": "Month",
      "processingMethod": "Acquiring"
    },
    {
      "id": 21,
      "name": "Mid-Qual Surcharge (Qual+)",
      "type": "percent",
      "period": "Month",
      "processingMethod": "Acquiring"
    },
    {
      "id": 22,
      "name": "Non-Qual Surcharge (Qual+)",
      "type": "percent",
      "period": "Month",
      "processingMethod": "Acquiring"
    },
    {
      "id": 25,
      "name": "Initial Setup Fee",
      "type": "amount",
      "period": "OneTime",
      "processingMethod": "ACH"
    },
    {
      "id": 26,
      "name": "Per File Fee",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "ACH"
    },
    {
      "id": 27,
      "name": "FED Unauthorized Return Fee",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "ACH"
    },
    {
      "id": 28,
      "name": "Rate",
      "type": "percent",
      "period": "Month",
      "processingMethod": "ACH"
    },
    {
      "id": 29,
      "name": "Notification of Change",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "ACH"
    },
    {
      "id": 30,
      "name": "Per Transaction Fee",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "ACH"
    },
    {
      "id": 31,
      "name": "Return Item Processing",
      "type": "amount",
      "period": "Transaction",
      "processingMethod": "ACH"
    },
    {
      "id": 32,
      "name": "Monthly Maintenance Fee",
      "type": "amount",
      "period": "Month",
      "processingMethod": "ACH"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/fees?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/fees?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/fees?page=2"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/fees?page=2"
    }
  },
  "_meta": {
    "totalCount": 33,
    "pageCount": 2,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

##### Other Fees

Other Fee Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the Boarding Application Fee | Integer | Yes | Yes | Yes |
| type | Fee Type Object | Object | Yes | No | Yes |
| type.id | Unique ID of the Fee Type | Integer | No | No | Yes |
| type.name | Name of the Fee | String | No | No | Yes |
| type.type | Fee value type percent, amount | ENUM | No | No | No |
| type.period | Fee period Year, Month, OneTime, Occurrence,VolumeProcessed | ENUM | No | No | No |
| value | Value of the Fee | Decimal | No | No | No |
| note | Specified type for Other Fee | String | No | No | No |

##### POST Add

`POST https://dashboard.maverickpayments.com/api/boarding-application/608/fee/other`

This endpoint is used to add up to two `Other Fees` in the Fee section of the Boarding Application.

**Response: Add Other Fee** (Status 200)

```json
{
  "items": [
    {
      "id": 7241201,
      "type": {
        "id": 18,
        "name": "Other",
        "type": "amount",
        "period": "OneTime"
      },
      "value": 0,
      "note": "ACQ other fee"
    },
    {
      "id": 7240857,
      "type": {
        "id": 20,
        "name": "Monthly Fee",
        "type": "amount"
      },
      "value": 56
    },
    {
      "id": 7240856,
      "type": {
        "id": 19,
        "name": "Qualified Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240855,
      "type": {
        "id": 17,
        "name": "Retrieval Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240854,
      "type": {
        "id": 16,
        "name": "Chargeback Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240853,
      "type": {
        "id": 15,
        "name": "Batch Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240852,
      "type": {
        "id": 14,
        "name": "Annual Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240851,
      "type": {
        "id": 13,
        "name": "Application Fee",
        "type": "amount"
      },
      "value": 57
    },
    {
      "id": 7240850,
      "type": {
        "id": 12,
        "name": "Monthly Minimum Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240849,
      "type": {
        "id": 11,
        "name": "Monthly PCI Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240848,
      "type": {
        "id": 10,
        "name": "Monthly Dashboard Access Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240847,
      "type": {
        "id": 9,
        "name": "EBT Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240846,
      "type": {
        "id": 8,
        "name": "PIN Debit Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240845,
      "type": {
        "id": 7,
        "name": "Voice Authorization",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240844,
      "type": {
        "id": 6,
        "name": "AVS",
        "type": "amount"
      },
      "value": 41242
    },
    {
      "id": 7240843,
      "type": {
        "id": 5,
        "name": "Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240842,
      "type": {
        "id": 4,
        "name": "Transaction Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240841,
      "type": {
        "id": 3,
        "name": "EBT Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240840,
      "type": {
        "id": 2,
        "name": "PIN Debit Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240839,
      "type": {
        "id": 1,
        "name": "Pass Through Interchange Plus",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240838,
      "type": {
        "id": 21,
        "name": "Mid-Qual Surcharge (Qual+)",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240837,
      "type": {
        "id": 22,
        "name": "Non-Qual Surcharge (Qual+)",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7240836,
      "type": {
        "id": 485,
        "name": "Other Service Provider Fees",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240835,
      "type": {
        "id": 484,
        "name": "Service Provider Monthly Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240834,
      "type": {
        "id": 483,
        "name": "Setup Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240833,
      "type": {
        "id": 482,
        "name": "Per Trans Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240832,
      "type": {
        "id": 481,
        "name": "POS System",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240831,
      "type": {
        "id": 480,
        "name": "Wireless",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7240830,
      "type": {
        "id": 479,
        "name": "Gateway",
        "type": "amount"
      },
      "value": 0
    }
  ],
  "_meta": {
    "totalCount": 35,
    "pageCount": 2,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

##### PUT Update

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/fee/other/7241201`

This endpoint is used to update a specific `Other Fee` in the Fee section of the Boarding Application.

**Response: Update Other Fee** (Status 200)

```json
{
  "id": 7241201,
  "type": {
    "id": 487,
    "name": "Other",
    "type": "amount",
    "period": "Month"
  },
  "value": 0.99,
  "note": "ACQ"
}
```

---

##### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/boarding-application/608/fee/other/7241201`

This endpoint is used to remove a specific `Other Fee` in the Fee section of the Boarding Application.

**Response: Delete Other Fee** (Status 200)

```json
true
```

---

##### GET List all fees

`GET https://dashboard.maverickpayments.com/api/boarding-application/608/fees`

Listing all fees for boarding application with `id` 608

**Response: List all fees** (Status 200)

```json
{
  "items": [
    {
      "id": 7238920,
      "type": {
        "id": 20,
        "name": "Monthly Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238919,
      "type": {
        "id": 19,
        "name": "Qualified Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238918,
      "type": {
        "id": 17,
        "name": "Retrieval Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238917,
      "type": {
        "id": 16,
        "name": "Chargeback Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238916,
      "type": {
        "id": 15,
        "name": "Batch Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238915,
      "type": {
        "id": 14,
        "name": "Annual Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238914,
      "type": {
        "id": 13,
        "name": "Application Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238913,
      "type": {
        "id": 12,
        "name": "Monthly Minimum Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238912,
      "type": {
        "id": 11,
        "name": "Monthly PCI Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238911,
      "type": {
        "id": 10,
        "name": "Monthly Dashboard Access Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238910,
      "type": {
        "id": 9,
        "name": "EBT Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238909,
      "type": {
        "id": 8,
        "name": "PIN Debit Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238908,
      "type": {
        "id": 7,
        "name": "Voice Authorization",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238907,
      "type": {
        "id": 6,
        "name": "AVS",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238906,
      "type": {
        "id": 5,
        "name": "Authorization Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238905,
      "type": {
        "id": 4,
        "name": "Transaction Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238904,
      "type": {
        "id": 3,
        "name": "EBT Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238903,
      "type": {
        "id": 2,
        "name": "PIN Debit Rate",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238902,
      "type": {
        "id": 1,
        "name": "Pass Through Interchange Plus",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238901,
      "type": {
        "id": 21,
        "name": "Mid-Qual Surcharge (Qual+)",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238900,
      "type": {
        "id": 22,
        "name": "Non-Qual Surcharge (Qual+)",
        "type": "percent"
      },
      "value": 0
    },
    {
      "id": 7238899,
      "type": {
        "id": 485,
        "name": "Other Service Provider Fees",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238898,
      "type": {
        "id": 484,
        "name": "Service Provider Monthly Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238897,
      "type": {
        "id": 483,
        "name": "Setup Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238896,
      "type": {
        "id": 482,
        "name": "Per Trans Fee",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238895,
      "type": {
        "id": 481,
        "name": "POS System",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238894,
      "type": {
        "id": 480,
        "name": "Wireless",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238893,
      "type": {
        "id": 479,
        "name": "Gateway",
        "type": "amount"
      },
      "value": 0
    },
    {
      "id": 7238892,
      "type": {
        "id": 478,
        "name": "PIN Debit Rate Pass-through Network Fees",
        "type": "boolean"
      },
      "value": 0
    },
    {
      "id": 7238891,
      "type": {
        "id": 477,
        "name": "Offline Debit Pass-through Network Fees",
        "type": "boolean"
      },
      "value": 0
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/fees?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/fees?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/fees?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/dashboard/api/boarding-application/608/fees?page=1"
    }
  },
  "_meta": {
    "totalCount": 24,
    "pageCount": 1,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

##### GET View a specific fee

`GET https://dashboard.maverickpayments.com/api/boarding-application/608/fee/19445`

View all the information for fee with `id` 19445 for boarding application with `id` 608

**Response: View a specific fee** (Status 200)

```json
{
  "id": 19445,
  "type": {
    "id": 20,
    "name": "Monthly Fee",
    "type": "amount"
  },
  "value": 0.11
}
```

---

##### PUT Update a single fee

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/fee/19445`

Update the value for fee with `id` 19445 for boarding application with `id` 608

```json
{
  "value": "0.10000"
}
```

**Response: Update a single fee** (Status 200)

```json
{
  "id": 19445,
  "type": {
    "id": 20,
    "name": "Monthly Fee",
    "type": "amount"
  },
  "value": 0.1
}
```

---

##### PUT Update multiple fees

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/fees`

Update the values for fees with `id` 19452 and `id` 19451 for boarding application with `id` 608

```json
[
  {
    "id": 19452,
    "value": "0.01"
  },
  {
    "id": 19451,
    "value": "0.02"
  }
]
```

**Response: Update multiple fees** (Status 200)

```json
[
  {
    "id": 19452,
    "type": {
      "id": 20,
      "name": "Monthly Fee",
      "type": "amount"
    },
    "value": 0.01
  },
  {
    "id": 19451,
    "type": {
      "id": 19,
      "name": "Qualified Rate",
      "type": "percent"
    },
    "value": 0.02
  },
  {
    "id": 7238918,
    "type": {
      "id": 17,
      "name": "Retrieval Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238917,
    "type": {
      "id": 16,
      "name": "Chargeback Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238916,
    "type": {
      "id": 15,
      "name": "Batch Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238915,
    "type": {
      "id": 14,
      "name": "Annual Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238914,
    "type": {
      "id": 13,
      "name": "Application Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238913,
    "type": {
      "id": 12,
      "name": "Monthly Minimum Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238912,
    "type": {
      "id": 11,
      "name": "Monthly PCI Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238911,
    "type": {
      "id": 10,
      "name": "Monthly Dashboard Access Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238910,
    "type": {
      "id": 9,
      "name": "EBT Authorization Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238909,
    "type": {
      "id": 8,
      "name": "PIN Debit Authorization Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238908,
    "type": {
      "id": 7,
      "name": "Voice Authorization",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238907,
    "type": {
      "id": 6,
      "name": "AVS",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238906,
    "type": {
      "id": 5,
      "name": "Authorization Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238905,
    "type": {
      "id": 4,
      "name": "Transaction Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238904,
    "type": {
      "id": 3,
      "name": "EBT Rate",
      "type": "percent"
    },
    "value": 0
  },
  {
    "id": 7238903,
    "type": {
      "id": 2,
      "name": "PIN Debit Rate",
      "type": "percent"
    },
    "value": 0
  },
  {
    "id": 7238902,
    "type": {
      "id": 1,
      "name": "Pass Through Interchange Plus",
      "type": "percent"
    },
    "value": 0
  },
  {
    "id": 7238901,
    "type": {
      "id": 21,
      "name": "Mid-Qual Surcharge (Qual+)",
      "type": "percent"
    },
    "value": 0
  },
  {
    "id": 7238900,
    "type": {
      "id": 22,
      "name": "Non-Qual Surcharge (Qual+)",
      "type": "percent"
    },
    "value": 0
  },
  {
    "id": 7238899,
    "type": {
      "id": 485,
      "name": "Other Service Provider Fees",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238898,
    "type": {
      "id": 484,
      "name": "Service Provider Monthly Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238897,
    "type": {
      "id": 483,
      "name": "Setup Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238896,
    "type": {
      "id": 482,
      "name": "Per Trans Fee",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238895,
    "type": {
      "id": 481,
      "name": "POS System",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238894,
    "type": {
      "id": 480,
      "name": "Wireless",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238893,
    "type": {
      "id": 479,
      "name": "Gateway",
      "type": "amount"
    },
    "value": 0
  },
  {
    "id": 7238892,
    "type": {
      "id": 478,
      "name": "PIN Debit Rate Pass-through Network Fees",
      "type": "boolean"
    },
    "value": 0
  },
  {
    "id": 7238891,
    "type": {
      "id": 477,
      "name": "Offline Debit Pass-through Network Fees",
      "type": "boolean"
    },
    "value": 0
  }
]
```

---

#### Bank Accounts

> 
Multiple Bank Accounts are supported only for Acquiring Boarding Applications 

Each acquiring boarding application can have up to two bank accounts used for different purposes. For example one bank account for Debits and one bank account for deposits or a single bank account used for both billing and deposits.

The endpoint for updating bank accounts is the same as the endpoint for updating a boarding application:

Bank Accounts Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the bank account | Integer | No | Yes | Yes |
| type | All,Deposits,Debits,Credits,Billing | ENUM | No | Yes | Yes |
| accountNumber | Bank account number | Integer | No | Yes | Yes |
| routingNumber | Bank routing number | Integer | No | Yes | No |
The supported Bank Accounts types are: `All,Deposits,Debits` for Processing and`All,Credits,Debits,Billing` for ACH.

**If you want to use a single Bank Account you can continue using the standard** **`bank`** **field in the request parameters. (This will be depricated soon)**

For multiple Bank Accounts, you have to use the new `banks` parameter in the request.

##### PUT Add

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>/processing`

`When creating separate Bank Accounts all Bank Account types have to be provided in the request.`

`When creating separate Bank Accounts the Bank Account with type "All" will be deleted.`

**Response: Add for Processing** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": 221221331331,
      "routingNumber": 123123123
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "221221331331",
        "routingNumber": "123123123"
      }
    ],
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "Yes",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "amex": {
        "optBlue": "Yes",
        "esa": ""
      },
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": null,
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

**Response: Add for ACH** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "All",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": "221221331331",
      "routingNumber": "221221331331"
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "221221331331",
        "routingNumber": "123123123"
      }
    ],
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "Yes",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "amex": {
        "optBlue": "Yes",
        "esa": ""
      },
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": {
    "bank": {
      "accountNumber": "1122334412",
      "routingNumber": "123123123"
    },
    "banks": [
      {
        "type": "Debits",
        "accountNumber": "1122334412",
        "routingNumber": "123123123"
      },
      {
        "type": "Credits",
        "accountNumber": "1122334455",
        "routingNumber": "123123123"
      },
      {
        "type": "Billing",
        "accountNumber": "1122334455",
        "routingNumber": "123123123"
      }
    ]
  },
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

---

##### PUT Update

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>`

To update a Bank Account, you have to provide the ID of the Bank Account you want to update:

```json
{
  "processing": {
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "221221331331",
        "routingNumber": "123123123"
      }
    ]
  }
}
```

**Response: Update for Processing** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": "221221331331",
      "routingNumber": "123123123"
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "221221331331",
        "routingNumber": "123123123"
      }
    ],
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "Yes",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "amex": {
        "optBlue": "Yes",
        "esa": ""
      },
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": null,
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

**Response: Update for ACH** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "ACH",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": null,
  "ach": {
    "bank": {
      "accountNumber": "221221331331",
      "routingNumber": "123123123"
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "221221331331",
        "routingNumber": "123123123"
      }
    ]
  },
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

---

##### PUT Change

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>/processing`

In the case, a Boarding Application has multiple Bank Accounts assigned and you want to switch to a single Bank Account, you can use the following request

**Keep in mind that if you switch from multiple Bank Accounts to using a single Bank Account with the type "All", the other Bank Account types will be deleted**

```json
{
  "banks": [
    {
      "type": "All",
      "accountNumber": "1122334412",
      "routingNumber": "123123123"
    }
  ]
}
```

**Response: Change for Processing** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": {
    "bank": {
      "accountNumber": "1122334412",
      "routingNumber": "123123123"
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "1122334412",
        "routingNumber": "123123123"
      }
    ],
    "volumes": {
      "monthlyTransactionAmount": null,
      "avgTransactionAmount": null,
      "maxTransactionAmount": null
    },
    "sales": {
      "swiped": null,
      "mail": null,
      "internet": null
    },
    "alreadyProcessing": {
      "isProcessing": "No",
      "processor": null
    },
    "terminated": {
      "isTerminated": null,
      "description": null
    },
    "customers": {
      "type": {
        "individual": null,
        "business": null,
        "government": null
      },
      "location": {
        "local": null,
        "national": null,
        "international": null
      }
    },
    "fulfillmentPolicy": {
      "fulfillment": null,
      "fulfillmentOther": null,
      "delivery": null,
      "deliveryOther": null
    },
    "recurringPayments": {
      "hasRecurring": "No",
      "description": null
    },
    "intendedUsage": {
      "creditCards": "Yes",
      "pinDebit": "No",
      "ebt": "No",
      "fns": null,
      "amex": {
        "optBlue": "Yes",
        "esa": ""
      },
      "notes": null
    },
    "seasonalBusiness": {
      "isSeasonal": "No",
      "months": []
    },
    "inventory": {
      "onSite": "No",
      "offSite": "No",
      "offSiteAddress": null,
      "thirdParty": "No",
      "serviceOnly": "No"
    },
    "retailLocation": null,
    "externalFulfillment": "No",
    "customerCharged": null,
    "equipmentUsed": null,
    "advertise": null,
    "refundPolicy": null,
    "feeSchedule": {
      "fees": [
        {
          "id": 19321,
          "type": {
            "id": 1
          },
          "value": "1.00001"
        },
        {
          "id": 19322,
          "type": {
            "id": 2
          },
          "value": "0.00002"
        },
        {
          "id": 19323,
          "type": {
            "id": 3
          },
          "value": "0.00003"
        },
        {
          "id": 19324,
          "type": {
            "id": 4
          },
          "value": "0.00004"
        },
        {
          "id": 19325,
          "type": {
            "id": 5
          },
          "value": "0.00005"
        },
        {
          "id": 19326,
          "type": {
            "id": 6
          },
          "value": "0.00000"
        },
        {
          "id": 19327,
          "type": {
            "id": 7
          },
          "value": "0.00000"
        },
        {
          "id": 19328,
          "type": {
            "id": 8
          },
          "value": "0.00000"
        },
        {
          "id": 19329,
          "type": {
            "id": 9
          },
          "value": "0.00000"
        },
        {
          "id": 19330,
          "type": {
            "id": 10
          },
          "value": "0.00000"
        },
        {
          "id": 19331,
          "type": {
            "id": 11
          },
          "value": "0.00000"
        },
        {
          "id": 19332,
          "type": {
            "id": 12
          },
          "value": "0.00000"
        },
        {
          "id": 19333,
          "type": {
            "id": 13
          },
          "value": "0.00000"
        },
        {
          "id": 19334,
          "type": {
            "id": 14
          },
          "value": "0.00000"
        },
        {
          "id": 19335,
          "type": {
            "id": 15
          },
          "value": "0.00000"
        },
        {
          "id": 19336,
          "type": {
            "id": 16
          },
          "value": "0.00000"
        },
        {
          "id": 19337,
          "type": {
            "id": 17
          },
          "value": "0.00000"
        },
        {
          "id": 19338,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19339,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19340,
          "type": {
            "id": 18
          },
          "value": "0.00000"
        },
        {
          "id": 19341,
          "type": {
            "id": 19
          },
          "value": "0.00000"
        },
        {
          "id": 19342,
          "type": {
            "id": 20
          },
          "value": "0.00000"
        },
        {
          "id": 19343,
          "type": {
            "id": 21
          },
          "value": "0.00000"
        },
        {
          "id": 19344,
          "type": {
            "id": 22
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": null,
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

**Response: Change for ACH** (Status 200)

```json
{
  "id": 607,
  "processingMethod": "Acquiring",
  "mcc": null,
  "campaign": {
    "id": 206
  },
  "company": {
    "name": null,
    "type": null,
    "federalTaxId": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    },
    "founded": null
  },
  "dba": {
    "sameAsCompany": "Yes",
    "name": null,
    "address": {
      "street": null,
      "city": null,
      "zip": null,
      "state": {
        "id": null
      },
      "country": {
        "id": 199
      }
    }
  },
  "website": null,
  "serviceDescription": null,
  "mailingAddress": "legal",
  "businessLocation": {
    "buildingType": null,
    "numberOfLocations": null,
    "buildingOwnership": null,
    "areaZoned": null,
    "squareFootage": null
  },
  "customerServiceContact": {
    "phone": null,
    "email": null
  },
  "corporateContact": {
    "phone": null,
    "fax": null,
    "email": null
  },
  "bankruptcy": {
    "hasBankruptcy": null,
    "description": null
  },
  "principals": [
    {
      "id": 739,
      "title": null,
      "name": {
        "first": null,
        "last": null
      },
      "dayOfBirth": null,
      "ssn": null,
      "nationalId": null,
      "nationality": {
        "id": 199
      },
      "driverLicense": {
        "number": null,
        "expiration": null,
        "state": {
          "id": null
        }
      },
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      },
      "phone": null,
      "email": null,
      "ownershipPercentage": null,
      "isManagement": "Yes"
    }
  ],
  "processing": null,
  "ach": {
    "bank": {
      "accountNumber": "1122334412",
      "routingNumber": "123123123"
    },
    "banks": [
      {
        "id": 1,
        "type": "All",
        "accountNumber": "1122334412",
        "routingNumber": "123123123"
      }
    ]
  },
  "documents": [],
  "agent": {
    "id": 14
  },
  "signature": {
    "status": "Unsigned",
    "via": null
  },
  "auto": {
    "sign": "Yes",
    "underwriting": "No"
  },
  "status": "New",
  "updatedOn": "2023-05-10 11:52:41",
  "createdOn": "2023-05-10 11:52:40"
}
```

---

#### Validate

Use this endpoint to validate your Boarding Application before changing the `status` to Underwriting. 

In doing so you will eliminate status change exception errors and you will make sure there is no missing required information in the Boarding Application.

##### GET Validate a Boarding Application

`GET https://dashboard.maverickpayments.com/api/boarding-application/386/validate`

Validate Boarding Application with `id` 386

**Response: Validate a Boarding Application** (Status 422)

```json
{
  "principals[497]dayOfBirth": "cannot be blank.",
  "principals[498]dayOfBirth": "cannot be blank."
}
```

---

#### URL

You can get the Boarding Application URL to send out for merchant completion via our online web interface form.

Utilizing this endpoint we will return the URL that can be used to fill in all required information.

##### GET GET URL of Boarding Application

`GET https://dashboard.maverickpayments.com/api/boarding-application/608/url`

**Response: GET URL of Boarding Application** (Status 200)

```json
{
  "url": "https://dashboard.maverickpayments.com//dashboard/web/boarding/public/modify?id=608&guest=&token=716baea1-9749-3543-acd7-7dfc3affb40b"
}
```

---

#### Signature

An application needs to be completed with a signature(s) before you can send it to Underwriting for approval and boarding.

There are several ways to achieve signing of the application.

- Using our E-sign. Here you can either manually request an e-signature or use our [Boarding Application Automation](#d0bbcbe7-aab5-4e95-83e9-82e75543e0b7) options.
- Manually Sign, by uploading a signed boarding application pdf with a wet signature.
- Using an external e-sign service. Here you will need to upload the externally signed pdf and supporting documents and information such as the IP of the signor/s.

##### Request E-sign

When manually requesting e-signing we initiate an email to all the principals on the application with a link to our online eSign section.

> 
**IMPORTANT** Keep in mind that before initiating a signature request the Boarding Application needs to be fully completed with all the required field. You can always use our **Validate** endpoint for verification.

##### PUT Request Signature

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>/request-signature`

**Response: Request Signature** (Status 200)

```json
[]
```

---

##### Embed E-sign

You can use this functionality to embed our proprietary e-sign in your workflow.

> 
**INPORTANT:** It is important to know that this functionality is applicable only on applications that have one principal owner, otherwise, use the standard **Request E-sign** endpoint. 

To use this feature, the following steps need to be performed.

- The following script must be added to the head of your page where you have integrated the boarding application process.

<script src="https://dashboard.maverickpayments.com/js/boarding-application/signature.js"></script>

2. Create a PUT request to the following URL

https://dashboard.maverickpayments.com/api/boarding-application/<id>/request-signature/embed

This will return a JSON containing domain, signature.id and a signature.token

> 
**IMPORTANT:** Before generating an embeded e-sign request it is always recommended to use our **Validate** endpoint to verify that all required application fields are filled, otherwise you won't be able to sign the application and will be presented with a validation error. 

3. You need to implement the function from the library that is being loaded in step 1 to create the popup modal window. The function can be loaded on different events, **click**, **submit**, **change**, etc. based on your preference. The function has two parameters. The first is the JSON that you get from step 2, and the second is a callback function.

The callback function is something that you need to create based on your preferences. There you can decide whether to have a redirect to your success pages with the signature parameter included in it or some other action.

Here is what to expect as data for success in the callback function

{
    event: "sign",
    boardingApplication: {
        id: 1
    },
    principal: {
        id : 1,
        name: {
            first: "John",
            last: "Wick"
        }
    },
    sign: {
        id: 1,
        status: "Signed"
    }
}

If an e-sign is rejected in the above example the `sign.status`= **Rejected**

If there are any errors in the callback you will receive the following data

{
    event: "exception",
    name: "Bad Request",
    message: "Wrong email",
    code: 400,
    status: 400
}

Take a look at some examples in the navigation bar that we have created for you on how to integrate and embed e-sign with different flows for callback function

##### Embeded E-sign Example Flow 1

In the below flow, we will show you how to initiate the popup module and perform a callback function with a redirect once the application is signed.

- First, we will load the necessary script library in the head of our page where we have integrated the boarding application process.

<script src="https://dashboard.maverickpayments.com/js/boarding-application/signature.js"></script>

2. After that we will request the necessary signature info from our embed e-sing endpoint.

3. For this example we will create a simple button at the end of our boarding application with the title "Sign Here" and a redirect to a page after the signing process is complete:

Create an example function called **signFunction**:

function signFunction() {
    let boardingApplicationSignature = new BoardingApplicationSignature;
    boardingApplicationSignature.open({
        "id": 10,
        "token": "130bb9ce-2151-4e01-8952-52e815c6d444",
        "domain": "dashboard.example.com"
    }, function(data) {
        window.location="https:\/\/example.com?data="+JSON.stringify(data);
    })
}

And the button:

<button onclick="signFunction()">Sign here</button>

When the button is clicked a modular popup will show with an iframe of our e-sing page. If all the required application fields are filled in and a signature is applied we will redirect to example.com with the following data:

https://example.com?data={"event":"sign","boardingApplication":{"id":1},"principal":{"id":1,"name":{"first":"Test","last":"Test"}},"sign":{"id":9,"status":"Signed"}}

However, if there are validation errors we will redirect to example.com with the following data.

https://www.example.com/?data={"event":"exception","name":"Bad%20Request","message":"The%20requested%20Boarding%20Application%20Signing%20Request%20has%20been%20rejected.","code":400,"status":400}

##### Embeded E-sign Example Flow 2

In the below flow, we will show you how to initiate a popup module window and close it after you get an e-sign event.

- First, we will load the necessary script library in the head of our page where we have integrated the boarding application process.

<script src="https://dashboard.maverickpayments.com/js/boarding-application/signature.js"></script>

2. After that we will request the necessary signature info from our embed e-sign endpoint.

3. For this example we will create a simple button at the end of our boarding application with the title "Sign Here" and close it after we get an e-sign event, we put a small delay as well on the close event but that is something you can exclude if needed.

Create an example function called **signFunction**:

function signFunction() {
    let boardingApplicationSignature = new BoardingApplicationSignature;
    boardingApplicationSignature.open({
        "id": 10,
        "token": "130bb9ce-2151-4e01-8952-52e815c6d444",
        "domain": "dashboard.example.com"
    }, function (data) {
        setTimeout(function() {
            boardingApplicationSignature.close();
        }, 2000);
    })
}

And the button:

<button onclick="signFunction()">Sign here</button>

When the button is clicked a modular popup will show with an iframe of our e-sign page. If all the required application fields are filled in and a signature is applied we will close the popup

##### PUT Request Embed

`PUT https://dashboard.maverickpayments.com/api/boarding-application/<id>/request-signature/embed`

**Response: Request Signature** (Status 200)

```json
{
  "id": 9322,
  "token": "fbdd34b9-7f78-406a-8584-8cb6370689c9",
  "domain": "dashboard.example.com"
}
```

---

##### Manually Signing

An application can be manually signed via the API. Before sending a manual signing request, the signed PDF must be uploaded to the system via the **[Attachment Temporary Upload-API]**

##### POST Manual Sign

`POST https://dashboard.maverickpayments.com/api/boarding-application/<id>/sign/manual`

`An application can be manually signed via the API. Before sending a manual signing request, the signed PDF must be uploaded to the system via the [Attachment Upload API]

`

**Response: Manual Sign** (Status 200)

---

##### External eSign Signing

An application can be signed with an external e-Signature via the API. Before sending the signing request, you need to upload the externally signed PDF via the **[Attachment Temporary Upload-API]**

> 
**IMPORTANT** Keep in mind that you will need to provide the externally signed documents and ip information for all the principals listed as signors on the Boarding Application

##### POST External eSign

`POST https://dashboard.maverickpayments.com/api/boarding-application/233/sign/external`

`An application can be manually signed via the API. Before sending a manual signing request, the signed PDF must be uploaded to the system via the [Attachment Upload API]

`

```
{
    "signedBoardingApplication": <uploadedAttachmentId>,
    "signingCertificate": {
        "<principalId>": <uploadedAttachmentId>
    },
    "documentType": "Acquiring",
    "ip": {
        "<principalId>": "192.158.1.38",
        "<principalId>": "192.158.1.39"
    }
}
```

---

#### Automation

We offer Boarding Application automation to streamline some of the processes where needed. At this point there are two options, **AutoSign** and **AutoUnderwriting**.

##### AutoSign

Enabling this option will trigger the eSign section of the online application after all the required fields from the other sections have been completed.

> 
**NOTE** If you feel confident that all the information will be filled correctly on a Boarding Application we always encourage you to use this automation as it will speed up the approval process.

##### PUT Set AutoSign

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/auto-sign/Yes`

**Response: Set AutoSign** (Status 200)

```json
[]
```

---

##### AutoUnderwriting

Enabling this option will trigger the eSign section of the online Boarding Application and after the application is signed its status will automatically change to **Underwriting**.

> 
**NOTE** If you feel confident that all the information will be filled correctly on a Boarding Application we always encourage you to use this automation as it will speed up the approval process.

##### PUT Set AutoUnderwriting

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/auto-underwriting/Yes`

**Response: Set AutoUnderwriting** (Status 200)

```json
[]
```

---

#### Status

In order to initiate the approval process of a Boarding Application its status needs to be changed to Underwriting. 

This can be achieved either using the Automation options or by manually changing the status of the application.

##### PUT Set status to Underwriting

`PUT https://dashboard.maverickpayments.com/api/boarding-application/608/status/Underwriting`

**Response: Set status to Underwriting** (Status 200)

```json
[]
```

---

#### Notes

By utilizing this endpoint you can read all notes associated with the Boarding Application. During the underwriting process, additional information may be requested and this is the endpoint to read all the notes from our Underwriting team.

Notes Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the Boarding Application Note | Integer | Yes | No | Yes |
| note | Content of the note | String | No | Yes | No |
| user | The user who create the note | String | No | No | Yes |
| notification | Notification for the added note Yes No | ENUM | No | Yes | No |
| updatedOn | Date and Time of last update on the application note | Datetime | Yes | No | Yes |
| createdOn | Date and Time when the application note was created | Datetime | Yes | No | Yes |
You can do the following:

- List all notes for a specific Boarding Application
- Create a note for a specific Boarding Application

##### GET List

`GET https://dashboard.maverickpayments.com/api/boarding-application/608/notes`

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 740,
      "note": "<strong>Duplicate</strong>: Duplicate information found on this application.",
      "user": false,
      "notification": "No",
      "updatedOn": "2023-05-11 15:50:02",
      "createdOn": "2023-05-11 15:50:02"
    },
    {
      "id": 63,
      "note": "A Funding Period for <strong>TwoBusinessDays</strong> has been requested.<br />\n<br />\nA Discount Period for <strong>Daily</strong> has been requested.",
      "user": false,
      "notification": "Yes",
      "updatedOn": "2020-02-19 15:27:56",
      "createdOn": "2020-02-19 15:27:56"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/136/notes?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/136/notes?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/136/notes?page=1"
    }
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

##### POST Create

`POST https://dashboard.maverickpayments.com/api/boarding-application/608/note`

Create a note for Boarding Application with `id` 608 and send a notification to the appropriate department

```json
{
  "note": "I will send the needed information ASAP",
  "notification": "Yes"
}
```

**Response: Create** (Status 200)

```json
{
  "id": "149",
  "note": "I will send the needed information ASAP",
  "user": {
    "id": "14",
    "name": "Demo Outside Agent",
    "email": "demo-agent@email.com"
  },
  "notification": "Yes",
  "updatedOn": "2021-10-06 15:09:39",
  "createdOn": "2021-10-06 15:09:39"
}
```

---

#### Forms

By utilizing this endpoint, you can perform several operations with the forms associated with the application.

##### GET List

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/forms`

List all forms for a specific boarding application.

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": "133",
      "type": "Merchant Account Reserve Form",
      "status": "New",
      "createdOn": "2020-11-11 15:43:49",
      "boardingApplication": {
        "id": 1
      },
      "sign": {
        "status": "Unsigned"
      }
    },
    {
      "id": "130",
      "type": "Hemp Seed Products",
      "status": "Approved",
      "createdOn": "2020-11-12 14:18:25",
      "boardingApplication": {
        "id": 1
      },
      "sign": {
        "status": "Signed"
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/1/forms?%2Fapi%2Fboarding-application%2F229456%2Fforms=&page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/1/forms?%2Fapi%2Fboarding-application%2F229456%2Fforms=&page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/boarding-application/1/forms?%2Fapi%2Fboarding-application%2F229456%2Fforms=&page=1"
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

##### GET View

`GET https://dashboard.maverickpayments.com/api/boarding-application/<boardingApplicationId>/form/<formId>`

View a specific Form for a specific Boarding Application.

**Response: View** (Status 200)

```
{
    "id": 1,
    "type": "Marketing Practices",
    "status": "Approved",
    "createdOn": "2020-11-12 14:18:25",
    "boardingApplication": {
        "id": 1
    },
    "sign": {
        "status": "Signed",
        "via": null,
    },
    "attachment": {
        "documentId": 111111,
        "certificateId": 222222
    }
}
```

---

##### GET Download Signed Document

`GET https://dashboard.maverickpayments.com/api/boarding-application/<boardingApplicationId>/form/<formId>/download/<type>`

Once a boarding application form has been signed, you can utilize this endpoint to download the signed documents.

| Type | Description |
| --- | --- |
| all | This will download all signed related documents in a zip file |
| document | The form document pdf |
| certificate | The e-signed certificate pdf |
Download all signed documents for the form with `ID` 1 of the boarding application with `ID` 1.

**Response: Download Signed Document** (Status 200)

```
Return zip file.
```

---

#### Underwriting Results

While a boarding application is in `Underwriting` Status multiple checks are performed to determine if all the provided data is valid. Sometimes some of those checks may not pass or may raise warning flags in our system. In those cases additional information from the agent will be required regarding the merchant.

From the response you can get an overview of which check has passed and in some cases which have not. Also the response will always contain a list of required documents specific to that boarding application together with a flag indicating if that document is already provided.  

> 
Keep in mind that the required documents are just an example. For different boarding application different document types may be required. However the structure is always the same.

##### GET Checks

`GET https://dashboard.maverickpayments.com/api/boarding-application/<id>/checks`

To track and review those checks you can utilise this endpoint.

**Response: Checks** (Status N/A)

```json
{
  "MasterCardMatch": {
    "pass": null,
    "actionRequired": false
  },
  "Credit": {
    "equifax": [
      {
        "owner": "N/A",
        "pass": false,
        "actionRequired": "Review Needed"
      }
    ]
  },
  "OFAC": {
    "TINCheck": {
      "pass": null,
      "actionRequired": false
    }
  },
  "BankValidation": {
    "plaid": [
      {
        "bankRoutingNumber": "091311229",
        "bankAccountNumber": "202*********",
        "pass": true,
        "actionRequired": false
      },
      {
        "bankRoutingNumber": "071311229",
        "bankAccountNumber": "207*********",
        "pass": true,
        "actionRequired": false
      }
    ],
    "gAuth": {
      "pass": null,
      "actionRequired": false
    }
  },
  "IdentityVerification": {
    "GIdentityBusiness": {
      "pass": null,
      "actionRequired": false
    },
    "GIdentityPersonal": {
      "pass": null,
      "actionRequired": false
    },
    "TINCheck": {
      "pass": null,
      "actionRequired": false
    }
  },
  "Website": {
    "G2": {
      "pass": null,
      "actionRequired": false
    },
    "Keywords": {
      "pass": null,
      "actionRequired": false
    }
  },
  "RequiredDocuments": [
    {
      "name": "Voided Check",
      "description": null,
      "uploaded": true
    },
    {
      "name": "Driver License",
      "description": null,
      "uploaded": false
    },
    {
      "name": "Corporation Documents",
      "description": "Please categorize as a corporation document, which can include articles of incorporation.",
      "uploaded": true
    },
    {
      "name": "A sample payment authorization form, phone script, detailed list of products/services, agreement between you and the customer, etc.",
      "description": "Please categorize as a Mail/Phone Document",
      "uploaded": true
    },
    {
      "name": "A picture of your inventory to validate proper inventory on-hand",
      "description": null,
      "uploaded": true
    }
  ]
}
```

---

### Merchants

This endpoint is used to view all Merchant account related inforamtion.

Merchants Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the DBA record | Integer | Yes | No | Yes |
| name | Name of the DBA | String | Yes | No | Yes |
| principals | List of principals and details | Object | No | No | Yes |
| principals.name | Name Object | Object | No | No | Yes |
| principals.name.first | First Name | String | No | No | Yes |
| principals.name.last | Last Name | String | No | No | Yes |
| principals.isSigner | Yes, No(If this is the individual you want to list as signer) | ENUM | No | No | Yes |
| principals.isPersonalGuarantee | Yes, No(If this is the individual you want to list as guarantee) | ENUM | No | No | Yes |
| principals.ownershipPercentage | Percentage of ownership | Integer | No | No | Yes |
| dbas | List of DBA's and details | Object | No | No | Yes |
| dbas.id | Unique ID of the DBA record | Integer | No | No | Yes |
| dbas.name | Name of the DBA | String | No | No | Yes |
| dbas.address | Object | Object | No | No | Yes |
| dbas.address.street | Street | String | No | No | Yes |
| dbas.address.city | City | String | No | No | Yes |
| dbas.address.zip | Zip code | String | No | No | Yes |
| dbas.address.state | Object | Object | No | No | Yes |
| dbas.address.state.id | State ID | String | No | No | Yes |
| dbas.address.country | Object | Object | No | No | Yes |
| dbas.address.country.id | Country ID | String | No | No | Yes |
| dbas.customerServiceContact | Object | Object | No | No | Yes |
| dbas.customerServiceContact.phone | Customer service phone number | String | No | No | Yes |
| dbas.customerServiceContact.email | Customer service email | String | No | No | Yes |
| dbas.mcc | Merchant Category Code | String | No | No | Yes |
| dbas.processing | Object | Object | No | No | Yes |
| dbas.processing.mid | Merchant Identification Number | String | No | No | Yes |
| dbas.processing.bank | Bank Details | Object | No | No | Yes |
| dbas.processing.bank.accountNumber | The Bank Account Number | String | No | No | Yes |
| dbas.processing.bank.routingNumber | The Bank Routing Number | String | No | No | Yes |
| dbas.processing.banks | Bank Details | Object | No | No | Yes |
| dbas.processing.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| dbas.processing.banks.type | The Bank Account type All, Debits, Deposits | ENUM | No | No | Yes |
| dbas.processing.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| dbas.processing.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| dbas.processing.riskLevel | Risk Level Low Eligible, LowNonEligible, Moderate, High | ENUM | Yes | No | Yes |
| dbas.processing.status | Status Approved, Live, Inactive, Closed | ENUM | No | No | Yes |
| dbas.processing.boardedOn | Date and Time when the DBA was created | Datetime | No | No | Yes |
| dbas.processing.closedOn | Date and Time when the DBA was closed | Datetime | No | No | Yes |
| dbas.processing.volumes | Object | Object | No | No | Yes |
| dbas.processing.volumes.monthlyTransactionAmount | Monthly Volume | Integer | No | No | Yes |
| dbas.processing.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | No | Yes |
| dbas.processing.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | No | Yes |
| dbas.processing.sales | Object | Object | No | No | Yes |
| dbas.processing.sales.swiped | Percentage of card-present transactions | Integer | No | No | Yes |
| dbas.processing.sales.mail | Percentage of mail/phone card not present transactions | Integer | No | No | Yes |
| dbas.processing.sales.internet | Percentage of internet/eCommerce card not present transactions | Integer | No | No | Yes |
| dbas.processing.feeSchedule | Object | Object | No | No | Yes |
| dbas.processing.feeSchedule.fees | Fee Object | Object | No | No | Yes |
| dbas.processing.feeSchedule.fees.id | Identifier of Fee | String | No | No | Yes |
| dbas.processing.feeSchedule.fees.type | Fee Type Object | Object | No | No | Yes |
| dbas.processing.feeSchedule.fees.type.id | Identifier of fee types | String | No | No | Yes |
| dbas.processing.feeSchedule.fees.value | Fee Amount | String | No | No | Yes |
| dbas.processing.feeSchedule.note | Fee Note | String | No | No | Yes |
| dbas.ach | Object | Object | No | No | Yes |
| dbas.ach.id | Identification Number | String | No | No | Yes |
| dbas.ach.bank | Bank Details | Object | No | No | Yes |
| dbas.ach.bank.accountNumber | The Bank Account Number | String | No | No | Yes |
| dbas.ach.bank.routingNumber | The Bank Routing Number | String | No | No | Yes |
| dbas.ach.banks | Bank Details | Object | No | No | Yes |
| dbas.ach.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| dbas.ach.banks.type | The Bank Account type All, Debits, Credits, Billing | ENUM | No | No | Yes |
| dbas.ach.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| dbas.ach.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| dbas.ach.riskLevel | Risk Level Low, High | ENUM | Yes | No | Yes |
| dbas.ach.status | Status Approved, Live, Inactive, Closed | ENUM | No | No | Yes |
| dbas.ach.boardedOn | Date and Time when the DBA was created | Datetime | No | No | Yes |
| dbas.ach.closedOn | Date and Time when the DBA was closed | Datetime | No | No | Yes |
| dbas.ach.volumes | Object | Object | No | No | Yes |
| dbas.ach.monthlyTransactions | Number Of Monthly Transactions | Integer | No | No | Yes |
| dbas.ach.volumes.avgMonthlyTransactionAmount | Monthly Volume | Integer | No | No | Yes |
| dbas.ach.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | No | Yes |
| dbas.ach.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | No | Yes |
| dbas.ach.volumes.monthlyReturn | Monthly Return | Integer | No | No | Yes |
| dbas.ach.feeSchedule | Object | Object | No | No | Yes |
| dbas.ach.feeSchedule.fees | Fee Object | Object | No | No | Yes |
| dbas.ach.feeSchedule.fees.id | Identifier of Fee | String | No | No | Yes |
| dbas.ach.feeSchedule.fees.type | Fee Type Object | Object | No | No | Yes |
| dbas.ach.feeSchedule.fees.type.id | Identifier of fee types | String | No | No | Yes |
| dbas.ach.feeSchedule.fees.value | Fee Amount | String | No | No | Yes |
| dbas.ach.feeSchedule.note | Fee Note | String | No | No | Yes |

#### Terminals

By utilizing this endpoint you can read all terminal/s related information for a specific merchant.

Terminal Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique system ID of the terminal | Integer | Yes | No | Yes |
| dba | DBA Object | Object | No | No | Yes |
| dba.id | Unique ID of the DBA record | Integer | Yes | No | Yes |
| dba.name | Merchant DBA | String | No | No | Yes |
| merchant | Merchant Object | Integer | No | No | Yes |
| merchant.id | Unique ID of the merchant | Integer | Yes | No | Yes |
| merchant.name | Merchant Legal name | String | No | No | Yes |
| name | A name assigned to the merchant terminal | String | Yes | No | Yes |
| tid | Terminal Identification Number | Integer | Yes | No | Yes |
| vNumber | Vital Service Number – Terminal Identifier | String | Yes | No | Yes |
| gateway | Getaway Object | Object | No | No | Yes |
| gateway.provider | The gateway provider - Internal Other | ENUM | No | No | Yes |
| gateway.activatedOn | Date of activation | Datetime | No | No | Yes |
| gateway.3DsStatus | 3Ds terminal configuration Unavailable Optional Required | ENUM | No | No | Yes |
| feeTerminalId | ID of the fee terminal | Integer | No | No | Yes |
| website | Website | String | No | No | Yes |
| note | Notes on the terminal written by Underwriting | String | No | No | Yes |
| cardTypes | Card Types Object | Object | No | No | Yes |
| cardTypes.acceptVisa | Configured to accept Visa Yes No | ENUM | No | No | Yes |
| cardTypes.acceptMastercard | Configured to accept Mastercard Yes No | ENUM | No | No | Yes |
| cardTypes.acceptDiscover | Configured to accept Discover Yes No | ENUM | No | No | Yes |
| cardTypes.acceptAmericanExpress | Configured to accept AmericanExpress Yes No | ENUM | No | No | Yes |
| cardTypes.acceptPinDebit | Configured to accept PinDebit Yes No | ENUM | No | No | Yes |
| cardTypes.acceptEbt | Configured to accept Ebt Yes No | ENUM | No | No | Yes |
| cardTypes.acceptGiftCard | Configured to accept GiftCard Yes No | ENUM | No | No | Yes |
| chain | A six-digit number that identifies a merchant's chain of locations or stores | Integer | No | No | Yes |
| agentBank | A six-digit number identifying the processing bank | Integer | No | No | Yes |
| storeNumber | A four-digit number that identifies a terminals location at the merchant site | Integer | No | No | Yes |
| locationNumber | A five digit number that identifies the store location. Start with 00001 | String | No | No | Yes |
| createdOn | Date and Time of creation | Datetime | No | No | Yes |

##### GET List Terminals

`GET https://dashboard.maverickpayments.com/api/terminals`

List all terminals with their associated `merchant.id` and `dba.id`

**Response: List Terminals** (Status N/A)

```json
{
  "items": [
    {
      "id": 1,
      "name": "ACME Corporation",
      "principals": [
        {
          "id": 12,
          "name": {
            "first": "Elmer",
            "last": "Fudd"
          },
          "isSigner": "Yes",
          "isPersonalGuarantee": "Yes",
          "ownershipPercentage": 100
        }
      ],
      "dbas": [
        {
          "id": 14,
          "name": "ACME",
          "address": {
            "street": null,
            "city": null,
            "zip": null,
            "state": [
              null
            ],
            "country": [
              199
            ]
          },
          "customerServiceContact": {
            "phone": "+1 818-707-1234",
            "email": "email@email.com"
          },
          "processing": {
            "id": 4,
            "mid": 1231231231231312,
            "bank": {
              "name": "Axiom Bank",
              "accountNumber": "8888"
            },
            "mcc": "5899",
            "riskLevel": "Low",
            "status": "Live",
            "boardedOn": "2020-11-27 11:59:26",
            "volumes": {
              "monthlyTransactionAmount": 1000,
              "avgTransactionAmount": 10,
              "maxTransactionAmount": 100
            },
            "sales": {
              "swiped": 70,
              "mail": 30,
              "internet": 0
            },
            "feeSchedule": {
              "fees": [
                {
                  "id": 49,
                  "type": {
                    "id": 1
                  },
                  "value": "0.00000"
                },
                {
                  "id": 50,
                  "type": {
                    "id": 2
                  },
                  "value": "0.00000"
                },
                {
                  "id": 51,
                  "type": {
                    "id": 3
                  },
                  "value": "0.00000"
                },
                {
                  "id": 52,
                  "type": {
                    "id": 4
                  },
                  "value": "0.00000"
                },
                {
                  "id": 53,
                  "type": {
                    "id": 5
                  },
                  "value": "0.00000"
                },
                {
                  "id": 54,
                  "type": {
                    "id": 6
                  },
                  "value": "0.00000"
                },
                {
                  "id": 55,
                  "type": {
                    "id": 7
                  },
                  "value": "0.75000"
                },
                {
                  "id": 56,
                  "type": {
                    "id": 8
                  },
                  "value": "0.00000"
                },
                {
                  "id": 57,
                  "type": {
                    "id": 9
                  },
                  "value": "0.00000"
                },
                {
                  "id": 58,
                  "type": {
                    "id": 10
                  },
                  "value": "0.00000"
                },
                {
                  "id": 59,
                  "type": {
                    "id": 11
                  },
                  "value": "5.00000"
                },
                {
                  "id": 60,
                  "type": {
                    "id": 12
                  },
                  "value": "25.00000"
                },
                {
                  "id": 61,
                  "type": {
                    "id": 13
                  },
                  "value": "0.00000"
                },
                {
                  "id": 62,
                  "type": {
                    "id": 14
                  },
                  "value": "0.00000"
                },
                {
                  "id": 63,
                  "type": {
                    "id": 15
                  },
                  "value": "0.05000"
                },
                {
                  "id": 64,
                  "type": {
                    "id": 16
                  },
                  "value": "35.00000"
                },
                {
                  "id": 65,
                  "type": {
                    "id": 17
                  },
                  "value": "5.00000"
                },
                {
                  "id": 66,
                  "type": {
                    "id": 18
                  },
                  "value": "0.00000"
                },
                {
                  "id": 67,
                  "type": {
                    "id": 18
                  },
                  "value": "0.00000"
                },
                {
                  "id": 68,
                  "type": {
                    "id": 18
                  },
                  "value": "0.00000"
                },
                {
                  "id": 69,
                  "type": {
                    "id": 19
                  },
                  "value": "0.00000"
                },
                {
                  "id": 70,
                  "type": {
                    "id": 20
                  },
                  "value": "0.00000"
                },
                {
                  "id": 71,
                  "type": {
                    "id": 21
                  },
                  "value": "0.00000"
                },
                {
                  "id": 72,
                  "type": {
                    "id": 22
                  },
                  "value": "0.00000"
                }
              ],
              "note": null
            }
          },
          "ach": {
            "id": 13,
            "bank": {
              "name": "Mufg Union Bank, NA",
              "accountNumber": "123456"
            },
            "riskLevel": "Low",
            "status": "Inactive",
            "boardedOn": "2020-11-27 11:59:26",
            "volumes": {
              "monthlyTransactions": 100,
              "avgMonthlyTransactionAmount": 10,
              "avgTransactionAmount": 100,
              "maxTransactionAmount": 1000
            },
            "feeSchedule": {
              "fees": [
                {
                  "id": 145,
                  "type": {
                    "id": 25
                  },
                  "value": "0.00000"
                },
                {
                  "id": 146,
                  "type": {
                    "id": 26
                  },
                  "value": "0.00000"
                },
                {
                  "id": 147,
                  "type": {
                    "id": 27
                  },
                  "value": "0.00000"
                },
                {
                  "id": 148,
                  "type": {
                    "id": 28
                  },
                  "value": "0.00000"
                },
                {
                  "id": 149,
                  "type": {
                    "id": 29
                  },
                  "value": "0.00000"
                },
                {
                  "id": 150,
                  "type": {
                    "id": 30
                  },
                  "value": "0.00000"
                },
                {
                  "id": 151,
                  "type": {
                    "id": 31
                  },
                  "value": "0.00000"
                },
                {
                  "id": 152,
                  "type": {
                    "id": 32
                  },
                  "value": "0.00000"
                },
                {
                  "id": 153,
                  "type": {
                    "id": 33
                  },
                  "value": "0.00000"
                },
                {
                  "id": 154,
                  "type": {
                    "id": 35
                  },
                  "value": "0.00000"
                },
                {
                  "id": 155,
                  "type": {
                    "id": 35
                  },
                  "value": "0.00000"
                },
                {
                  "id": 156,
                  "type": {
                    "id": 35
                  },
                  "value": "0.00000"
                }
              ],
              "note": null
            }
          }
        }
      ]
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/merchant?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/merchant?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/merchant?page=1"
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

##### GET View a specific Terminal

`GET https://dashboard.maverickpayments.com/api/terminal/<id>`

**Response: View a specific Terminal** (Status 200)

```
{
    "id": "1",
    "dba": {
        "id": "1",
        "name": "ACME"
    },
    "merchant": {
        "id": "1",
        "name": "ACME Corporation"
    },
    "name": "ACME Terminal",
    "tid": 7000,
    "vNumber": "123456",
    "gateway": {
        "provider": "Other",
        "activatedOn": "2021-10-11 05:08:18",
        "3DsStatus": "Unavailable"
    },
    "feeTerminalId": null,
    "website": "https://www.example.com",
    "note": "Demo note",
    "cardTypes": {
        "acceptVisa": "No",
        "acceptMastercard": "No",
        "acceptDiscover": "No",
        "acceptAmericanExpress": "No",
        "acceptPinDebit": "No",
        "acceptEbt": "No",
        "acceptGiftCard": "No"
    },
    "chain": "4",
    "agentBank": "4",
    "storeNumber": "0001",
    "locationNumber": "00001"
    "createdOn": "2019-02-06 13:55:35",
}
```

---

##### GET VAR Sheet

`GET https://dashboard.maverickpayments.com/api/terminal/<id>/var-download`

By utilizing this endpoint you can download a pdf file containing the terminal information, also known as VAR Sheet.

---

##### GET VAR View

`GET https://dashboard.maverickpayments.com/api/terminal/<id>/var-list`

By utilizing this endpoint you can view VAR sheet data for a specific terminal

**Response: VAR View** (Status 200)

```json
{
  "streetAddress": "123 Oakmound Road",
  "city": "Chicago",
  "state": "Illinois",
  "zip": "71101",
  "customerServicePhone": "+1 234-555-5555",
  "merchantNumber": "111122223333",
  "mcc": "5814",
  "bin": 494306,
  "vNumber": "V8888811",
  "approvedMonthlyVolume": "$25,000.00"
}
```

---

#### GET List Merchants

`GET https://dashboard.maverickpayments.com/api/merchant`

**Response: List Merchants** (Status 200)

---

### DBA

This endpoint is used to view all Merchant DBA related information.

DBA Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the DBA record | Integer | No | No | Yes |
| name | Name of the DBA | String | No | No | Yes |
| address | Object | Object | No | No | Yes |
| address.street | Street | String | No | No | Yes |
| address.city | City | String | No | No | Yes |
| address.zip | Zip code | String | No | No | Yes |
| address.state | Object | Object | No | No | Yes |
| address.state.id | State ID | String | No | No | Yes |
| address.country | Object | Object | No | No | Yes |
| address.country.id | Country ID | String | No | No | Yes |
| customerServiceContact | Object | Object | No | No | Yes |
| customerServiceContact.phone | Customer service phone number | String | No | No | Yes |
| customerServiceContact.email | Customer service email | String | No | No | Yes |
| mcc | Merchant Category Code | String | No | No | Yes |
| processing | Object | Object | No | No | Yes |
| processing.id | Unique ID of the Merchant Account record | Integer | No | No | Yes |
| processing.mid | Merchant Identification Number | Integer | Yes | No | Yes |
| processing.bank | Bank Details | Object | No | No | Yes |
| processing.bank.accountNumber | The Bank Account Number | String | No | No | Yes |
| processing.bank.routingNumber | The Bank Routing Number | String | No | No | Yes |
| processing.banks | Bank Details | Object | No | No | Yes |
| processing.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| processing.banks.type | The Bank Account type All, Debits, Deposits | ENUM | No | No | Yes |
| processing.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| processing.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| processing.riskLevel | Risk Level Low Eligible, LowNonEligible, Moderate, High | ENUM | Yes | No | Yes |
| processing.status | Status Approved, Live, Inactive, Closed | ENUM | Yes | No | Yes |
| processing.boardedOn | Date and Time when the DBA was created | Datetime | No | No | Yes |
| processing.closedOn | Date and Time when the DBA was closed | Datetime | No | No | Yes |
| processing.volumes | Object | Object | No | No | Yes |
| processing.volumes.monthlyTransactionAmount | Monthly Volume | Integer | No | No | Yes |
| processing.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | No | Yes |
| processing.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | No | Yes |
| processing.sales | Object | Object | No | No | Yes |
| processing.sales.swiped | Percentage of card-present transactions | Integer | No | No | Yes |
| processing.sales.mail | Percentage of mail/phone card not present transactions | Integer | No | No | Yes |
| processing.sales.internet | Percentage of internet/eCommerce card not present transactions | Integer | No | No | Yes |
| processing.feeSchedule | Object | Object | No | No | Yes |
| processing.feeSchedule.fees | Fee Object | Object | No | No | Yes |
| processing.feeSchedule.fees.id | Identifier of Fee | String | No | No | Yes |
| processing.feeSchedule.fees.type | Fee Type Object | Object | No | No | Yes |
| processing.feeSchedule.fees.type.id | Identifier of fee types | String | No | No | Yes |
| processing.feeSchedule.fees.value | Fee Amount | String | No | No | Yes |
| processing.feeSchedule.note | Fee Note | String | No | No | Yes |
| ach | Object | Object | No | No | Yes |
| ach.id | Identification Number | String | No | No | Yes |
| ach.bank | Bank Details | Object | No | No | Yes |
| ach.bank.accountNumber | The Bank Account Number | String | No | No | Yes |
| ach.bank.routingNumber | The Bank Routing Number | String | No | No | Yes |
| ach.banks | Bank Details | Object | No | No | Yes |
| ach.banks.id | Unique ID of the Bank Account | Integer | No | No | Yes |
| ach.banks.type | The Bank Account type All, Debits, Credits, Billing | ENUM | No | No | Yes |
| ach.banks.bankAccountNumber | The Bank Account Number | String | No | No | Yes |
| ach.banks.bankRoutingNumber | The Bank Routing Number | String | No | No | Yes |
| ach.riskLevel | Risk Level Low, High | ENUM | Yes | No | Yes |
| ach.status | Status Approved, Live, Inactive, Closed | ENUM | Yes | No | Yes |
| ach.boardedOn | Date and Time when the DBA was created | Datetime | No | No | Yes |
| ach.closedOn | Date and Time when the DBA was closed | Datetime | No | No | Yes |
| ach.volumes | Object | Object | No | No | Yes |
| ach.volumes.monthlyTransactions | Number Of Monthly Transactions | Integer | No | No | Yes |
| ach.volumes.avgMonthlyTransactionAmount | Monthly Volume | Integer | No | No | Yes |
| ach.volumes.avgTransactionAmount | Average Transaction Amount | Integer | No | No | Yes |
| ach.volumes.maxTransactionAmount | Max Transaction Amount | Integer | No | No | Yes |
| ach.volumes.monthlyReturn | Monthly Return | Integer | No | No | Yes |
| ach.feeSchedule | Object | Object | No | No | Yes |
| ach.feeSchedule.fees | Fee Object | Object | No | No | Yes |
| ach.feeSchedule.fees.id | Identifier of Fee | String | No | No | Yes |
| ach.feeSchedule.fees.type | Fee Type Object | Object | No | No | Yes |
| ach.feeSchedule.fees.type.id | Identifier of fee types | String | No | No | Yes |
| ach.feeSchedule.fees.value | Fee Amount | String | No | No | Yes |
| ach.feeSchedule.note | Fee Note | String | No | No | Yes |

#### GET List

`GET https://dashboard.maverickpayments.com/api/dba`

Use this endpoint to list all DBAs that you have available.

**Response: List DBAs** (Status 200)

```json
{
  "items": [
    {
      "id": "1",
      "name": "Demo Merchant DBA",
      "address": {
        "street": "Lorem 15",
        "city": "New Damonmouth",
        "zip": "2222",
        "state": [
          15
        ],
        "country": [
          199
        ]
      },
      "customerServiceContact": {
        "phone": "+1 717-888-8888",
        "email": "demo-example@example.org"
      },
      "mcc": "5734",
      "processing": {
        "id": "590",
        "mid": 201143806445,
        "bank": {
          "accountNumber": "123456789",
          "routingNumber": "12345678"
        },
        "banks": [
          {
            "id": 280,
            "type": "All",
            "bankAccountNumber": "123456789",
            "bankRoutingNumber": "12345678"
          }
        ],
        "riskLevel": "LowEligible",
        "status": "Closed",
        "boardedOn": "2019-02-06 12:00:00",
        "closedOn": "2022-02-16 15:38:33",
        "volumes": {
          "monthlyTransactionAmount": 7000000,
          "avgTransactionAmount": 700,
          "maxTransactionAmount": 7000
        },
        "sales": {
          "swiped": 30,
          "mail": 10,
          "internet": 60
        },
        "feeSchedule": {
          "fees": [
            {
              "id": "1",
              "type": {
                "id": "1"
              },
              "value": "0.00000"
            },
            {
              "id": "2",
              "type": {
                "id": "2"
              },
              "value": "0.00000"
            },
            {
              "id": "3",
              "type": {
                "id": "3"
              },
              "value": "0.00000"
            },
            {
              "id": "4",
              "type": {
                "id": "4"
              },
              "value": "0.00000"
            },
            {
              "id": "5",
              "type": {
                "id": "5"
              },
              "value": "0.00000"
            },
            {
              "id": "6",
              "type": {
                "id": "6"
              },
              "value": "0.00000"
            },
            {
              "id": "7",
              "type": {
                "id": "7"
              },
              "value": "0.75000"
            },
            {
              "id": "8",
              "type": {
                "id": "8"
              },
              "value": "0.00000"
            },
            {
              "id": "9",
              "type": {
                "id": "9"
              },
              "value": "0.00000"
            },
            {
              "id": "10",
              "type": {
                "id": "10"
              },
              "value": "0.00000"
            },
            {
              "id": "11",
              "type": {
                "id": "11"
              },
              "value": "5.00000"
            },
            {
              "id": "12",
              "type": {
                "id": "12"
              },
              "value": "25.00000"
            },
            {
              "id": "13",
              "type": {
                "id": "13"
              },
              "value": "0.00000"
            },
            {
              "id": "14",
              "type": {
                "id": "14"
              },
              "value": "0.00000"
            },
            {
              "id": "15",
              "type": {
                "id": "15"
              },
              "value": "0.05000"
            },
            {
              "id": "16",
              "type": {
                "id": "16"
              },
              "value": "35.00000"
            },
            {
              "id": "17",
              "type": {
                "id": "17"
              },
              "value": "5.00000"
            },
            {
              "id": "18",
              "type": {
                "id": "18"
              },
              "value": "0.00000"
            },
            {
              "id": "19",
              "type": {
                "id": "20"
              },
              "value": "0.00000"
            },
            {
              "id": "20",
              "type": {
                "id": "18"
              },
              "value": "0.00000"
            },
            {
              "id": "21",
              "type": {
                "id": "18"
              },
              "value": "0.00000"
            }
          ],
          "note": null
        }
      },
      "ach": {
        "id": "14",
        "bank": {
          "accountNumber": "123456789",
          "routingNumber": "12345678"
        },
        "banks": [
          {
            "id": 200,
            "type": "All",
            "bankAccountNumber": "123456789",
            "bankRoutingNumber": "12345678"
          }
        ],
        "riskLevel": "Low",
        "status": "Inactive",
        "boardedOn": "2020-04-14 17:04:37",
        "volumes": {
          "monthlyTransactions": 4,
          "avgMonthlyTransactionAmount": 5,
          "avgTransactionAmount": 6,
          "maxTransactionAmount": 7,
          "monthlyReturn": 1
        },
        "feeSchedule": {
          "fees": [
            {
              "id": "145",
              "type": {
                "id": "25"
              },
              "value": "2.00000"
            },
            {
              "id": "146",
              "type": {
                "id": "26"
              },
              "value": "2.00000"
            },
            {
              "id": "147",
              "type": {
                "id": "27"
              },
              "value": "2.00000"
            },
            {
              "id": "148",
              "type": {
                "id": "28"
              },
              "value": "2.00000"
            },
            {
              "id": "149",
              "type": {
                "id": "29"
              },
              "value": "2.00000"
            },
            {
              "id": "150",
              "type": {
                "id": "30"
              },
              "value": "2.00000"
            },
            {
              "id": "151",
              "type": {
                "id": "31"
              },
              "value": "2.00000"
            },
            {
              "id": "152",
              "type": {
                "id": "32"
              },
              "value": "2.00000"
            },
            {
              "id": "153",
              "type": {
                "id": "33"
              },
              "value": "2.00000"
            },
            {
              "id": "154",
              "type": {
                "id": "35"
              },
              "value": "2.00000"
            },
            {
              "id": "155",
              "type": {
                "id": "35"
              },
              "value": "2.00000"
            },
            {
              "id": "156",
              "type": {
                "id": "35"
              },
              "value": "2.00000"
            }
          ],
          "note": "2"
        }
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/dba?page=1&per-page=30"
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

#### GET View

`GET https://dashboard.maverickpayments.com/api/dba/1`

**Response: View** (Status N/A)

```json
{
  "id": "1",
  "name": "Demo Merchant DBA",
  "address": {
    "street": "Lorem 15",
    "city": "New Damonmouth",
    "zip": "2222",
    "state": [
      15
    ],
    "country": [
      199
    ]
  },
  "customerServiceContact": {
    "phone": "+1 717-888-8888",
    "email": "demo-example@example.org"
  },
  "mcc": "5734",
  "processing": {
    "id": "590",
    "mid": 201143806445,
    "bank": {
      "accountNumber": "123456789",
      "routingNumber": "12345678"
    },
    "banks": [
      {
        "id": 280,
        "type": "All",
        "bankAccountNumber": "123456789",
        "bankRoutingNumber": "12345678"
      }
    ],
    "riskLevel": "LowEligible",
    "status": "Closed",
    "boardedOn": "2019-02-06 12:00:00",
    "closedOn": "2022-02-16 15:38:33",
    "volumes": {
      "monthlyTransactionAmount": 7000000,
      "avgTransactionAmount": 700,
      "maxTransactionAmount": 7000
    },
    "sales": {
      "swiped": 30,
      "mail": 10,
      "internet": 60
    },
    "feeSchedule": {
      "fees": [
        {
          "id": "1",
          "type": {
            "id": "1"
          },
          "value": "0.00000"
        },
        {
          "id": "2",
          "type": {
            "id": "2"
          },
          "value": "0.00000"
        },
        {
          "id": "3",
          "type": {
            "id": "3"
          },
          "value": "0.00000"
        },
        {
          "id": "4",
          "type": {
            "id": "4"
          },
          "value": "0.00000"
        },
        {
          "id": "5",
          "type": {
            "id": "5"
          },
          "value": "0.00000"
        },
        {
          "id": "6",
          "type": {
            "id": "6"
          },
          "value": "0.00000"
        },
        {
          "id": "7",
          "type": {
            "id": "7"
          },
          "value": "0.75000"
        },
        {
          "id": "8",
          "type": {
            "id": "8"
          },
          "value": "0.00000"
        },
        {
          "id": "9",
          "type": {
            "id": "9"
          },
          "value": "0.00000"
        },
        {
          "id": "10",
          "type": {
            "id": "10"
          },
          "value": "0.00000"
        },
        {
          "id": "11",
          "type": {
            "id": "11"
          },
          "value": "5.00000"
        },
        {
          "id": "12",
          "type": {
            "id": "12"
          },
          "value": "25.00000"
        },
        {
          "id": "13",
          "type": {
            "id": "13"
          },
          "value": "0.00000"
        },
        {
          "id": "14",
          "type": {
            "id": "14"
          },
          "value": "0.00000"
        },
        {
          "id": "15",
          "type": {
            "id": "15"
          },
          "value": "0.05000"
        },
        {
          "id": "16",
          "type": {
            "id": "16"
          },
          "value": "35.00000"
        },
        {
          "id": "17",
          "type": {
            "id": "17"
          },
          "value": "5.00000"
        },
        {
          "id": "18",
          "type": {
            "id": "18"
          },
          "value": "0.00000"
        },
        {
          "id": "19",
          "type": {
            "id": "20"
          },
          "value": "0.00000"
        },
        {
          "id": "20",
          "type": {
            "id": "18"
          },
          "value": "0.00000"
        },
        {
          "id": "21",
          "type": {
            "id": "18"
          },
          "value": "0.00000"
        }
      ],
      "note": null
    }
  },
  "ach": {
    "id": "14",
    "bank": {
      "accountNumber": "123456789",
      "routingNumber": "12345678"
    },
    "banks": [
      {
        "id": 200,
        "type": "All",
        "bankAccountNumber": "123456789",
        "bankRoutingNumber": "12345678"
      }
    ],
    "riskLevel": "Low",
    "status": "Inactive",
    "boardedOn": "2020-04-14 17:04:37",
    "volumes": {
      "monthlyTransactions": 4,
      "avgMonthlyTransactionAmount": 5,
      "avgTransactionAmount": 6,
      "maxTransactionAmount": 7,
      "monthlyReturn": 1
    },
    "feeSchedule": {
      "fees": [
        {
          "id": "145",
          "type": {
            "id": "25"
          },
          "value": "2.00000"
        },
        {
          "id": "146",
          "type": {
            "id": "26"
          },
          "value": "2.00000"
        },
        {
          "id": "147",
          "type": {
            "id": "27"
          },
          "value": "2.00000"
        },
        {
          "id": "148",
          "type": {
            "id": "28"
          },
          "value": "2.00000"
        },
        {
          "id": "149",
          "type": {
            "id": "29"
          },
          "value": "2.00000"
        },
        {
          "id": "150",
          "type": {
            "id": "30"
          },
          "value": "2.00000"
        },
        {
          "id": "151",
          "type": {
            "id": "31"
          },
          "value": "2.00000"
        },
        {
          "id": "152",
          "type": {
            "id": "32"
          },
          "value": "2.00000"
        },
        {
          "id": "153",
          "type": {
            "id": "33"
          },
          "value": "2.00000"
        },
        {
          "id": "154",
          "type": {
            "id": "35"
          },
          "value": "2.00000"
        },
        {
          "id": "155",
          "type": {
            "id": "35"
          },
          "value": "2.00000"
        },
        {
          "id": "156",
          "type": {
            "id": "35"
          },
          "value": "2.00000"
        }
      ],
      "note": "2"
    }
  }
}
```

---

### Attachments

This endpoint is used for the Dashboard's file system. Each attachment uploaded via this endpoint can be used in several endpoints, including but not limited to the Boarding Application, Tickets, Chargebacks and etc.

> 
**NOTE** We provide several upload methods for your convenience. 

Attachments Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | ID of the attached file | Integer | Yes | No | Yes |
| name | File name | String | No | No | Yes |
| type | File type | String | No | No | Yes |
| size | File size in bytes | Number | No | No | Yes |
| createdOn | Date and time of file creation | Datetime | No | No | Yes |

#### Temporary Upload

You can utilize this upload for temporary attachment to the system. These attachments can be used for uploading signed boarding applications and signing certificates, which can then be provided in the external e-signing requests

##### POST Temporary Upload

`POST https://dashboard.maverickpayments.com/api/attachment/upload?temporary=true`

You can utilize the standard upload endpoint if your file is 16MB or less. Anything above 16MB you need to utilize the chunk upload endpoint.

**Response: Standard Temporary Upload** (Status 200)

```json
{
  "id": 1921,
  "name": "file1.pdf",
  "type": "application/pdf",
  "size": 245311
}
```

---

#### Chunk Upload

The chunk upload endpoints allow you to upload files larger than 16MB by uploading them into smaller chunks/parts. The overall process is as follows:

- Initialize (providing file information)
- Upload the divided chunks/parts of the file

##### POST Initialize

`POST https://dashboard.maverickpayments.com/api/attachment/init`

Initialize Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| name | File name | String | No | Yes | No |
| size | File size in bytes | Number | No | Yes | No |
| hash | MD5 File Checksum | String | No | Yes | No |
There are a couple of things to note here. Before sending an initialize request you need to have an MD5 checksum for the file that you wish to upload. The required parameters are listed in the Object table.

After successful initialization, we will return a unique `id` that needs to be provided when uploading the separated chunks/parts.

```json
{
  "name": "forReview.png",
  "size": 989,
  "hash": "555347cd00852cbf81caaffeb995e388"
}
```

**Response: Initialize the file** (Status 200)

```json
{
  "id": "G54ZGHglW__X1Ex6bzLfAtwVzDgN6Xux"
}
```

---

##### PUT Upload Request 1/2

`PUT https://dashboard.maverickpayments.com/api/attachment/upload/<id>`

You need to separate the larger file into smaller chunks/parts no bigger than 16MB. After the separation, the files need to be uploaded with the correct sequence of parts.

> 
**IMPORTANT** The upload process remains in pending status until all the chunks have been uploaded. At the end if we detect that the checksum is not the same as the initialized we will return an error: The provided hash at the beginning does not match the hash of the uploaded file.



**Response: Upload Request 1/2** (Status 200)

```json
{
  "size": {
    "current": 500,
    "claimed": 989
  },
  "status": "Pending",
  "progress": "50.56"
}
```

---

##### PUT Upload Request 2/2

`PUT https://dashboard.maverickpayments.com/api/attachment/upload/<id>`

You need to separate the larger file into smaller chunks/parts no bigger than 16MB. After the separation, the files need to be uploaded with the correct sequence of parts.

> 
**IMPORTANT** The upload process remains in pending status until all the chunks have been uploaded. At the end if we detect that the checksum is not the same as the initialized we will return an error: The provided hash at the beginning does not match the hash of the uploaded file.



**Response: Upload Request 1/2** (Status 200)

```json
{
  "id": "855",
  "name": "forReview.png",
  "type": "image/png",
  "size": 989,
  "status": "Done"
}
```

---

#### POST Standard Upload

`POST https://dashboard.maverickpayments.com/api/attachment/upload`

You can utilize the standard upload endpoint if your file is 16MB or less. Anything above 16MB you need to utilize the chunk upload endpoint.

**Response: Standard Upload** (Status 200)

```json
{
  "id": 1921,
  "name": "file1.pdf",
  "type": "application/pdf",
  "size": 245311
}
```

---

#### GET List attachments

`GET https://dashboard.maverickpayments.com/api/attachments`

List all of your attachments in the Dashboard's file system.

**Response: List attachments** (Status 200)

```json
{
  "items": [
    {
      "id": 1920,
      "name": "disputeinfo.pdf",
      "type": "application/pdf",
      "size": 245311,
      "createdOn": "2023-05-17 13:05:42"
    },
    {
      "id": 1919,
      "name": "signature.pdf",
      "type": "application/pdf",
      "size": 245311,
      "createdOn": "2023-05-17 09:23:57"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/attachments?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/attachments?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/attachments?page=1"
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

`GET https://dashboard.maverickpayments.com/api/attachment/<id>`

View a specific attachment

**Response: View** (Status 200)

```json
{
  "id": 1920,
  "name": "disputeinfo.pdf",
  "type": "application/pdf",
  "size": 245311,
  "createdOn": "2023-05-17 13:05:42"
}
```

---

#### GET View in browser

`GET https://dashboard.maverickpayments.com/api/attachment/<id>/download/inline`

View a specific attachment in browser

**Response: View in browser** (Status 200)

---

#### GET Download

`GET https://dashboard.maverickpayments.com/api/attachment/<id>/download`

Download an attachment.

**Response: Download** (Status 200)

---

#### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/attachment/<id>`

Deleting attachments can be achieved by utilizing this endpoint.

> 
**IMPORTANT** Any attachment that is already in use by one or more endpoint in the Dashboard cannot be deleted.

**Response: Delete** (Status 200)

```json
[]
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

##### Boarding Application

Notifications related to our Boarding Applications.

This webhook will be triggered when a new Boarding Applicaiton is created and when there are status change events related to the Application.

{
  "id": 1763,
  "module": "boardingApplication",
  "action": "statusChanged",
  "date": "2023-08-18 11:08:06",
  "data": {
    "id": 246146,
    "processingMethod": "Acquiring",
    "mcc": "1750",
    "campaign": {
      "id": 19859
    },
    "company": {
      "name": "Auto Application - Axiom ACQ - a4b3f",
      "type": "Corporation",
      "federalTaxId": "123456789",
      "address": {
        "street": "451 99e29 Street",
        "city": "Anchorage",
        "zip": "99502",
        "state": {
          "id": 2
        },
        "country": {
          "id": 199
        }
      },
      "founded": "2021-01-21"
    },
    "dba": {
      "id": 102510,
      "sameAsCompany": "Yes",
      "name": null,
      "address": {
        "street": null,
        "city": null,
        "zip": null,
        "state": {
          "id": null
        },
        "country": {
          "id": 199
        }
      }
    },
    "merchant": {
      "id": 89890
    },
    "website": "http://en.wikipedia.org/wiki/Carpentry",
    "serviceDescription": "We sell carpentry",
    "mailingAddress": "legal",
    "businessLocation": {
      "buildingType": "Office Building",
      "numberOfLocations": "9",
      "buildingOwnership": "Owns",
      "areaZoned": "Industrial",
      "squareFootage": "0-501"
    },
    "customerServiceContact": {
      "phone": "+1 202-555-0174",
      "email": "email@email.com"
    },
    "corporateContact": {
      "phone": "+1 202-555-0174",
      "fax": "+1 202-555-0114",
      "email": "email@email.com"
    },
    "bankruptcy": {
      "hasBankruptcy": "Business Bankruptcy",
      "description": "Bankrupted once in 1982 due to mismanagement"
    },
    "principals": [
      {
        "id": 296046,
        "title": "Director",
        "name": {
          "first": "John",
          "last": "Doe"
        },
        "dayOfBirth": "2020-01-21",
        "ssn": "123-45-6781",
        "nationalId": null,
        "nationality": {
          "id": 199
        },
        "driverLicense": {
          "number": "13371337",
          "expiration": "2024-01-21",
          "state": {
            "id": 2
          }
        },
        "address": {
          "street": "346 26923 Street",
          "city": "Anchorage",
          "zip": "99502",
          "state": {
            "id": 2
          },
          "country": {
            "id": 199
          }
        },
        "phone": "+1 202-555-0103",
        "email": "1da6a29@email.com",
        "ownershipPercentage": 52,
        "isManagement": "Yes"
      }
    ],
    "processing": {
      "bank": {
        "accountNumber": "31337",
        "routingNumber": "1337"
      },
      "volumes": {
        "monthlyTransactionAmount": 25000,
        "avgTransactionAmount": 400,
        "maxTransactionAmount": 500
      },
      "sales": {
        "swiped": 50,
        "mail": 25,
        "internet": 25
      },
      "alreadyProcessing": {
        "isProcessing": "Yes",
        "processor": "PayPal"
      },
      "terminated": {
        "isTerminated": "Yes",
        "description": "text"
      },
      "customers": {
        "type": {
          "individual": 0,
          "business": 100,
          "government": 0
        },
        "location": {
          "local": 0,
          "national": 100,
          "international": 0
        }
      },
      "fulfillmentPolicy": {
        "fulfillment": "2-days",
        "fulfillmentOther": null,
        "delivery": "24-hours",
        "deliveryOther": null
      },
      "recurringPayments": {
        "hasRecurring": "No",
        "description": null
      },
      "intendedUsage": {
        "creditCards": "Yes",
        "pinDebit": "No",
        "ebt": "Yes",
        "fns": "4454",
        "notes": "notes"
      },
      "seasonalBusiness": {
        "isSeasonal": "No",
        "months": []
      },
      "inventory": {
        "onSite": "Yes",
        "offSite": "No",
        "offSiteAddress": null,
        "thirdParty": "No",
        "serviceOnly": "No"
      },
      "retailLocation": "18A Testing Lane blvd.",
      "externalFulfillment": "No",
      "customerCharged": "time-offer-order",
      "equipmentUsed": "We have an old PoS Terminal",
      "advertise": "Adsense and physical billboards",
      "refundPolicy": "NO REFUNDS!",
      "feeSchedule": {
        "fees": [
          {
            "id": 6062030,
            "type": {
              "id": 1
            },
            "value": "1.00000"
          },
          {
            "id": 6062031,
            "type": {
              "id": 2
            },
            "value": "2.00000"
          },
          {
            "id": 6062032,
            "type": {
              "id": 3
            },
            "value": "3.00000"
          },
          {
            "id": 6062033,
            "type": {
              "id": 4
            },
            "value": "4.00000"
          },
          {
            "id": 6062034,
            "type": {
              "id": 5
            },
            "value": "5.00000"
          },
          {
            "id": 6062035,
            "type": {
              "id": 6
            },
            "value": "6.00000"
          },
          {
            "id": 6062036,
            "type": {
              "id": 7
            },
            "value": "7.00000"
          },
          {
            "id": 6062037,
            "type": {
              "id": 8
            },
            "value": "8.00000"
          },
          {
            "id": 6062038,
            "type": {
              "id": 9
            },
            "value": "9.00000"
          },
          {
            "id": 6062039,
            "type": {
              "id": 10
            },
            "value": "10.00000"
          },
          {
            "id": 6062040,
            "type": {
              "id": 11
            },
            "value": "11.00000"
          },
          {
            "id": 6062041,
            "type": {
              "id": 12
            },
            "value": "12.00000"
          },
          {
            "id": 6062042,
            "type": {
              "id": 13
            },
            "value": "13.00000"
          },
          {
            "id": 6062043,
            "type": {
              "id": 14
            },
            "value": "14.00000"
          },
          {
            "id": 6062044,
            "type": {
              "id": 15
            },
            "value": "15.00000"
          },
          {
            "id": 6062045,
            "type": {
              "id": 16
            },
            "value": "16.00000"
          },
          {
            "id": 6062046,
            "type": {
              "id": 17
            },
            "value": "17.00000"
          },
          {
            "id": 6062047,
            "type": {
              "id": 18
            },
            "value": "0.00000"
          },
          {
            "id": 6062048,
            "type": {
              "id": 18
            },
            "value": "0.00000"
          },
          {
            "id": 6062049,
            "type": {
              "id": 18
            },
            "value": "0.00000"
          },
          {
            "id": 6062050,
            "type": {
              "id": 19
            },
            "value": "19.00000"
          },
          {
            "id": 6062051,
            "type": {
              "id": 20
            },
            "value": "20.00000"
          },
          {
            "id": 6062052,
            "type": {
              "id": 21
            },
            "value": "21.00000"
          },
          {
            "id": 6062053,
            "type": {
              "id": 22
            },
            "value": "22.00000"
          }
        ],
        "note": "notes"
      }
    },
    "ach": null,
    "documents": [
      {
        "attachment": {
          "id": 5340728,
          "deletedOn": null
        },
        "about": [
          6
        ],
        "principal": {
          "id": null
        }
      },
      {
        "attachment": {
          "id": 5340735,
          "deletedOn": null
        },
        "about": [
          18
        ],
        "principal": {
          "id": 296046
        }
      },
      {
        "attachment": {
          "id": 5340744,
          "deletedOn": null
        },
        "about": [
          33
        ],
        "principal": {
          "id": null
        }
      },
      {
        "attachment": {
          "id": 5340791,
          "deletedOn": null
        },
        "about": [
          21
        ],
        "principal": {
          "id": null
        }
      },
      {
        "attachment": {
          "id": 5340793,
          "deletedOn": null
        },
        "about": [
          309
        ],
        "principal": {
          "id": null
        }
      },
      {
        "attachment": {
          "id": 5340794,
          "deletedOn": null
        },
        "about": [
          51
        ],
        "principal": {
          "id": null
        }
      }
    ],
    "agent": {
      "id": 109689
    },
    "signature": {
      "status": "Signed",
      "via": "eSign"
    },
    "auto": {
      "sign": "Yes",
      "underwriting": "Yes"
    },
    "status": "Approved",
    "updatedOn": "2023-08-18 11:08:06",
    "createdOn": "2023-06-03 15:29:29"
  }
}

##### Boarding Application Status Change

Notification when a Boarding Application status changes.

{
    "id": 115,
    "module": "boardingApplication",
    "action": "statusChanged",
    "date": "2025-11-20 11:53:25",
    "data": {
        "id": 296,
        "processingMethod": "Acquiring",
        "mcc": {
            "id": null
        },
        "campaign": {
            "id": 148
        },
        "company": {
            "name": null,
            "type": null,
            "federalTaxId": null,
            "address": {
                "street": null,
                "city": null,
                "zip": null,
                "state": {
                    "id": null
                },
                "country": {
                    "id": 199
                }
            },
            "founded": null
        },
        "dba": {
            "sameAsCompany": null,
            "name": null,
            "address": {
                "street": null,
                "city": null,
                "zip": null,
                "state": {
                    "id": null
                },
                "country": {
                    "id": 199
                }
            }
        },
        "website": null,
        "serviceDescription": null,
        "mailingAddress": null,
        "businessLocation": {
            "buildingType": null,
            "numberOfLocations": null,
            "buildingOwnership": null,
            "areaZoned": null,
            "squareFootage": null
        },
        "customerServiceContact": {
            "phone": null,
            "email": null
        },
        "corporateContact": {
            "phone": null,
            "fax": null,
            "email": null
        },
        "bankruptcy": {
            "hasBankruptcy": null,
            "description": null
        },
        "principals": [
            {
                "id": 303,
                "title": null,
                "name": {
                    "first": null,
                    "last": null
                },
                "dayOfBirth": null,
                "ssn": null,
                "nationalId": null,
                "nationality": {
                    "id": 199
                },
                "driverLicense": {
                    "number": null,
                    "expiration": null,
                    "state": {
                        "id": null
                    }
                },
                "address": {
                    "street": null,
                    "city": null,
                    "zip": null,
                    "state": {
                        "id": null
                    },
                    "country": {
                        "id": 199
                    }
                },
                "phone": null,
                "email": null,
                "ownershipPercentage": null,
                "isManagement": "Yes",
                "isSigner": "Yes",
                "isPersonalGuarantee": "Yes"
            }
        ],
        "processing": {
            "bank": {
                "accountNumber": null,
                "routingNumber": null
            },
            "banks": [],
            "volumes": {
                "monthlyTransactionAmount": null,
                "avgTransactionAmount": null,
                "maxTransactionAmount": null
            },
            "sales": {
                "swiped": null,
                "mail": null,
                "internet": null
            },
            "alreadyProcessing": {
                "isProcessing": null,
                "processor": null
            },
            "terminated": {
                "isTerminated": null,
                "description": null
            },
            "customers": {
                "type": {
                    "individual": null,
                    "business": null,
                    "government": null
                },
                "location": {
                    "local": null,
                    "national": null,
                    "international": null
                }
            },
            "fulfillmentPolicy": {
                "fulfillment": null,
                "fulfillmentOther": null,
                "delivery": null,
                "deliveryOther": null
            },
            "recurringPayments": {
                "hasRecurring": null,
                "description": null
            },
            "intendedUsage": {
                "creditCards": "No",
                "pinDebit": "No",
                "ebt": "No",
                "fns": null,
                "amex": {
                    "optBlue": "No",
                    "esa": null
                },
                "notes": null
            },
            "seasonalBusiness": {
                "isSeasonal": null,
                "months": []
            },
            "inventory": {
                "onSite": "No",
                "offSite": "No",
                "offSiteAddress": null,
                "thirdParty": "No",
                "serviceOnly": "No"
            },
            "retailLocation": null,
            "externalFulfillment": null,
            "customerCharged": null,
            "equipmentUsed": null,
            "advertise": null,
            "refundPolicy": null,
            "feeSchedule": {
                "fees": null,
                "note": null
            }
        },
        "ach": null,
        "documents": [],
        "agent": {
            "id": 55
        },
        "signature": {
            "status": "Unsigned",
            "via": null
        },
        "auto": {
            "sign": "No",
            "underwriting": "No"
        },
        "status": "New",
        "updatedOn": "2025-11-20 09:37:48",
        "createdOn": "2025-11-20 09:37:48"
    }
}

##### Boarding Application Addendum Added

Notification when a new Addendum is added to a Boarding Application.

{
    "id": 116,
    "module": "boardingApplication",
    "action": "addendumAdded",
    "date": "2025-11-20 11:56:04",
    "data": {
        "boardingApplication": {
            "id": 30
        },
        "form": {
            "id": 51,
            "type": {
                "id": 15,
                "name": "HEMP/CBD"
            }
        }
    }
}

##### Boarding Application Failed Check

Notification when a Boarding Application check fails.

{
    "id": 117,
    "module": "boardingApplication",
    "action": "failedCheck",
    "date": "2025-11-20 11:57:29",
    "data": {
        "boardingApplication": {
            "id": 30
        },
        "check": {
            "type": "GAuthenticate",
            "status": "Fail"
        }
    }
}

##### Boarding Application Note Added

Notification when a new note is added to a Boarding Application.

{
    "id": 118,
    "module": "boardingApplication",
    "action": "noteAdded",
    "date": "2025-11-20 12:00:31",
    "data": {
        "boardingApplication": {
            "id": 83
        },
        "note": {
            "id": 2,
            "text": "Sample Data",
            "createdBy": {
                "id": 3547
            },
            "updatedOn": "2025-11-20 12:00:31",
            "createdOn": "2025-11-20 12:00:31"
        }
    }
}

##### Boarding Application Note Updated

Notification when a Boarding Application note is updated.

{
    "id": 119,
    "module": "boardingApplication",
    "action": "noteUpdated",
    "date": "2025-11-20 12:01:15",
    "data": {
        "boardingApplication": {
            "id": 71
        },
        "note": {
            "id": 28,
            "text": "Sample Data",
            "createdBy": {
                "id": 7146
            },
            "updatedOn": "2025-11-20 12:01:15",
            "createdOn": "2025-11-20 12:01:15"
        }
    }
}

##### Boarding Application Pre-Generated

Notification when a Boarding Application is being pre-generated.

{
    "id": 120,
    "module": "boardingApplication",
    "action": "preGenerated",
    "date": "2025-11-20 12:02:16",
    "data": {
        "sourceBoardingApplication": {
            "id": 49
        },
        "options": {
            "clonedEsign": "Yes",
            "reason": "Other"
        },
        "boardingApplication": {
            "id": 50
        }
    }
}

##### Boarding Application Failed Auto Approved

Notification when a Boarding Application fails an auto-approve.

{
    "id": 192,
    "module": "boardingApplication",
    "action": "failedAutoApprove",
    "date": "2025-12-03 13:15:42",
    "data": {
        "boardingApplication": {
            "id": 10,
            "status": "Underwriting"
        },
        "autoApprovalResults": {
            "reason": "Example Failure Reason"
        }
    }
}

##### Merchant

Merchant group of events you can subscribe to

##### Account

##### New Acquiring Account

Notification when a new Acquiring Merchant is created.

{
    "id": 7428,
    "module": "merchant",
    "action": "acqCreate",
    "date": "2023-08-18 11:00:12",
    "data": {
        "id": 117038,
        "mid": 123456789000,
        "bank": {
            "name": "Axiom Bank",
            "accountNumber": "6965"
        },
        "mcc": "8099",
        "riskLevel": "High",
        "status": "Live",
        "boardedOn": "2023-07-19 17:02:47",
        "volumes": {
            "monthlyTransactionAmount": 50000,
            "avgTransactionAmount": 5000,
            "maxTransactionAmount": 25000
        },
        "sales": {
            "swiped": 0,
            "mail": 100,
            "internet": 0
        },
        "feeSchedule": {
            "fees": [
                {
                    "id": 2785016,
                    "type": {
                        "id": 1
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785019,
                    "type": {
                        "id": 2
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785022,
                    "type": {
                        "id": 3
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785025,
                    "type": {
                        "id": 4
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785028,
                    "type": {
                        "id": 5
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785031,
                    "type": {
                        "id": 6
                    },
                    "value": "0.05000"
                },
                {
                    "id": 2785034,
                    "type": {
                        "id": 7
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785037,
                    "type": {
                        "id": 8
                    },
                    "value": "0.10000"
                },
                {
                    "id": 2785040,
                    "type": {
                        "id": 9
                    },
                    "value": "0.10000"
                },
                {
                    "id": 2785043,
                    "type": {
                        "id": 10
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785046,
                    "type": {
                        "id": 11
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785049,
                    "type": {
                        "id": 12
                    },
                    "value": "50.00000"
                },
                {
                    "id": 2785052,
                    "type": {
                        "id": 13
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785055,
                    "type": {
                        "id": 14
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785058,
                    "type": {
                        "id": 15
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785061,
                    "type": {
                        "id": 16
                    },
                    "value": "25.00000"
                },
                {
                    "id": 2785064,
                    "type": {
                        "id": 17
                    },
                    "value": "5.00000"
                },
                {
                    "id": 2785067,
                    "type": {
                        "id": 18
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785070,
                    "type": {
                        "id": 18
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785073,
                    "type": {
                        "id": 18
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785076,
                    "type": {
                        "id": 19
                    },
                    "value": "0.00"
                },
                {
                    "id": 2785079,
                    "type": {
                        "id": 20
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785082,
                    "type": {
                        "id": 21
                    },
                    "value": "0.00000"
                },
                {
                    "id": 2785085,
                    "type": {
                        "id": 22
                    },
                    "value": "0.00000"
                }
            ],
            "note": "Additinal notes"
        }
    }
}

##### New ACH Account

Notification when a new ACH Merchant is created.

{
    "id": 7431,
    "module": "merchant",
    "action": "achCreate",
    "date": "2023-08-18 11:02:34",
    "data": {
        "id": 1565,
        "bank": {
            "name": "UNITED COMMUNITY BANK",
            "accountNumber": "9059"
        },
        "riskLevel": "High",
        "status": "Inactive",
        "boardedOn": "2023-07-05 19:40:54",
        "volumes": {
            "monthlyTransactions": 30,
            "avgMonthlyTransactionAmount": 50000,
            "avgTransactionAmount": 900,
            "maxTransactionAmount": 5000
        },
        "feeSchedule": {
            "fees": [
                {
                    "id": 18710,
                    "type": {
                        "id": 25
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18713,
                    "type": {
                        "id": 26
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18716,
                    "type": {
                        "id": 27
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18719,
                    "type": {
                        "id": 28
                    },
                    "value": "1.50000"
                },
                {
                    "id": 18722,
                    "type": {
                        "id": 29
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18725,
                    "type": {
                        "id": 30
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18728,
                    "type": {
                        "id": 31
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18731,
                    "type": {
                        "id": 32
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18734,
                    "type": {
                        "id": 33
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18737,
                    "type": {
                        "id": 35
                    },
                    "value": "25.00000"
                },
                {
                    "id": 18740,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18743,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                }
            ],
            "note": null
        }
    }
}

##### Closed Acquiring Account

Notification when a new ACH Merchant is created.

{
    "id": 7431,
    "module": "merchant",
    "action": "achCreate",
    "date": "2023-08-18 11:02:34",
    "data": {
        "id": 1565,
        "bank": {
            "name": "UNITED COMMUNITY BANK",
            "accountNumber": "9059"
        },
        "riskLevel": "High",
        "status": "Inactive",
        "boardedOn": "2023-07-05 19:40:54",
        "volumes": {
            "monthlyTransactions": 30,
            "avgMonthlyTransactionAmount": 50000,
            "avgTransactionAmount": 900,
            "maxTransactionAmount": 5000
        },
        "feeSchedule": {
            "fees": [
                {
                    "id": 18710,
                    "type": {
                        "id": 25
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18713,
                    "type": {
                        "id": 26
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18716,
                    "type": {
                        "id": 27
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18719,
                    "type": {
                        "id": 28
                    },
                    "value": "1.50000"
                },
                {
                    "id": 18722,
                    "type": {
                        "id": 29
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18725,
                    "type": {
                        "id": 30
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18728,
                    "type": {
                        "id": 31
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18731,
                    "type": {
                        "id": 32
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18734,
                    "type": {
                        "id": 33
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18737,
                    "type": {
                        "id": 35
                    },
                    "value": "25.00000"
                },
                {
                    "id": 18740,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18743,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                }
            ],
            "note": null
        }
    }
}

##### Closed ACH Account

Notification when an ACH Merchant is closed.

{
    "id": 7431,
    "module": "merchant",
    "action": "achClose",
    "date": "2023-08-18 11:02:34",
    "data": {
        "id": 1565,
        "bank": {
            "name": "UNITED COMMUNITY BANK",
            "accountNumber": "9059"
        },
        "riskLevel": "High",
        "status": "Closed",
        "boardedOn": "2023-07-05 19:40:54",
        "volumes": {
            "monthlyTransactions": 30,
            "avgMonthlyTransactionAmount": 50000,
            "avgTransactionAmount": 900,
            "maxTransactionAmount": 5000
        },
        "feeSchedule": {
            "fees": [
                {
                    "id": 18710,
                    "type": {
                        "id": 25
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18713,
                    "type": {
                        "id": 26
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18716,
                    "type": {
                        "id": 27
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18719,
                    "type": {
                        "id": 28
                    },
                    "value": "1.50000"
                },
                {
                    "id": 18722,
                    "type": {
                        "id": 29
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18725,
                    "type": {
                        "id": 30
                    },
                    "value": "0.75000"
                },
                {
                    "id": 18728,
                    "type": {
                        "id": 31
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18731,
                    "type": {
                        "id": 32
                    },
                    "value": "00.00000"
                },
                {
                    "id": 18734,
                    "type": {
                        "id": 33
                    },
                    "value": "15.00000"
                },
                {
                    "id": 18737,
                    "type": {
                        "id": 35
                    },
                    "value": "25.00000"
                },
                {
                    "id": 18740,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                },
                {
                    "id": 18743,
                    "type": {
                        "id": 35
                    },
                    "value": "0.00000"
                }
            ],
            "note": null
        }
    }
}

##### Terminal

Terminal information events you can subscribe to. This webhook group is helpful when you have newly approved MIDs or if there have been updates with their terminals.

##### New Terminal Record

Notification when a new Merchant terminal is created

{
  "id": 1722,
  "module": "merchantTerminal",
  "action": "create",
  "date": "2023-06-28 14:23:19",
  "data": {
    "id": 154163,
    "dba": {
      "id": 98555,
      "name": "DBA Name"
    },
    "merchant": {
      "id": 85646,
      "name": "Merchant Demo"
    },
    "name": "Terminal name",
    "tid": 9990,
    "vNumber": "123",
    "equipment": {
        "providedBy": null,
        "equipmentType": "NoHardware",
        "equipmentTypeLocked": "No",
        "used": "",
        "note": "",
        "discountPeriod": "Daily",
        "fundingPeriod": "TwoBusinessDays",
        "terminalCommunicationWirelessOption": null,
        "terminalTip": null,
        "terminalTipLocked": "No",
        "terminalTipSuggestion": "No",
        "terminalTipSuggestionLocked": "No"
    },
    "gateway": {
      "provider": "Internal",
      "activatedOn": null,
      "3DsStatus": "Optional"
    },
    "feeTerminalId": null,
    "website": "https://www.test.com",
    "note": "",
    "acceptVisa": "Yes",
    "acceptMastercard": "Yes",
    "acceptDiscover": "Yes",
    "acceptAmericanExpress": "Yes",
    "acceptPinDebit": "No",
    "acceptEbt": "Yes",
    "acceptGiftCard": "No",
    "chain": false,
    "agentBank": false,
    "storeNumber": "0003",
    "locationNumber": "00001",
    "createdOn": "2023-06-28 17:23:19"
  }
}

##### Update Terminal Record

Notification when a merchant terminal is updated

{
  "id": 1717,
  "module": "merchantTerminal",
  "action": "update",
  "date": "2023-06-28 14:19:12",
  "data": {
    "id": 154162,
    "dba": {
      "id": 98555,
      "name": "DBA Name"
    },
    "merchant": {
      "id": 85646,
      "name": "Merchant Name"
    },
    "name": "Terminal name",
    "tid": 9990,
    "vNumber": "123",
    "equipment": {
      "providedBy": "ISO",
      "equipmentType": "NoHardware",
      "equipmentTypeLocked": "No",
      "used": "test Equipment Used",
      "note": "test Equipment Note",
      "discountPeriod": "Monthly",
      "fundingPeriod": "TwoBusinessDays"
      "terminalCommunicationWirelessOption": null,
      "terminalTip": null,
      "terminalTipLocked": "No",
      "terminalTipSuggestion": "No",
      "terminalTipSuggestionLocked": "No"
    },
    "gateway": {
      "provider": "Internal",
      "activatedOn": "2023-06-28 17:18:31",
      "3DsStatus": "Optional"
    },
    "feeTerminalId": null,
    "website": "https://www.test.com",
    "note": "",
    "acceptVisa": "Yes",
    "acceptMastercard": "Yes",
    "acceptDiscover": "Yes",
    "acceptAmericanExpress": "Yes",
    "acceptPinDebit": "No",
    "acceptEbt": "Yes",
    "acceptGiftCard": "No",
    "chain": false,
    "agentBank": false,
    "storeNumber": "0003",
    "locationNumber": "00001",
    "createdOn": "2023-06-28 17:18:12"
  }
}

##### Delete Terminal Record

Notification when a merchant terminal is deleted

{
  "id": 1721,
  "module": "merchantTerminal",
  "action": "delete",
  "date": "2023-06-28 14:20:33",
  "data": {
    "id": 154162,
    "dba": {
      "id": 98555,
      "name": "DBA Name"
    },
    "merchant": {
      "id": 85646,
      "name": "Merchant Name"
    },
    "name": "Terminal name",
    "tid": 9990,
    "vNumber": "123",
    "equipment": {
      "providedBy": "ISO",
      "equipmentType": "NoHardware",
      "equipmentTypeLocked": "No",
      "used": "test Equipment Used",
      "note": "test Equipment Note",
      "discountPeriod": "Monthly",
      "fundingPeriod": "TwoBusinessDays"
      "terminalCommunicationWirelessOption": null,
      "terminalTip": null,
      "terminalTipLocked": "No",
      "terminalTipSuggestion": "No",
      "terminalTipSuggestionLocked": "No"   
    },
    "gateway": {
      "provider": "Internal",
      "activatedOn": "2023-06-28 17:19:32",
      "3DsStatus": "Optional"
    },
    "feeTerminalId": null,
    "website": "https://www.test.com",
    "note": "",
    "acceptVisa": "Yes",
    "acceptMastercard": "Yes",
    "acceptDiscover": "Yes",
    "acceptAmericanExpress": "Yes",
    "acceptPinDebit": "No",
    "acceptEbt": "Yes",
    "acceptGiftCard": "No",
    "chain": false,
    "agentBank": false,
    "storeNumber": "0003",
    "locationNumber": "00001",
    "createdOn": "2023-06-28 17:18:12"
  }
}

##### Tickets

Ticket group of events you can subscribe to

##### Ticket Added

Notification when a new Ticket is created.

{
    "id": 51,
    "module": "ticket",
    "action": "created",
    "date": "2025-11-17 15:01:03",
    "data": {
        "ticket": {
            "id": 3818,
            "subject": "Ticket Title/Name",
            "text": "First 120 characters of the ticket text",
            "status": "New",
            "category": {
                "id": 34
            },
            "attachments": [
                {
                    "id": 5573
                }
            ],
            "createdBy":{
                "id": 59
            }
        },
        "dba": {
            "id": 4429
        }
    }
}

##### Ticket Status Change

Notification when a Ticket status changes.

{
    "id": 55,
    "module": "ticket",
    "action": "statusChanged",
    "date": "2025-11-17 14:54:55",
    "data": {
        "ticket": {
            "id": 9334,
            "status": "In Review"
        },
        "dba": {
            "id": 1861
        }
    }
}

##### Ticket Note Added

Notification when a Ticket Note is added.

{
    "id": 54,
    "module": "ticket",
    "action": "noteAdded",
    "date": "2025-11-17 14:56:25",
    "data": {
        "ticket": {
            "id": 4491,
        },
        "note": {
            "id": 123,
            "text": "Note Text",
            "createdBy": {
                "id": 56
            },
            "attachments": [
                {
                    "id": 5573
                }
            ],
            "createdOn": "2025-11-01 14:56:25"
        },
        "dba": {
            "id": 1861
        }
    }
}

##### Ticket Note Updated

Notification when a Ticket Note is updated.

{
    "id": 56,
    "module": "ticket",
    "action": "noteUpdated",
    "date": "2025-11-18 08:43:18",
    "data": {
        "ticket": {
            "id": 4491,
        },
        "note": {
            "id": 123,
            "text": "Note Text",
            "createdBy": {
                "id": 56
            },
            "attachments": [
                {
                    "id": 5573
                }
            ],
            "createdOn": "2025-11-01 14:56:25"
        },
        "dba": {
            "id": 1861
        }
    }
}

##### Ticket Response Added

Notification when a Ticket Response is added.

{
    "id": 52,
    "module": "ticket",
    "action": "responseAdded",
    "date": "2025-11-17 15:00:06",
    "data": {
        "ticket": {
            "id": 108
        },
        "response": {
            "id": 123,
            "text": "Note Text",
            "createdBy": {
                "id": 56
            },
            "attachments": [
                {
                    "id": 5573
                }
            ],
            "createdOn": "2025-11-01 14:56:25"
        },
        "dba": {
            "id": 7233
        }
    }
}

##### Ticket Response Updated

Notification when a Ticket Response is updated.

{
    "id": 53,
    "module": "ticket",
    "action": "responseUpdated",
    "date": "2025-11-17 14:59:17",
    "data": {
        "ticket": {
            "id": 108
        },
        "response": {
            "id": 123,
            "text": "Note Text",
            "createdBy": {
                "id": 56
            },
            "attachments": [
                {
                    "id": 5573
                }
            ],
            "createdOn": "2025-11-01 14:56:25"
        },
        "dba": {
            "id": 7233
        }
    }
}

## Reporting

You can use this endpoint for all the available reports through our API.

### Authorizations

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

#### GET List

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

#### GET List with Filters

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

### Batches

View batches for a specific `dbaId`. You can view the full batch summary for a specific date or ID and also all the transactions that are included in that batch. We also have an endpoint to view a full batch overview for all your dba's in a summarized manner for a specific date.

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
| referenceNumber | An identification number for a credit card transaction assigned by the acquirer | String | Yes | No | Yes |
| purchaseId | An identification number for purchase | String | Yes | No | Yes |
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

#### GET List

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
            "purchaseId": "SSS-2023032405742994",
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

#### GET List with Filters

`GET https://dashboard.maverickpayments.com/api/reporting/batches/<dba id>?filter[card.bin.brand]=Visa&filter[date][gte]=2020-03-24&filter[date][lte]=2020-03-24`

Example request to list all the transactions that are included in a batch for a specific date

> 
If you filter by Date, the range cannot exceed 30 days.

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
                "id": xxxxxxx,
                "date": "2020-03-22",
                "sequence": "476"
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
                "id": xxxxxxx,
                "date": "2020-03-22",
                "sequence": "477"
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

#### GET Summary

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

#### GET Overview

`GET https://dashboard.maverickpayments.com/api/reporting/batch-overview/<batch.date>`

**Response: Summary** (Status 200)

```
{
    "items": [
        {
            "id": "baOREx",
            "dba": {
                "id": 4695
            },
            "mid": 30110000001,
            "debit": 420,
            "credit": 0,
            "amount": 420,
            "date": "2025-12-01",
            "sequence": 298,
            "splitFunding": 0
        },
        {
            "id": "baOREx",
            "dba": {
                "id": 5205
            },
            "mid": 30110000001,
            "debit": 136807.17,
            "credit": -31444.75,
            "amount": 105362.42,
            "date": "2025-12-01",
            "sequence": 670,
            "splitFunding": 0
        },
        {
            "id": "baOREx",
            "dba": {
                "id": 6867
            },
            "mid": 30110000001,
            "debit": 1425,
            "credit": -75,
            "amount": 1350,
            "date": "2025-12-01",
            "sequence": 621,
            "splitFunding": 0
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/reporting/batch-overview/2025-12-01?page=1"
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

### Payouts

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

#### GET List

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

#### GET View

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

#### GET Export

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

### Chargebacks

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

#### View

##### GET List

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

##### GET View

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

#### Disputes

By utilizing this endpoint you can dispute specific chargeback cases. A merchant token must be utilized or the platform must be setup on Connect and merchant authorization provided to submit disputes.

The process is as follows:

- First, use our standard [Attachments](#6937871f-3321-4ff1-a6f2-20a6f925c137) endpoint but you need to pass an additional URL parameter `temporary`. This will return a unique `id`.
- After you have your temporary file id you can create the Dispute for a specific `chargeback.id` and the desired `case.id`.

You can see the examples below

##### POST Upload a temporary file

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

##### POST Create a Dispute

`POST https://dashboard.maverickpayments.com/api/reporting/chargeback/<chargebackId>/dispute/<casesId>/create`

After uploading the file/files you need to create the dispute by assigning all the temporary `attachment.id` to the `case.id`.

**Response: Create a Dispute** (Status 200)

```json
{
  "disputeId": "2023101033545_20230516123226"
}
```

---

##### GET Preview

`GET https://dashboard.maverickpayments.com/api/reporting/chargeback/<chargebackId>/dispute/<casesId>/preview/<disputeId>`

Use this endpoint if you want to preview your dispute before submitting it.

**Response: Preview** (Status 200)

---

##### POST Submit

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

#### Webhooks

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

##### Signatures

We sign the webhook events that are sent to your endpoints. We do so by including a signature in each event's `Webhook-Signature` header. This allows you to verify that the events were sent by us, not by a third party.

> 
**IMPORTANT** You are not required to implement this kind of signature check, but it's **strongly recommended**.

`Webhook-Signature` is a [SHA-512](https://en.wikipedia.org/wiki/SHA-2) sum of following fields `<webhookSignature><id><module><action><date>`

You can view and manage your **Webhook Signature** in your Dashboard. Keep in mind that every **Webhook URL** has its own `<webhookSignature>`

##### Events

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

### Statements

#### GET List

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

#### GET Download

`GET https://dashboard.maverickpayments.com/api/reporting/statement/<statementId>`

To download a specific statement, use its corresponding `id`. All the statements are in pdf format.

**Response: Download** (Status 200)

---

### Reserve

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

#### GET List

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

### Fraud Report

At the end of each month, we create a customized and highly detailed fraud report for each merchant. To download it use the following endpoint by providing the `dbaId` and `date` for the desired fraud report pdf.

#### GET Generate

`GET https://dashboard.maverickpayments.com/api/reporting/fraud/<dbaId>/<year-month>`

**Response: Generate** (Status 200)

---

### Other Reports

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

#### GET Request a Report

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
}

```

**Response: Request a Report** (Status 200)

```json
{
  "id": 1
}
```

---

#### GET Check Status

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

#### GET Download

`GET https://dashboard.maverickpayments.com/api/reporting/download/<reportId>`

After checking the status of a requested report and when it is ready to be downloaded, you can utilize this endpoint.

**Response: Download** (Status 200)

---

## Residuals

You can utilize this endpoint to read all of your residual data.

Residuals Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the residual agent | Integer | No | No | Yes |
| mid | The merchant identification number | Integer | Yes | No | Yes |
| date | Date and time when the residual was processed | Datetime | Yes | No | Yes |
| acquirer | Acquirer Object | Object | No | No | Yes |
| acquirer.id | ID of the acquirer bank | Integer | No | No | Yes |
| merchant | Merchant Object | Object | No | No | Yes |
| merchant.id | Unique ID of the merchant | Integer | No | No | Yes |
| merchant.dba | Merchant DBA Object | Object | No | No | Yes |
| merchant.dba.id | DBA ID of the merchant | Integer | No | No | Yes |
| merchant.sales | Merchant Sales Object | Object | No | No | Yes |
| merchant.sales.count | The total merchant sales count | Integer | No | No | Yes |
| merchant.sales.amount | The total merchant sales amount | Decimal | No | No | Yes |
| user | User Object | Object | No | No | Yes |
| user.id | ID of the user | Integer | No | No | Yes |
| split | User split in percentage | Integer | No | No | Yes |
| revenue | User revenue | Decimal | No | No | Yes |
| expense | The expense of the user | Decimal | No | No | Yes |
| adjustment | Adjustment Object | Object | No | No | Yes |
| adjustment.amount | The total amount of adjusted funds | Decimal | No | No | Yes |
| adjustment.details | Array Of Adjustment Details Objects | Object | No | No | Yes |
| adjustment.details.amount | The amount of adjusted funds | Decimal | No | No | Yes |
| adjustment.details.category | The category of adjusted funds | String | No | No | Yes |
| adjustment.details.note | Note for the adjustment | String | No | No | Yes |
| profit | The profit of the user | Decimal | No | No | Yes |
| publishedOn | Date and time when the agent residual was published | Datetime | No | No | Yes |
| held | Held Object | Object | No | No | Yes |
| held.on | Date and time when the agent residual was held | Datetime | No | No | Yes |
| held.note | Note for the held | String | No | No | Yes |
| held.releasedOn | Date and time when the agent residual was released | Datetime | No | No | Yes |
| residual | Residual Object | Object | No | No | Yes |
| residual.id | Unique ID of the residual | Integer | No | No | Yes |
| subAgent | Subagent Object | Object | No | No | Yes |
| subAgent.user | Subagent User Object | Object | No | No | Yes |
| subAgent.user.id | ID of the subagent user | Integer | No | No | Yes |
| subAgent.revenue | The revenue of the subagent | Decimal | No | No | Yes |
| subAgent.expense | The expense of the subagent | Decimal | No | No | Yes |
| subAgent.profit | The profit of the subagent | Decimal | No | No | Yes |
| subAgent.publishedOn | Date and time when the subagent residual was published | Datetime | No | No | Yes |
| subAgent.held | Subagent Held Object | Object | No | No | Yes |
| subAgent.held.on | Date and time when the subagent residual was held | Datetime | No | No | Yes |
| subAgent.note | Note for the held | String | No | No | Yes |
| subAgent.releasedOn | Date and time when the subagent residual was held | Datetime | No | No | Yes |

### GET List

`GET https://dashboard.maverickpayments.com/api/residual`

Use this endpoint to list all available residuals

**Response: List** (Status N/A)

```json
{
  "items": [
    {
      "id": "1",
      "mid": "1111111111",
      "date": "2022-02-28",
      "acquirer": {
        "id": 1
      },
      "merchant": {
        "id": "1",
        "dba": {
          "id": "1"
        },
        "sales": {
          "count": 7,
          "amount": "1000.50"
        }
      },
      "user": {
        "id": "1"
      },
      "split": "93.00",
      "revenue": "326.82",
      "expense": "210.85",
      "adjustment": {
        "amount": "1.00",
        "details": [
          {
            "amount": "1.00",
            "category": "equipment",
            "note": "Adjustment Note"
          }
        ]
      },
      "profit": "115.97",
      "publishedOn": "2022-03-01 14:55:00",
      "held": {
        "on": null,
        "note": null,
        "releasedOn": null
      },
      "residual": {
        "id": 1
      },
      "subAgent": {
        "user": {
          "id": "2"
        },
        "revenue": "210.85",
        "expense": "140.57",
        "profit": "70.28",
        "publishedOn": "2022-03-01 15:39:19",
        "held": {
          "on": null,
          "note": null,
          "releasedOn": null
        }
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

### GET View

`GET https://dashboard.maverickpayments.com/api/residual/<Id>`

By utilizing this endpoint you can view details for a specific merchant residual.

**Response: View** (Status 200)

```json
{
  "id": 4455,
  "mid": 5011000000,
  "date": "2023-03-31",
  "acquirer": {
    "id": 4
  },
  "merchant": {
    "id": 123,
    "dba": {
      "id": 9
    },
    "sales": {
      "count": 0,
      "amount": "0.00"
    }
  },
  "user": {
    "id": 1
  },
  "split": "70.00",
  "revenue": "0.00",
  "expense": "0.00",
  "adjustment": {
    "amount": "0.00",
    "details": []
  },
  "profit": "0.00",
  "publishedOn": "2023-04-12 22:19:40",
  "held": {
    "on": null,
    "note": null,
    "releasedOn": null
  },
  "residual": {
    "id": 152330,
    "income": "0.00",
    "expenses": "0.00",
    "adjustment": {
      "amount": "0.00",
      "details": []
    },
    "netRevenue": "0.00"
  },
  "subAgent": {
    "user": {
      "id": 15
    },
    "revenue": "0.00",
    "expense": "0.00",
    "profit": "0.00",
    "publishedOn": "2023-04-12 22:19:40",
    "held": {
      "on": null,
      "note": null,
      "releasedOn": null
    }
  }
}
```

---

## Tickets

You can utilize this endpoint for our ticketing system.

You can the following:

- List all tickets

- View a specific ticket

- Create a new ticket

- Close or re-open an existing ticket

- Add a response to an existing ticket

- *Add notes to an existing ticket

- List all ticket categories

> 
*Only agent users can add notes to existing tickets. 

#### Ticket Object
| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the ticket | Integer | Yes | No | Yes |
| dba | DBA Object | Object | No | No | No |
| dba.id | Unique ID of the DBA | Integer | Yes | No | No |
| category | Category Object | Object | No | No | No |
| category.id | Unique ID of the category | Integer | Yes | Yes | No |
| title | Title of the ticket | String | Yes | Yes | No |
| text | Content of the ticket | String | No | Yes | No |
| status | Status of the ticket New Closed On Hold In Progress | ENUM | Yes | No | No |
| notifyMerchant | Notify the merchant when the ticket is created/responded, Yes No | ENUM | No | No | No |
| attentionMerchant | Notify the merchant when the ticket is created/responded with a special header - attention is needed, Yes No | ENUM | No | No | No |
| createdBy | Created By Object | Object | No | No | No |
| createdBy.id | Unique ID of the user who created the ticket | Integer | No | No | No |
| lastResponse | Last Response Object | Object | No | No | No |
| lastResponse.id | Unique ID of the last ticket response | Integer | No | No | No |
| createdOn | Date and Time when the ticket was created | Datetime | No | No | Yes |
| lastUpdatedOn | Date and Time of last update on the tickets | Datetime | No | No | Yes |
| agentLastUpdatedOn | Date and Time of last update on the agent | Datetime | No | No | Yes |

### Update Ticket Status

You can use this endpoint to Close an existing ticket or Re-Open a closed ticket.

If closing a ticket, the reason should be included:

| Field | Description | Type |
| --- | --- | --- |
| Non-Receipt | Ticket is closed out, but may be opened at a later time | String |
| Completed | Ticket is considered in a rested and final status. This ticket may not be opened and instead a new ticket should be created. | String |

#### PUT Close

`PUT https://dashboard.maverickpayments.com/api/ticket/<ticketId>/close`

```json
{
  "closedReason": "Non-Receipt"
}
```

**Response: Close** (Status 200)

```json
true
```

---

#### PUT Re-Open

`PUT https://dashboard.maverickpayments.com/api/ticket/<ticketId>/reopen`

**Response: Re-Open** (Status 200)

```json
true
```

---

### Responses

You can use this endpoint to:

- Create ticket responses
- List all responses for a specific `ticket.id`
- Upload an attachment to a response.

#### GET List

`GET https://dashboard.maverickpayments.com/api/ticket/<id>/responses`

Use this endpoint to list all responses for a specific ticket.

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 1,
      "text": "Example Response One",
      "attentionMerchant": "No",
      "creator": {
        "id": 1
      },
      "attachments": [
        {
          "id": 5573
        }
      ],
      "createdOn": "2021-01-13 09:56:47",
      "_links": {
        "self": {
          "href": "https://dashboard.maverickpayments.com/api/ticket/response/1"
        }
      }
    },
    {
      "id": 2,
      "text": "Example Response Two",
      "attentionMerchant": "No",
      "creator": {
        "id": 11
      },
      "attachments": [],
      "createdOn": "2021-10-08 14:20:28",
      "_links": {
        "self": {
          "href": "https://dashboard.maverickpayments.com/api/ticket/response/2"
        }
      }
    }
  ]
}
```

---

#### POST Create

`POST https://dashboard.maverickpayments.com/api/ticket/<id>/response`

Create a response for a specific ticket

```json
{
  "text": "Demo Example",
  "attentionMerchant": "Yes"
}
```

**Response: Create** (Status 200)

```json
{
  "id": 1,
  "text": "Demo Example",
  "attentionMerchant": "Yes",
  "creator": {
    "id": 1
  },
  "attachments": [],
  "createdOn": "2021-06-16 17:08:52"
}
```

---

#### POST Add an Attachment

`POST https://dashboard.maverickpayments.com/api/ticket/<id>/response/<responseId>/document`

Use this endpoint to add attachments to a ticket response

> 
**NOTE** To create an attachment use our Attachemnts endpoint first.

**Response: Add an Attachment** (Status 200)

```json
{
  "attachment": {
    "id": 750
  },
  "response": {
    "id": 1
  },
  "note": {
    "id": null
  }
}
```

---

### Attachments

You can use this endpoint to add an attachment to an existing ticket.

> 

**NOTE** You first need to create the ticket and then add an attachment to it.

#### GET List

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/documents`

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "attachment": {
        "id": 1919,
        "name": "someimage.png",
        "type": "image/png",
        "size": 272670,
        "createdOn": "2023-06-07 14:46:40"
      },
      "response": {
        "id": null
      },
      "note": {
        "id": 13
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/ticket/88/documents?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/ticket/88/documents?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/ticket/88/documents?page=1"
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

#### GET View

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/document/<Id>`

**Response: View** (Status 200)

```json
{
  "attachment": {
    "id": 1919,
    "name": "someimage.png",
    "type": "image/png",
    "size": 272670,
    "createdOn": "2023-06-07 14:46:40"
  },
  "response": {
    "id": null
  },
  "note": {
    "id": 13
  }
}
```

---

#### GET Download Attachment

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/document/<attachmentId>/download`

Download single document for a specific ticket.

Example:
Download attachment with `ID` 1 for a ticket with `ID` 1.

**Response: Download Attachment** (Status 200)

```
Return attachment.
```

---

#### GET Download Attachments

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/documents/download`

Download all attached documents for a specific ticket.

Example:
Download attachments for a ticket with `ID` 1.

**Response: Download Attachments** (Status 200)

```
Return zip file with attachments.
```

---

#### POST Create

`POST https://dashboard.maverickpayments.com/api/ticket/<ticketId>/document`

To use this endpoint, you must first create a ticket and upload the file using the standard upload endpoint. Once the file is uploaded, you can call this endpoint to attach it to the desired ticket.

**Response: Create** (Status 200)

```json
{
  "attachment": {
    "id": 1920
  },
  "response": {
    "id": null
  },
  "note": {
    "id": null
  }
}
```

---

#### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/ticket/<ticketId>/document/<attachmentId>`

**Response: Delete** (Status 200)

```json
true
```

---

### Categories

This endpoint is used to list all the available categories under which you can open a ticket.

#### GET List

`GET https://dashboard.maverickpayments.com/api/ticket/categories`

**Response: List** (Status 200)

```json
[
  {
    "id": 1,
    "name": "Other",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 2,
    "name": "Account Changes",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 3,
    "name": "Risk",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 4,
    "name": "Chargeback Assistance",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 5,
    "name": "Funding/Billing Inquiry",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 6,
    "name": "Document Request",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 7,
    "name": "Technical Support",
    "group": "Merchant",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 8,
    "name": "Residual Inquiry",
    "group": "Agent",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  },
  {
    "id": 9,
    "name": "Other",
    "group": "Agent",
    "parent": {
      "id": 11,
      "name": "Collections"
    }
  }
]
```

---

### Notes

You can use this endpoint for notes that are associated with a ticket.

You can do the following:

- List all notes in a ticket

- View a specific note for a ticket

- Create a ticket note

- Update a ticket note

- Add an attachment to a ticket note

Notes Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the note | Integer | No | No | Yes |
| note | The contents of the note | String | No | Yes | No |
| creator | Object | Object | No | No | No |
| creator.id | Unique ID of the user who created the note | Integer | No | No | No |

#### GET List

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/notes`

Use this endpoint to list all the notes for a specific `ticket.id`

**Response: List** (Status 200)

```
{
    "items": [
        {
            "id": 13,
            "note": "I am adding this note, please look into this matter",
            "creator": {
                "id": 14
            },
            "attachments": [
				{
					"id": 5573
				}
			],
            "createdOn": "2023-05-17 09:25:54"
        }
    ],
    "_links": {
        "self": {
            "href": "https://dashboard.maverickpayments.com/api/ticket/88/notes?page=1"
        },
        "first": {
            "href": https://dashboard.maverickpayments.com/api/ticket/88/notes?page=1"
        },
        "last": {
            "href": "https://dashboard.maverickpayments.com/api/ticket/88/notes?page=1"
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

#### GET View

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>/note/<noteId>`

**Response: View** (Status 200)

```json
{
  "id": 13,
  "note": "I am adding this note, please look into this matter",
  "creator": {
    "id": 14
  },
  "attachments": [
    {
      "id": 5573
    }
  ],
  "createdOn": "2023-05-17 09:25:54"
}
```

---

#### POST Create

`POST https://dashboard.maverickpayments.com/api/ticket/<ticketId>/note`

This endpoint is used to add notes to a ticket.

```json
{
  "note": "I am adding a new note for this ticket"
}
```

**Response: Create** (Status 200)

```json
{
  "id": 14,
  "note": "I am adding a new note for this ticket",
  "creator": {
    "id": 14
  },
  "attachments": [
    {
      "id": 5573
    }
  ],
  "createdOn": "2023-05-17 12:14:32"
}
```

---

#### PUT Update

`PUT https://dashboard.maverickpayments.com/api/ticket/<ticketId>/note/<noteId>`

You can use this endpoint to update/make corrections to an existing ticket note.

```json
{
  "note": "I am updating a note for this ticket"
}
```

**Response: Update** (Status 200)

```json
{
  "id": 14,
  "note": "This is the updated note with a fixed typo.",
  "creator": {
    "id": 14
  },
  "attachments": [
    {
      "id": 5573
    }
  ],
  "createdOn": "2023-05-17 12:14:32"
}
```

---

#### DELETE Delete

`DELETE https://dashboard.maverickpayments.com/api/ticket/<ticketId>/note/<noteId>`

Use this endpoint to delete a ticket note.

**Response: Delete** (Status 200)

```json
true
```

---

#### POST Attachments

`POST https://dashboard.maverickpayments.com/api/ticket/<ticketId>/note/<noteId>/document`

You can use this endpoint to add an attachment to an existing ticket note.

> 
**NOTE** You first need to create the note and then add an attachment to it. 

In order to add an attachment you need to first use our [Attachments](#6937871f-3321-4ff1-a6f2-20a6f925c137) endpoint to upload a file and get the file `id`

**Response: Attachments** (Status 200)

```json
{
  "attachment": {
    "id": 1919
  }
}
```

---

### GET List

`GET https://dashboard.maverickpayments.com/api/tickets`

Use this endpoint to list all of your tickets. If needing to sort in descending order, utilize `?sort=-createdOn`

**Response: List** (Status 200)

```json
{
  "items": [
    {
      "id": 88,
      "dba": {
        "id": 2
      },
      "category": {
        "id": 4
      },
      "title": "Charback Help",
      "text": "One of my merchants is inquiring about chargebacks. I need your clarification",
      "status": "New",
      "notifyMerchant": "No",
      "attentionMerchant": "No",
      "createdBy": {
        "id": 14
      },
      "attachments": [
        {
          "id": 5573
        }
      ],
      "createdOn": "2023-05-16 13:39:45",
      "lastUpdatedOn": "2023-05-16 13:39:45",
      "agentLastUpdatedOn": "2023-05-16 13:39:45"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/tickets?page=1"
    },
    "first": {
      "href": "https://dashboard.maverickpayments.com/api/tickets?page=1"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/tickets?page=1"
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

### POST Create

`POST https://dashboard.maverickpayments.com/api/ticket`

Use this endpoint to create a new ticket.

> 
When creating a ticket via AppConnect, you must explicitly provide **createdBy** value. 

The User which you want to set as creator of the ticket must have authorized the AppConnect. Example:

{
    ....
    "createdBy": {
        "id": 654
    }
}

```json
{
  "dba": {
    "id": 2
  },
  "category": {
    "id": 4
  },
  "title": "Charback Help",
  "text": "One of my merchants is inquiring about chargebacks. I need your clarification",
  "notifyMerchant": "No",
  "attentionMerchant": "No"
}
```

**Response: Create** (Status 200)

```json
{
  "id": 88,
  "dba": {
    "id": 2
  },
  "category": {
    "id": 4
  },
  "title": "Charback Help",
  "text": "One of my merchants is inquiring about chargebacks. I need your clarification",
  "status": "New",
  "notifyMerchant": "No",
  "attentionMerchant": "No",
  "createdBy": {
    "id": 14
  },
  "attachments": [
    {
      "id": 5573
    }
  ],
  "createdOn": "2023-05-16 13:39:45",
  "lastUpdatedOn": "2023-05-16 13:39:45",
  "agentLastUpdatedOn": "2023-05-16 13:39:45"
}
```

---

### GET View a specific ticket

`GET https://dashboard.maverickpayments.com/api/ticket/<ticketId>`

View all the information for a specific `ticket.id`

**Response: View a specific ticket** (Status N/A)

```json
{
  "id": 88,
  "dba": {
    "id": 2
  },
  "category": {
    "id": 4
  },
  "title": "Charback Help",
  "text": "One of my merchants is inquiring about chargebacks. I need your clarification",
  "status": "Open",
  "notifyMerchant": "No",
  "attentionMerchant": "No",
  "dueDate": null,
  "responsible": {
    "id": null
  },
  "createdBy": {
    "id": 14
  },
  "attachments": [
    {
      "id": 5573
    }
  ],
  "createdOn": "2023-05-16 13:39:45",
  "lastUpdatedOn": "2023-05-16 13:39:45",
  "agentLastUpdatedOn": "2023-05-16 13:39:45"
}
```

---

### PUT Hide

`PUT https://dashboard.maverickpayments.com/api/ticket/<ticketId>/hide`

This endpoint allows hiding or unhiding a ticket for a **merchant** or an **agent**.

#### Parameters
| Parameter | Type | Description |
| --- | --- | --- |
| from | string | Specifies who the visibility rule applies to. Possible values: Merchant, Agent. |
| hide | string | Defines the visibility behavior depending on the from value. |
**When** **`"from": "Merchant"`**

| Value | Description |
| --- | --- |
| Yes | Hide the ticket from the merchant |
| No | Make the ticket visible to the merchant |
**When** **`"from": "Agent"`**

| Value | Description |
| --- | --- |
| No | Ticket is visible to all agents |
| Root | Ticket is hidden from root agents |
| Owner | Ticket is hidden from the agent owners |
| Agent | Ticket is hidden from the assigned agent |

```json
{
  "from": "Merchant",
  "hide": "Yes"
}
```

**Response: Hide** (Status N/A)

```json
true
```

---

## Connect

Connect offers flexibility for certified solutions to integrate to the Merchant API and includes the most streamlined approach for mutual merchants to share their data to third-party systems. Connect allows third-parties to access reporting and perform various functions on behalf of merchants for an open payment ecosystem.

The two primary use cases for connect are (1) resellers looking to monetize payments by boarding their merchants on our platform, which will come with inherited permissions such as being able to process payments on behalf of the merchant for example. For software platforms looking to onboard merchants and be able to process payments in a frictionless way, Connect provides the level of flexibility needed to accomplish that, and (2) third-party solution providers which are not the reseller of record where they are provided one token with a seamless way to request merchants to provide permission to perform various functions on their behalf whether it is run reporting, manage chargebacks, or other tasks.

While not limited to the following, Connect we designed with the following in mind:

- Software platforms: many software platforms provide a solution to merchants in which an integrated payments solution only makes things easier for the merchant to run their business. Generally referred to as ISVs, you can become a reseller to onboard your merchants and perform other functions as well such as processing payments, access to reporting, and so on. As the reseller of record, an ISV would systemitcally be able to board a merchant then inherit the permission to perform these other functions. This enables the software platform to offer a integrated payments offering in which they monetize revenue on while driving a valuable solution offering to their user base of merchants.

- Payment gateways: payment gateways can streamline onboarding and other tools such as chargeback reporting by using Connect.

- Chargeback management solutions: third-party providers managing chargebacks and disputes for merchants can pull chargeback reporting, provide responses and rebuttals to disputes, and perform other neccesary functions on behalf of merchants systematically allowing a more integrated and efficient way.

- CRM solutions: CRM solutions can manage various tools to provide mutual merchants a more streamlined and robust experience when using us as the payment processor to more effeciently run their business from the CRM platform.

Interested in setting up Connect for your API integration? Contact us!

### Webhooks

#### Access Granted

Notification when new access has been granted

{
    "id": 8083,
    "module": "appConnect",
    "action": "grantAccess",
    "date": "2023-09-27 14:22:22",
    "data": {
        "appConnect": {
            "id": 13
        },
        "user": {
            "id": 22,
            "name": "John Wick"
        },
        "scope": [
            3,
            12,
            28,
            35
        ]
    }
}

#### Access Updated

Notification when modifications have been made to existing granted access

{
    "id": 8086,
    "module": "appConnect",
    "action": "updateAccess",
    "date": "2023-09-27 14:23:38",
    "data": {
        "appConnect": {
            "id": 98
        },
        "user": {
            "id": 97,
            "name": "John Wick"
        },
        "scope": [
            6,
            11,
            26,
            35
        ]
    }
}

#### Access Revoked

Notification when access has been revoked.

{
    "id": 8089,
    "module": "appConnect",
    "action": "revokeAccess",
    "date": "2023-09-27 14:24:26",
    "data": {
        "appConnect": {
            "id": 89
        },
        "user": {
            "id": 95,
            "name": "John Wick"
        },
        "scope": [
            3,
            19,
            25,
            40
        ]
    }
}

## Misc

### Address Checker

We have created a zip code database to validate all the city, state, and zip code information on the application. Use this endpoint to get the necessary ids that need to be provided in the corresponding fields on the Boarding Application.

#### GET List Countries

`GET https://dashboard.maverickpayments.com/api/countries`

Use this endpoint to list all countries and their corresponding code information

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the country | Integer | Yes | Yes | Yes |
| name | Full name of the county | String | Yes | No | Yes |
| code | Object | Object | Yes | No | Yes |
| code.alpha2 | 2 letter country code abbreviation | String | Yes | Yes | Yes |
| code.alpha3 | 3 letter country code abbreviation | String | Yes | Yes | Yes |

**Response: List Countries** (Status 200)

```json
{
  "items": [
    {
      "id": 1,
      "name": "Bangladesh",
      "code": {
        "alpha2": "BD",
        "alpha3": "BGD"
      }
    },
    {
      "id": 2,
      "name": "Belgium",
      "code": {
        "alpha2": "BE",
        "alpha3": "BEL"
      }
    },
    {
      "id": 3,
      "name": "Burkina Faso",
      "code": {
        "alpha2": "BF",
        "alpha3": "BFA"
      }
    },
    {
      "id": 4,
      "name": "Bulgaria",
      "code": {
        "alpha2": "BG",
        "alpha3": "BGR"
      }
    },
    {
      "id": 5,
      "name": "Bosnia and Herzegovina",
      "code": {
        "alpha2": "BA",
        "alpha3": "BIH"
      }
    },
    {
      "id": 6,
      "name": "Barbados",
      "code": {
        "alpha2": "BB",
        "alpha3": "BRB"
      }
    },
    {
      "id": 7,
      "name": "Wallis and Futuna",
      "code": {
        "alpha2": "WF",
        "alpha3": "WLF"
      }
    },
    {
      "id": 8,
      "name": "Saint Barthelemy",
      "code": {
        "alpha2": "BL",
        "alpha3": "BLM"
      }
    },
    {
      "id": 9,
      "name": "Bermuda",
      "code": {
        "alpha2": "BM",
        "alpha3": "BMU"
      }
    },
    {
      "id": 10,
      "name": "Brunei",
      "code": {
        "alpha2": "BN",
        "alpha3": "BRN"
      }
    },
    {
      "id": 11,
      "name": "Bolivia",
      "code": {
        "alpha2": "BO",
        "alpha3": "BOL"
      }
    },
    {
      "id": 12,
      "name": "Bahrain",
      "code": {
        "alpha2": "BH",
        "alpha3": "BHR"
      }
    },
    {
      "id": 13,
      "name": "Burundi",
      "code": {
        "alpha2": "BI",
        "alpha3": "BDI"
      }
    },
    {
      "id": 14,
      "name": "Benin",
      "code": {
        "alpha2": "BJ",
        "alpha3": "BEN"
      }
    },
    {
      "id": 15,
      "name": "Bhutan",
      "code": {
        "alpha2": "BT",
        "alpha3": "BTN"
      }
    },
    {
      "id": 16,
      "name": "Jamaica",
      "code": {
        "alpha2": "JM",
        "alpha3": "JAM"
      }
    },
    {
      "id": 17,
      "name": "Bouvet Island",
      "code": {
        "alpha2": "BV",
        "alpha3": "BVT"
      }
    },
    {
      "id": 18,
      "name": "Botswana",
      "code": {
        "alpha2": "BW",
        "alpha3": "BWA"
      }
    },
    {
      "id": 19,
      "name": "Samoa",
      "code": {
        "alpha2": "WS",
        "alpha3": "WSM"
      }
    },
    {
      "id": 20,
      "name": "Bonaire, Saint Eustatius and Saba ",
      "code": {
        "alpha2": "BQ",
        "alpha3": "BES"
      }
    },
    {
      "id": 21,
      "name": "Brazil",
      "code": {
        "alpha2": "BR",
        "alpha3": "BRA"
      }
    },
    {
      "id": 22,
      "name": "Bahamas",
      "code": {
        "alpha2": "BS",
        "alpha3": "BHS"
      }
    },
    {
      "id": 23,
      "name": "Jersey",
      "code": {
        "alpha2": "JE",
        "alpha3": "JEY"
      }
    },
    {
      "id": 24,
      "name": "Belarus",
      "code": {
        "alpha2": "BY",
        "alpha3": "BLR"
      }
    },
    {
      "id": 25,
      "name": "Belize",
      "code": {
        "alpha2": "BZ",
        "alpha3": "BLZ"
      }
    },
    {
      "id": 26,
      "name": "Russia",
      "code": {
        "alpha2": "RU",
        "alpha3": "RUS"
      }
    },
    {
      "id": 27,
      "name": "Rwanda",
      "code": {
        "alpha2": "RW",
        "alpha3": "RWA"
      }
    },
    {
      "id": 28,
      "name": "Serbia",
      "code": {
        "alpha2": "RS",
        "alpha3": "SRB"
      }
    },
    {
      "id": 29,
      "name": "East Timor",
      "code": {
        "alpha2": "TL",
        "alpha3": "TLS"
      }
    },
    {
      "id": 30,
      "name": "Reunion",
      "code": {
        "alpha2": "RE",
        "alpha3": "REU"
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/countries?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/countries?page=2"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/countries?page=9"
    }
  },
  "_meta": {
    "totalCount": 250,
    "pageCount": 9,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

#### GET List States

`GET https://dashboard.maverickpayments.com/api/country/<id>/states`

Use this endpoint to list all available state information for a specific country code.

States Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the state | Integer | Yes | Yes | Yes |
| name | Full name of the state | String | Yes | No | Yes |
| code | 2 letter state code abbreviation | String | Yes | No | Yes |

**Response: List States** (Status 200)

```json
{
  "items": [
    {
      "id": 1,
      "name": "Alabama",
      "code": "AL"
    },
    {
      "id": 2,
      "name": "Alaska",
      "code": "AK"
    },
    {
      "id": 3,
      "name": "Arizona",
      "code": "AZ"
    },
    {
      "id": 4,
      "name": "Arkansas",
      "code": "AR"
    },
    {
      "id": 5,
      "name": "California",
      "code": "CA"
    },
    {
      "id": 6,
      "name": "Colorado",
      "code": "CO"
    },
    {
      "id": 7,
      "name": "Connecticut",
      "code": "CT"
    },
    {
      "id": 8,
      "name": "Delaware",
      "code": "DE"
    },
    {
      "id": 9,
      "name": "District of Columbia",
      "code": "DC"
    },
    {
      "id": 10,
      "name": "Florida",
      "code": "FL"
    },
    {
      "id": 11,
      "name": "Georgia",
      "code": "GA"
    },
    {
      "id": 12,
      "name": "Hawaii",
      "code": "HI"
    },
    {
      "id": 13,
      "name": "Idaho",
      "code": "ID"
    },
    {
      "id": 14,
      "name": "Illinois",
      "code": "IL"
    },
    {
      "id": 15,
      "name": "Indiana",
      "code": "IN"
    },
    {
      "id": 16,
      "name": "Iowa",
      "code": "IA"
    },
    {
      "id": 17,
      "name": "Kansas",
      "code": "KS"
    },
    {
      "id": 18,
      "name": "Kentucky",
      "code": "KY"
    },
    {
      "id": 19,
      "name": "Louisiana",
      "code": "LA"
    },
    {
      "id": 20,
      "name": "Maine",
      "code": "ME"
    },
    {
      "id": 21,
      "name": "Maryland",
      "code": "MD"
    },
    {
      "id": 22,
      "name": "Massachusetts",
      "code": "MA"
    },
    {
      "id": 23,
      "name": "Michigan",
      "code": "MI"
    },
    {
      "id": 24,
      "name": "Minnesota",
      "code": "MN"
    },
    {
      "id": 25,
      "name": "Mississippi",
      "code": "MS"
    },
    {
      "id": 26,
      "name": "Missouri",
      "code": "MO"
    },
    {
      "id": 27,
      "name": "Montana",
      "code": "MT"
    },
    {
      "id": 28,
      "name": "Nebraska",
      "code": "NE"
    },
    {
      "id": 29,
      "name": "Nevada",
      "code": "NV"
    },
    {
      "id": 30,
      "name": "New Hampshire",
      "code": "NH"
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com/api/country/199/states?page=1"
    },
    "next": {
      "href": "https://dashboard.maverickpayments.com/api/country/199/states?page=2"
    },
    "last": {
      "href": "https://dashboard.maverickpayments.com/api/country/199/states?page=3"
    }
  },
  "_meta": {
    "totalCount": 62,
    "pageCount": 3,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

#### GET List Cities and Zip Codes

`GET https://dashboard.maverickpayments.com/api/country/<id>/state/<id>/zip`

Use this endpoint to list all available cities and their zip code information for a specific state code.

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| id | Unique ID of the zip code | Integer | No | No | Yes |
| zip | Object | Object | No | No | Yes |
| zip.code | Zip code | String | Yes | Yes | Yes |
| zip.type | Standard, Acceptable | ENUM | Yes | No | Yes |
| city | Object | Object | No | No | Yes |
| city.name | Full name of the city | String | Yes | Yes | Yes |
| city.type | Standard, Acceptable | ENUM | Yes | No | Yes |
| county | Full name of the county | String | Yes | No | Yes |
| state | Object | Object | No | No | Yes |
| state.id | The ID of the state | Integer | Yes | No | Yes |
| timezone | Object | Object | No | No | Yes |
| timezone.value | Name of timezone | String | No | No | Yes |
| timezone.utc | Timezone (UTC12) | ENUM | No | No | Yes |
| timezone.dst | Yes, No | ENUM | No | No | Yes |

**Response: List Cities and Zip Codes** (Status 200)

```json
{
  "items": [
    {
      "id": "72801",
      "zip": {
        "code": 90001,
        "type": "Standard"
      },
      "city": {
        "name": "Firestone Park",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72802",
      "zip": {
        "code": 90001,
        "type": "Standard"
      },
      "city": {
        "name": "Firestone Pk",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72803",
      "zip": {
        "code": 90001,
        "type": "Standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72804",
      "zip": {
        "code": 90002,
        "type": "Standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72805",
      "zip": {
        "code": 90002,
        "type": "Standard"
      },
      "city": {
        "name": "Watts",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72806",
      "zip": {
        "code": 90003,
        "type": "Standard"
      },
      "city": {
        "name": "Broadway Manchester",
        "type": "NotAcceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72807",
      "zip": {
        "code": 90003,
        "type": "Standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72808",
      "zip": {
        "code": 90004,
        "type": "Standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72809",
      "zip": {
        "code": 90004,
        "type": "Standard"
      },
      "city": {
        "name": "Oakwood",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72810",
      "zip": {
        "code": 90005,
        "type": "Standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72811",
      "zip": {
        "code": 90005,
        "type": "standard"
      },
      "city": {
        "name": "Sanford",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72812",
      "zip": {
        "code": 90006,
        "type": "standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72813",
      "zip": {
        "code": 90006,
        "type": "standard"
      },
      "city": {
        "name": "Pico Heights",
        "type": "NotAcceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72814",
      "zip": {
        "code": 90007,
        "type": "standard"
      },
      "city": {
        "name": "Dockweiler",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    },
    {
      "id": "72815",
      "zip": {
        "code": 90007,
        "type": "standard"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Default"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    }
  ],
  "_links": {
    "self": {
      "href": "/api/country/199/state/5/zip?page=1"
    }
  },
  "_meta": {
    "totalCount": 4348,
    "pageCount": 145,
    "currentPage": 1,
    "perPage": 30
  }
}
```

---

#### GET Filter by City and State

`GET https://dashboard.maverickpayments.com/api/country/199/state/5/zip?filter[city.name]=Los Angeles&filter[zip.code]=90069`

Keep in mind that you can use filters to list only specific cities or list cities for a specific zip code. We validate state, city, and zip code combinations on the Boarding Application, so make sure you are providing the correct information.

**Response: Filter by City and State** (Status 200)

```json
{
  "items": [
    {
      "id": "72963",
      "zip": {
        "code": 90069,
        "type": "Standart"
      },
      "city": {
        "name": "Los Angeles",
        "type": "Acceptable"
      },
      "county": "Los Angeles",
      "state": {
        "id": 5
      },
      "timezone": {
        "value": "Pacific",
        "utc": "-8.0",
        "dst": "Yes"
      }
    }
  ],
  "_links": {
    "self": {
      "href": "https://dashboard.maverickpayments.com//api/country/199/state/5/zip?filter%5Bcity.name%5D=Los+Angeles&filter%5Bzip.code%5D=90069&page=1"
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

### BIN Check

You can use this endpoint to get detailed information on a BIN

BIN Object

| Fields | Description | Type | Filterable | Required | Readonly |
| --- | --- | --- | --- | --- | --- |
| bin | Bank Identification Number | Integer | Yes | No | Yes |
| brand | Brand of the card | String | No | No | Yes |
| type | Debit, Credit or ChargeCard | ENUM | No | No | Yes |
| category | Category of the card | String | No | No | Yes |
| organization | Organization | String | No | No | Yes |
| country | Country | Object | No | No | Yes |
| country.name | Name of the country | String | No | No | Yes |
| country.code | ISO Code of the country | String | No | No | Yes |

#### GET Get BIN Information

`GET https://dashboard.maverickpayments.com/api/bin/<bin>`

View information for a specific BIN record.

**Response: Get BIN Information** (Status 200)

```json
{
  "bin": 403647,
  "brand": "Visa",
  "organization": "Bank Of America, National Association",
  "type": "Credit",
  "category": "Business",
  "country": {
    "name": "United States",
    "code": "US"
  }
}
```

---

