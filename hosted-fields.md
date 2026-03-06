# Hosted Fields

Hosted Fields allows you to create a highly customized payment page for your website or application. All fields are completely customizable to fit your web page design and branding. In order to use this functionality you need to have an API token with permission `Credit/Debit Card Payments Read and Write` assigned to it.

## How it Works

Everytime when a payment should be made, you must include our `HostedFields.js` asset into your website, then issue an `Hosted Fields Token` with which a payment can be processed. You then initialize a payment form (with the `Hosted Fields Token`) by providing the required configuration and styling for it. We will render the payment form the way you requested it and process the payment when the customer submits the form with all required data (card number, cvv, etc.). In order to make it fully functional you will need to handle all payment form events that occur on your end. We're going to notify you of these events (validation failure, validation success, 3DS started, processing start and so on), but you will need to handle them accordingly (e.g., updating the UI when required) to make the payment experience user friendly. Hosted Fields Asset URL:

`https://dashboard.maverickpayments.com/js/HostedFields.js`

## Hosted Fields Token

A `Hosted Fields Token` is required to process a hosted fields payment without exposing your API Token.

> 
Only a single payment can be made with one Hosted Fields Token. This means that for every payment you need to get fresh Hosted Fields Token  

After the payment is complete, you can use the `Hosted Fields Token` to get the tokenized card if card saving was allowed during the payment process.
To get an `Hosted Fields Token`, you need to make a call to this endpoint:

### POST Hosted Fields Token

`POST https://dashboard.maverickpayments.com/api/hosted-fields/token`

Supported Parameters:

| Fields | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| expiration | Token expiration in minutes. The maximum allowed value is 30 | Integer | 30 | No |
| terminal | The ID of your terminal on which the payment will be processed. Must be an active terminal using our Gateway | Integer | N/A | Yes |
| domain | The Website domain on which the token will be used. Please use full URL Name. E.g. https://my.website.com | String | N/A | Yes |
| saveCard | Whether you want to retrieve the tokenized card after the payment is made. Allowed values: required, optional, disabled | String | disabled | No |
| 3ds | Enable or Disable 3DS checks. | boolean | false | No |
#### `expiration` Parameter
Controls the expiration time of the token. Defaults to 15 minutes if not provided. The maximum allowed value is 30. If card saving (card tokenization) was allowed by the user during the payment process (or if you made it a requirement), you must retrieve the tokenized card while the `Hosted Fields Token` is still active.
For example if you issue an `Hosted Fields Token` with an expiration time of 10 minutes, then the payment and card token retrieval must occur within this time limit. Otherwise, you will need to issue a new `Hosted Fields Token`. **If the payment is made within the time limit but the card token is not retrieved within the same period, it will be lost and will not be available to you**

#### `terminal` Parameter
Specifies the terminal ID on which the payment will be processed. The terminal must be in `Active` status and must be an internal terminal, pointing to our gateway.

#### `domain` Parameter
Specifies the URL on which the `Hosted Fields Token` will be used and the payment form will be rendered. You need to specify the full URL. E.g: `https://my.website.com`. If your website is accessed with a port number, you need to provide it too. E.g: `https://my.website.com:3000`

#### `saveCard` Parameter
Specifies whether you want to save the tokenized card after the payment is made. Accepted values: `required`, `optional`, `disabled`.

##### `required`
The card will be tokenized and available for you to fetch after the payment is processed. A message will be rendered above the payment form submit button informing the user that their card will be saved. You are responsible for requesting the tokenized card after the payment.

##### `optional`
Card tokenization will be optional. The user will be presented with a checkbox to explicitly confirm that they want their card to be saved for future payments. If unchecked the card token will not be available for you.

##### `disabled`
This is the default value of the `saveCard` parameter. Card tokenization will not be performed and the card token will not be available to you.

#### `3ds` Parameter
Enables or disables the 3DS Verification when it is set as optional on the terminal. If the terminal you specified requires 3DS Verification, then the 3DS will be enabled by default and you wont be able to disable it in your hosted fields form. If 3DS verification is disabled on your terminal, then the 3DS will also be disabled. If you still request 3DS verification for the `Hosted Fields Token` when 3DS is disabled, an exception will be thrown.

