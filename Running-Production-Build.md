# Introduction

The following document outlines the necessary steps that are required to take for a successful production build. Not to be confused with Deploying application to production environment. Currently, Homehivesolutions.com is supported by few third party systems such as
1. `Stripe` for payment services
2. `GoodSign` for e-signature purposes
3. `MailerSend` for email and marketing purposes.

## Deployment Environment and Required Steps
1. deployed in `netlify`. https://app.netlify.com/teams/earmuff-jam/projects
2. broken into serverless functions for backend heavy architecture and web layer. The web layers also consists of analytics, logging metrics and also firebase database for recordkeeping. Also web layer supports the ability to send emails.
3. both `server` and `web` layer have corresponding `.env` features and flags to maintain and support.
4. `server` flag `ADMIN_KEY` is representation of the ADMINISTRATOR KEY. Only used to manage ARPS alongside STRIPE.
5. `server` flag `INTEGRATION_KEY` is representation of the INTEGRATION KEY. Used by third party libraries to communicate with the application.
6. `server` flag `SITE_URL` is representation of the server deployment location in netlify. This is used in ARPS as a way to trigger rental reminder emails.

### Stripe Environment and Required Steps
1. 

### GoodSign Environment and Required Steps
1. 

### MailerSend Environment and Required Steps
1.

### Automatic Payment Handler System (ARPS) Environment and Required Steps
1.