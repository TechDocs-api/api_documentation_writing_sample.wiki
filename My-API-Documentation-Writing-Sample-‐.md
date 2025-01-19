This is the technical writing portfolio of TechDocs-api.

#Sample Stripe API Documentation
##Introduction
  -> What is Stripe, What's this API all about, Use this API for...finance management of online-stored products...
## How to Connect to the Stripe API
...To connect to the Stripe API, go to the base URL https://api.strip.com. You also need to register for an account on stripe.com to be able to get full access.
## How to Authenticate to the Stripe API
....API secret key...
Stripe API supports the following types of authentication: ...
 - bearer token, ....
Example: Bearer (copy secret key)

## Requests and Responses of the Stripe API
What are the requests you can use, what can you expectas the response.

###Response Codes
`200: OK` if parameters are valid.
`400: Bad Request `if the parameters aren't valid.

##Funcitonality of the Stripe API (why did I want to connect to it in the first place?)
AS a developer using the Stripe API, you can ( see Stripe API documentation).
- check balance on a credit card (that is being charged) -> explain at least one functionality

###Balance (check this in postman)
You can use the balance request to find out what the available amount is on a credit card.
Possible operation: `GET` (from Postman)
Endpoint for this operation: `{{baseUrl}}/v1/balance` (from Postman)

Responses will return standard code. (from Postman)
Response Code `200: OK`


`{`
  `"object": "balance",`
  `"available": [`
    `{`
      `"amount": 0,`
      `"currency": "mxn",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `],`
  `"livemode": false,`
  `"pending": [`
    `{`
      `"amount": 0,`
      `"currency": "mxn",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `]`
`}`

####Parameters
parameter1 - This is when you should use it.
Parameter - Data Type - Required - Description (prefixed values, etc.)