```json
{
  "expiration": 15,
  "terminal": 3,
  "domain": "https://my.website.com",
  "saveCard": "required",
  "3ds": false
}
```

**Response: Hosted Fields Token** (Status N/A)

```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvZGFzaGJvYXJkLmludCIsInN1YiI6Ikhvc3RlZCBGaWVsZHMgQWNjZXNzVG9rZW4iLCJhdWQiOm51bGwsImV4cCI6MTc0MTcwMjY0MiwiaWF0IjoxNzQxNzAxNzQyLCJzYXZlQ2FyZCI6InJlcXVpcmVkIiwidGhyZWVkcyI6ZmFsc2UsImlmcmFtZVNyYyI6Imh0dHBzOlwvXC9kYXNoYm9hcmQuaW50XC9nYXRld2F5XC9ob3N0ZWQtZmllbGRzIiwiZG9tYWluIjoiaHR0cHM6XC9cL2xvY2FsaG9zd",
  "issued_at": 1741701742,
  "expiration": 15,
  "expires_at": "2025-03-11 14:17:22 UTC"
}
```

---

## Integration Guide

### Step 1: Include the JavaScript Library

After you have your AccessToken you can start integrating the hosted fields form into your website. First, add the `HostedFields` asset script tag to access the JavaScript Library:

<script src="https://dashboard.maverickpayments.com/js/HostedFields.js"></script>

### Step 2: Add HTML Elements for all payment fields

You need some HTML elements that will act as containers in which the separate hosted fields will be rendered. Here's an example structure:  

```html
<div id="card-number"></div>
<div id="card-expiration"></div>
<div id="card-cvv"></div>
<div id="card-holder-name"></div>
<div id="submit-button"></div>
```

### Step 3: Set the AccessToken and Configure the rest of the form

##### Main Configuration
Now you are ready to render the hosted fields form on your website. Start by setting the `Hosted Fields Token`, which you've obtained from your backend together with the payment amount. After that, you must specify all hosted fields containers together with the payment amount.

 <script>
  const form = HostedFields.create({
    token: AccessToken,
    amount: 25, // Provide the payment amount
    fields: {
      "cardNumber": {
        target: "#card-number" // This is the ID of the div element that we created above
      },
      "cardExpiration": {
        target: "#card-expiration"
      },
      "cardCvv": {
        target: "#card-cvv"
      },
      "cardHolderName": {
        target: "#card-holder-name"
      },
      "submit": {
        target: "#submit-button"
      }
    },
    shipping: {  // Optional
      address1: 'Example Address Line #1',
      country: 'US',
      city: 'Chicago',
      state: 'Illinois',
      zip: '60639'
    }
  })
  </script>

> 
Keep in mind that the `fields` object property names must be exactly as shown above: `cardNumber, cardExpiration, cardCvv, cardHolderName, submit` 

Setting Shipping data

StartFragment

In case your `Hosted Fields Token` is issued with **3DS Param** set to `true` and your customer provides an AMEX (American Express) Card you will be required to provide shipping data. You will also be informed for this via an event called **hostedFields.shippingRequired** which will occur when the customer enters his card. You can provide the shipping data in two ways:

- During initial form creation via the `shipping` property of the configuration object, see the example above.

- Using the `setShippingInfo` method on the form instance:

form.setShippingInfo({
  address1: 'Example Address Line #1',
  country: 'US',
  city: 'Chicago',
  state: 'Illinois',
  zip: '60639'
})

You can use this method together with the **hostedFields.shippingRequired** event. When receiving this event you might want to explicitly check if the `shippingRequired` flag is set to `true` on the event object. In case the user provides an AmEx card you will receive the event with flag equal to `true`, but if he changes the card to a non-AmEx card you will receive the event with flag equal to false.

form.addEventListener('hostedFields.shippingRequired', e => {
  if(e.detai.shippingRequred) {
    form.setShippingInfo({
      address1: 'Hello world',
      country: 'US',
      city: 'Hello city',
      state: 'Illinois',
      zip: '40005'
   })
  }
})

The shipping object has the following structure:

