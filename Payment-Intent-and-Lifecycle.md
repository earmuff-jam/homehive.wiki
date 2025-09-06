# Payment Intent and Stripe Event lifecycle

In order to better facilitate the user workflow for each individual payment workflow, we have created this wiki to help us better understand the requirements so that we can better assist our clients.

## Payment Intent workflows

* `payment_intent.succeeded` → Payment fully succeeded (card instant, ACH after processing).
* `payment_intent.processing` → Payment is in-flight (bank transfers, ACH, etc.).
* `payment_intent.payment_failed` → Payment failed (insufficient funds, declined card, ACH reject).


## Checkout sessions, if using them.

* `checkout.session.completed` → Customer finished checkout.
> If card → usually means success immediately.

> If async method → you’ll later also get the async events below.
* `checkout.session.async_payment_succeeded` → Async payment (bank transfer/ACH) cleared successfully.
* `checkout.session.async_payment_failed` → Async payment failed after being “processing.”


## Charges

* `charge.refunded` → Refund was issued (you may want to set rent status = refunded).
* `charge.dispute.created` → A chargeback/dispute was opened.

