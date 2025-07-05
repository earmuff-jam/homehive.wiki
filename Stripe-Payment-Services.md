# Stripe Payment Services

In this document, we outline how we manage the stripe payment services for our clients. The main goal is to allow the tenant to pay via credit card of ACH. Funds go directly to a property owner's bank account. The owner does not interact with Stripe at all. All required communications are handled via netlify functions for compliance and legal reasons. 

## Pre-requisites

1. Must have a stripe account created via [here](https://dashboard.stripe.com/register)
2. Must have stripe connect setup. [Stripe connect](https://dashboard.stripe.com/settings/connect)

### Developer Guide

* Please ensure pre-requisites are met
* Created custom cloud fn `createConnectedAccount.js`
* Install stripe via `npm install stripe` and proceed with api calls.

`Note:` Required Identity and bank information are required details. Reroute once the payment is complete and let Stripe collect all required details via their own UI.
 