| Field | Data | Type | Required |
| --- | --- | --- | --- |
| shipping.address1 | Shipping Address | string | Yes |
| shipping.country | Shipping Country. You can use full country name or ISO2/ISO3 Code | string | Yes |
| shipping.city | City | string | Yes |
| shipping.state | State. Required when country is US | string | Mixed |
| shipping.zip | ZIP | string | Yes |
> 
For the 3DS Integration the `shipping` data is synonymous to the billing data. In case you collect and represent it as `billing` information in your app, it's still the same for your hosted fields integration. Just provide that billing data as `shipping` using the `setShippingInfo` or during the initialization with the correct object structure

### Step 4: Add styling

##### Manually Providing CSS
The object you pass to the `create` function of the `HostedFields` library supports a second property called `styles`. There, you can provide all the CSS styles needed to render the forms in your design. E.g:

 <script>
  const form = HostedFields.create({
    token: 'YOUR-ACCESS-TOKEN',
    fields: {
    },
    styles: {
      "input[type=text]": {
        'width': '100%',
        'padding': '10px',
        'border-radius': '7px',
        'border': '1px solid gray'
      },
      "input:focus, input:focus-visible, input:active": {
        'outline': 'none',
        'border-radius': '7px',
        'border': '2px solid #9eeaf9'
      },
      "input[type=text].invalid": {
        'border-color': 'red'
      },
      "input[type=text].valid": {
        'border-color': 'green'
      },
      "button[type=submit]": {
        'width': '100%',
        'border': 0,
        'padding': '7px 30px',
        'background': '#0090ff',
        'font-size': '15px',
        'color': '#fff',
        'border-radius': '6px',
      },
      "button[type=submit][disabled]": {
        'background': '#84c9ff',
        'color': '#000'
      },
      "button[type=submit]:hover ": {
        'background': '#0066b5',
      }
    }
  })
</script>

At this point your form should be rendered and visible on your webpage.

> 
Whenever an input is considered invalid we will add `invalid` className to the class attribute of the input. If the input is considered valid we will add `valid` className to the class attribute. 

##### Automatically Detecting your CSS
If you don't want to provide the CSS Manually, we can detect it automatically for you. In order for this to work you need to provide us the input's HTML with already applied styles/classes and use `useTargetStyle` flag inside the field config. E.g:

```html
<div id="card-number">
```
  <input type="text" class="form-control my-input-class" id="card-number-input">
</div>
```html
<div id="card-expiration"></div>
<div id="card-cvv"></div>
<div id="card-holder-name"></div>
<div id="submit-button"></div>
<script>
```
  HostedFields.setToken(AccessToken);
  const form = HostedFields.create({
    token: 'YOUR-ACCESS-TOKEN',
    amount: 50,
    fields: {
      "cardNumber": {
        target: "#card-number-input" // This is the ID of already styled input
        useTargetStyle: true // We tell the HostedFields to copy the styles of the target element
      },
      "cardExpiration": { 
        target: "#card-expiration",
        useTargetStyle: false, // Card expiration will be styled with the CSS provided by the `styles` object
            },
      ...
    },
    styles: {
      // ADDITIONAL STYLES
    }
  })
</script>

In the above example we create an input with our own styles (provided by the classes `form-control` and `my-input-clss`) and an id `card-number-input`, then we inform the config that this element (`#card-number-input`) will be the target element for the iframe providing the card number input and that it needs to use its styles to render the input. And you are ready to go, the iframe will copy your styles and apply them for you.

> 
Keep in mind that your original `input` element will be removed and the iframe will be inserted inside its parent. In the example above the parent is `div#card-number`.

### Step 5: Listen for Events

The `form` variable returned by our JavaScript library is an instance of **EventTarget** object. This means that you can **addEventListener** to all of the various events it emits while the user interacts with it or while the payment is processed. All of the emitted events are **CustomEvents** and they might have payload containing event related data under `event.detail` Object. Here's a full list:

