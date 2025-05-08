<!-- NOTE: This is the LinkedIn text for adding this docs:
Technical Writing Portfolio (GitHub Wiki)
I’ve created a public documentation portfolio showcasing my technical writing skills, including:

API Documentation (Stripe)

UI Widget Tutorials (Dojo/Dijit)

How-to Guides, Validation Tips, and Troubleshooting

All written with clarity, structure, and developer usability in mind.

📎 [View the portfolio on GitHub »](https://github.com/KolibovaH/Portfolio/wiki)

<!-- Comments: for the source of this info, use https://docs.stripe.com/api/balance/balance_object. For testing, use your Postman -->

# Stripe API Documentation

## Introduction
The Stripe API is a powerful and flexible RESTful interface that enables developers to integrate payment processing into websites and applications. Whether you're building a subscription service, an online store, or a marketplace, Stripe provides secure and scalable tools to manage transactions, customers, invoices, and more.

## How to Connect and Authenticate
To connect to the Stripe API, use the following base URL: `https://api.stripe.com` 

Stripe uses [API keys](https://docs.stripe.com/keys) to authenticate all API requests. To obtain your API key, you’ll first need to create an account in the [Stripe Dashboard](https://dashboard.stripe.com/).

Once registered, navigate to the [API keys section](https://dashboard.stripe.com/apikeys) of your dashboard to view and copy your **Secret key**. This key will be used to authorize your API requests.

Include the **Secret key** in the `Authorization` header as a **Bearer token** in every request.

**Example using `curl`:**
```
curl https://api.stripe.com/v1/customers \
  -u sk_test_4eC39HqLyjWDarjtT1zdp7dc: \
  -G
```
**Example using using the `Authorization` header explicitly:**
```
curl https://api.stripe.com/v1/customers \
  -u sk_test_4eC39HqLyjWDarjtT1zdp7dc: \
  -G
```
Both examples are valid. The `-u` format is shorthand for Basic Auth, and the colon (`:`) means an empty password.

**Test in the Right Environment**

- Test mode keys (`sk_test_...`) allow you to safely simulate API interactions.

- Live mode keys (`sk_live_...`) are used in production.

Stripe’s API base URL remains the same for both test and live environments; the mode is determined by the key you use.

## Request and Responses
The Stripe API is a RESTful interface that uses standard HTTP methods and JSON payloads for communication. Each interaction with the API involves sending an HTTP request and receiving a JSON-formatted response.

### Request Format
Stripe API requests follow a consistent structure:

- **Base URL:**
```
https://api.stripe.com
```

- **HTTP Methods Used:**

`GET` – Retrieve resources (e.g., a customer or charge)

`POST` – Create or modify resources

`DELETE` – Remove resources

- **Authentication:**

Use your secret key in the `Authorization` header:
```
Authorization: Bearer sk_test_YourSecretKey

```
- **Content Type:**

Stripe expects data to be sent as `application/x-www-form-urlencoded`.

**Example (Create a Customer):**

```
curl https://api.stripe.com/v1/customers \
  -u sk_test_YourSecretKey: \
  -d "email=customer@example.com" \
  -d "name=Jane Doe"
```
### Response Format
Stripe returns a **JSON object** for every request. A successful response will include a structured object representing the resource you interacted with.

- **Success Example (`201 Created`):**
```
{
  "id": "cus_1234567890",
  "object": "customer",
  "email": "customer@example.com",
  "name": "Jane Doe",
  ...
}
```
- **Error Example (`400 Bad Request`):**
```
{
  "error": {
    "type": "invalid_request_error",
    "message": "Missing required param: email.",
    "param": "email"
  }
}

```
Stripe uses standard HTTP status codes to indicate success (`200`, `201`) or errors (`400`, `401`, `402`, etc.).

**Idempotency**

For operations like charging a card, Stripe supports **idempotency keys** to prevent duplicate transactions if a request is retried. Add the key as a header:
```
Idempotency-Key: a_unique_key_generated_by_you
```


## Functionalities (Objects)
 ...Description of what I can do with the API, there are many, but describe just one functionality...
 - check balances of credit card
 - ...
### Balance
You can use the Balance request to find out what is the balance on my credit card...

`GET` operation is possible for this request.

End-point for this operation: `{{baseUrl}}/v1/balance`

```
{
  "object": "balance",
  "available": [
    {
      "amount": 666670,
      "currency": "usd",
      "source_types": {
        "card": 666670
      }
    }
  ],
  "connect_reserved": [
    {
      "amount": 0,
      "currency": "usd"
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 61414,
      "currency": "usd",
      "source_types": {
        "card": 61414
      }
    }
  ]
}
```
#### Parameters (Attributes)

##### `available` - Available funds that you can transfer or pay out.
Value - array of objects.


##### `pending` - Funds that aren’t available in the balance yet.
Value - array of objects.
