# Subscription Services

In order to better facilitate the user workflow for each subscription workflow, we have created this wiki to help us better understand the requirements so that we can better assist our clients.

## Subscription workflow

* `checkout.session.completed` → Checkout completed. User has completed the subscription window and has returned to native window, notes updated date.
* `customer.subscription.created` → Subscription created. DOES NOT mark user subscription valid, notes created date.
* `invoice.payment_succeeded` → Subscription payment completed. DOES mark user susbscription valid, notes updated date.

## Architecture Overview

A new user is created via google email. As the user logs in, subscription guards are activated and user countdown to seven day trial period starts from here. The user can freely navigate within the application for the first seven days. After the seven days are over, the user is auto navigated to the `Settings` page and a popup is presented to the user so that the user can start / update their subscription service. Once the subscription is paid and is marked as valid by the system (please note that bank transfers take longer than card payments) the user is then navigated back to the settings page and the popup should disappear completely.

An existing user logs in. Stripe services confirm identity and verification is initiated. Once verified, the user is no longer presented with the popup. If user subscription fails, the event is marked as such in the system, and subscription guard immediately takes over.

`Please Note:` Property owners and Tenants are both presented with this subscription guard component and the text differs between the two roles.