| Event Name | Description | Detail |
| --- | --- | --- |
| hostedFields.ready | The form is initialized and rendered | N/A |
| hostedFields.error | Configuration or Initialization Error. E.g. Invalid Hosted Fields Token,Invalid Domain,Server Error etc. | {message: string} |
| hostedFields.validation | Validation result for a given field. Occurs while user is typing and after a payment form is submitted. | {valid: bool, field: string, message: string} |
| hostedFields.shippingRequired | Whether or not the shipping data is required. Occurs when provided card is AmEx and 3DS is enabled | {shippingRequired: bool} |
| card.type | Brand of the credit/debit card provided used by the user | string |
| submit.processing | Payment processing has started. The occurs when user submits the payment form | N/A |
| submit.result | Payment processing has finished. Can be successful or failed. Check the result field in the detail object. | {result: bool} |
| 3ds.start | 3DS Verification process has started | N/A |
| 3ds.success | 3DS Verification has been successfull | N/A |
| 3ds.failure | 3DS Verification failed | N/A |
| 3ds.end | 3DS Verification ended | N/A |
| 3ds.additional-verification | Additional 3DS Verification will be performed. Usually a 2FA Check | N/A |
Example event handlers:  

const formMessage = document.getElementById('#formMessage'); // Assume this is you notification message

// We initialized the form variable in Step 4.
form.addEventListener('3ds.start', () => formMessage.innerHtml = '3DS Verification Started');

// Form submitted event
form.addEventListener('submit.processing', () => formMessage.innerHtml = 'Your payment is being processed');

// Payment Result Event
form.addEventListener('submit.result', e => {
  const success = e.detail.result;
  // When e.detail.result is `false` you will also receive hostedFields.error event
  formMessage.innerHtml = success ? 'Payment successfull' : 'Error while processing your request';
}); 

// Shipping Required
form.addEventListener('hostedFields.shippingRequest', e => {
  if(e.data.shippingRequired) {
    form.setShippingInfo({
      address1: 'Example Address Line #1',
      country: 'US',
      city: 'Chicago',
      state: 'Illinois',
      zip: '60639'
    });
  }
})

form.addEventListener('hostedFields.error', e => {
  // Display the error message
  formMessage.innerHtml = e.detail.message;
})

form.addEventListener('hostedField.validation', e => {
  //console.log('Client integration: hostedField.validation', e.detail);
  const fieldName = e.detail.field; // field name
  const isValid = e.detail.valid; // boolean
  const message = e.detail.message; // Validation message if e.detail.valid is false
  const errorElement = document.querySelector(`.form-error.${fieldName}`);
  errorElement.innerHTML = isValid ? (message ? message : 'Invalid Value') : null;
})

### Step 6: Get the tokenized card

When a payment is completed and you did set **saveCard** parameter to `required` or `optional` (and the user gave the permission) the card token will be available for you to fetch. To do so you need make a POST request to following endpoint:

#### POST Get the tokenized card

`POST https://dashboard.maverickpayments.com/api/hosted-fields/card-token`

> 
You need to perform this call before your `Hosted Fields Token` expires.

```json
{
  "accessToken": "ACCESS-TOKEN-USED-FOR-PAYMENT"
}
```

**Response: Get the tokenized card** (Status N/A)

```
{
    "token": "TOKENIZED-CARD-STRING",
    "bin": 412493, // First 6 numbers of the card
    "exp": "2030-12-31"
}
```

---

### Add Payment Method Page

If you want to use the hosted fields functionality to create an `Add Payment Method` page to your website the process is the same as described above. Just make sure you set the `amount` parameter to **0**. And when issuing the `Hosted Fields Token` pass the **saveCard** parameter as `required`. We will make sure to render the correct submit button text so the users know they aren't paying anyting.

 <script>
  const form = HostedFields.create({
    token: 'YOUR-ACCESS-TOKEN',
    amount: 0, // Provide 0 as payment amount
    fields: {...},
    styles: {...}
  });
  </script>

After the user submits the form the **tokenized card will be available**

### Testing your integration

You can use our sandbox environment to test your integration.

`https://sandbox-dashboard.maverickpayments.com/`

Create your API Token there with permission `api-creditcard-payment-read-write` and use it to issue `Hosted Fields Token` and render a hosted fields form on your website. You can use our **test cards** to make payments and fetch tokenized cards.

