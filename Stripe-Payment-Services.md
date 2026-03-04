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
 

#### Architecture Workflow

##### Property Owner 

1) The owner of the property is the person who needs to create the Stripe Bank Account to retrieve money.
2) The tenants pay their rent and do not need stripe account or services setup. Currently, payment via card is only accepted.
3) The owner creates a unique id associated with the stripe service. The owner then onboards themselves to stripe account services. After all Know Your
Customer (KYC) Compliance has been met and Owner is verified, the owner can then link a bank account to the platform.
4) The property owner can disconnect the platform of stripe at any time.
5) After all verification is completed, the property owner can start accepting rental payments via stripe account services.

##### Tenant 

1) The tenants do not need to create Stripe Account. Simply, they can use their credit card to pay.
2) The tenants do not have any unique id associated with them, but all actions are audited in stripe account services as well. For eg, for a test account - https://dashboard.stripe.com/test/payments
3) The tenants simply pay rent by pressing the "Pay Rent" button on their rental home page.  



#### How to install stripe && stripe cli for dev

To install stripe for development environment follow the steps listed on https://docs.stripe.com/stripe-cli/install?install-method=linux

For WSL2 environments - 
```
curl -fsSL https://packages.stripe.dev/api/security/keypair/stripe-cli-gpg/public | \
sudo gpg --dearmor -o /usr/share/keyrings/stripe.gpg

echo "deb [signed-by=/usr/share/keyrings/stripe.gpg] https://packages.stripe.dev/stripe-cli-debian-local stable main" | \
sudo tee /etc/apt/sources.list.d/stripe.list

sudo apt update
sudo apt install stripe
stripe --version

```

Login to stripe CLI via `stripe login`. 
Use business profile to open to Stripe and approve authentication; auth drops every 90 days.

#### How to test stripe in local dev environment with webhook
Change backend env file to point at localhost settings.
Add stripe webhook url. -> We need to install stripe CLI for this.
Run the backend in debug mode.
Run the client.
Meet the criteria to make payments for a property.
Attempt to pay rent. Should navigate to the checkout page and redirected with rental payments updated. If webhook is connected, rental payment would change over time; might have to refresh the page.

For all webhook connections, we need to install and login by stripe cli. Verify login before proceeding.

7. Use the command to forward stripe messages to your localhost port. Without this, stripe will not be able to use your webhook because it is deployed in different locations - localhost vs stripe webhook notification handler which is probably deployed to AWS somewhere. The stripe cli after logging in can assume that role and redirect the message to the correct place. Use the bottom one to test sandbox events using our own debug setup.

 `stripe listen --forward-to localhost:4225/.netlify/functions/<function that handles webhook>`

 `stripe listen --api-key sk_test_ --forward-to localhost:4225/.netlify/functions/<function that handles webhook>`

8. After this we get a signing secret key from stripe cli. Use that as STRIPE_WEBHOOK_SECRET.

9. Ensure you have DEV_ENV flag to true.

10. Debug the server application. 


