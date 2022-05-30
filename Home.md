This document contains:

1. Explanations around [Paypa Plane's Public APIs](https://developers.paypaplane.com/)
1. An overview of Paypa Plane's data objects/models behind the APIs
1. Sample Postman collections to help get started with Paypa Plane's Public APIs
1. Tools/resources to support the development of external applications to integrate with Paypa Plane

## Paypa Plane's Public APIs

The APIs provide a way to interact with Paypa Plane's systems by viewing and modifying the following items:

1. Event subscriptions

   The webhooks of external systems that will receive notifications about certain events.

1. Payment requests

   The central item that holds information about a customer's agreement and payment arrangement.

1. Customers

   The end users engaged with a payment request.

## Data Objects/Models

There are two key data objects/models to consider when interacting with Paypa Plane's systems:

1. Customers

    The customer object holds details about the person agreeing to a payment request. This includes:

   * Names
   * Addresses
   * Phone numbers

    <kbd>![2019-09-24_1142a](https://user-images.githubusercontent.com/5975946/65474794-76385080-dec0-11e9-83d0-7cca1b1c0b95.png)</kbd>

2. Payment requests

    The payment request object holds details about the payment arangement, agreement details and terms, payment methods and other related details. This includes:

   * Payment schedule and terms - i.e. amount, duration, frequency, etc
   * Chosen payment method - i.e. VISA, Mastercard, bank transfer, etc

    <kbd>![2019-09-24_1142b](https://user-images.githubusercontent.com/5975946/65474793-76385080-dec0-11e9-96a4-c1365c34917f.png)</kbd>

## Postman Collections

To assist in getting started with Paypa Plane's Public APIs, a Postman collection is available to demonstrate how the various API calls are made and the required payloads needed as a minimum to execute the calls.

1. Download and install the [Postman](https://www.getpostman.com/) application.
1. Download both the _collection_ and _environment_ JSON files from this repository.
1. Open _Postman_ and import the above files.
1. Switch to the `Paypa Plane Public API /v1.0` environment and update the `bearerToken` and `apiUrl` environment variables to match your target. 

    **NOTE:** For testing purposes, please set the `apiUrl` to `https://api.staging.paypaplane.com`.

    <kbd>![2019-09-25_0932](https://user-images.githubusercontent.com/5975946/65557656-76dfee00-df77-11e9-95bd-7776f6555d6e.png)</kbd>

1. You will also need to update the `accountGuid` and `siteGuid` environment variables (see screenshot above) before being able to execute the `payment-requests` POST call. The `accountGuid` and `siteGuid` values (referenced as `accountId` and `siteId` respectively in the API call body) can be retrieved from your Paypa Plane merchant account in the Paypa Plane Admin app.
1. Step through each request in the imported collection within _Postman_ to explore the available public APIs.

## Tools/Resources

1. [Calculating payments and stages](https://github.com/drivensystems/inline-examples/tree/master/javascript)

It can be difficult to know how to structure the payment request stages as they can be as simple or complex as you like. This tool will help to construct the stages object and provide some examples of what’s possible (when not familiar with the UI or system).