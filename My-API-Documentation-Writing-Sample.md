This is the technical writing portfolio of Melinda Nelson. 

# Sample Stripe API Documentation
## Introduction
* What is Stri##pe?; What's this APi all about; Use this API for...
## How to Connect to the Stripe API
...To connect to the Stripe API, you need to use the https://api.stripe.com base URL. 
You also need to register an account on stripe.com to get full access. 

## How to authenticate to the Stripe API 
Go there...do that...obtain the API key. 
Stripe API supports the following types of authentication: 

## Request and Responses of the Stripe API

What are the requests you can use...
What can you respect as a response...

## Functionality
What can you do with the Stripe API 

As a developer using the Stripe API, you can:
* Check the balance on a credit card

### Balance 
You can use the balance request to find out

Responses will return standard codes.

Response Code 200: OK

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}
