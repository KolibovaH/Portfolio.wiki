<!-- Comments: for the source of this info, use https://docs.stripe.com/api/balance/balance_object. For testing, use your Postman -->

# Sample Stripe API Documentation

## Introduction
 ...what is Stripe. <desription of API> (financial services, for developers,...)

## How to Connect to the Stripe API
 ...to connect you need to use Base URL: https://api.stripe.com, register an acc on Stripe web...

## How to Authenticate to Stripe API
 ...steps..., supported authentication methods, give an example....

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
