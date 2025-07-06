This is the technical writing portfolio of Sumit Kumar

# Sample Stripe API Documentation
## Introduction
-> What is Stripe; What's this API all about; Use this API for..... Finance management of online stores...
## How to connect to the Stripe API
......To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access..
## How to Authenticate to the Stripe API.
...go there... do that...obtain the API key.
Stripe API supports the following types of Authentication:
- bearer token......
Give an example of how it may look like: Authorization: bearer https:sk_test_51Rgo25P37OjfvwrabFpnPSAhXr9dwze8z35FmYhHe8qpOOBtlfv1AOnzjkPNSVi94dL2B265VtsChB6xw1Mu9Ly800yalEZkiS

## Request and Responses of the strip API
What are the requests you can use...
What can you expect as a response...
400 bad requests.....

## Functionality
What can you do using the Stripe API?
As a developer using the Stripe API, you can:
-Check the balance on a credit card.
-.....
### Balance
You can use the balance request to find out what the amount is available on the credit card

`Get` operation is only possible for this request
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses
Response will return the standard codes
Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "aud"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "aud"`
            `}`
        `]`
    `}`
`}`

#### Parameters:
-`Parameter1`- This is when you should use; Type: integer, string etc.; optional/mandatory; do we have prefix values; enter examples....