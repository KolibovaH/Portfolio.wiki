<!-- Comments: for the source of this info, use https://docs.stripe.com/api/balance/balance_object. For testing, use your Postman -->

# Sample Stripe API Documentation

## Introduction
The Stripe API is a powerful and flexible RESTful interface that enables developers to integrate payment processing into websites and applications. Whether you're building a subscription service, an online store, or a marketplace, Stripe provides secure and scalable tools to manage transactions, customers, invoices, and more.

## How to Connect and Authenticate to the Stripe API
To connect to the Stripe API, use the following base URL: `https://api.stripe.com` 

Stripe uses [API keys](https://docs.stripe.com/keys) to authenticate all API requests. To obtain your API key, you’ll first need to create an account in the [Stripe Dashboard](https://dashboard.stripe.com/).

Once registered, navigate to the [API keys section](https://dashboard.stripe.com/apikeys) of your dashboard to view and copy your **Secret key**. This key will be used to authorize your API requests.

Include the **Secret** key in the `Authorization` header as a **Bearer token** in every request.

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

## Request and Responses of the Stripe API
 ...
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
#### Responses 
Responses will return standard codes.

`Code 200: OK`

`400: Bad Request`

#### Parameters (Attributes)

##### `available` - Available funds that you can transfer or pay out.
Value - array of objects.


##### `pending` - Funds that aren’t available in the balance yet.
Value - array of objects.
