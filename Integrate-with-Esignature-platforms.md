# Integrate with Esign

In this document, we outline how we can use Esign services in our application from a architecture point of view.

## Developer Guide

The general idea behind allowing a authenticated user sign documents is fulfilled via restful apis. The events however are published via the webhook notification handler published by the third party system.

### Architecture Overview

#### API Comms 

1. We expose an endpoint to display the status of the selected Esign platform. This is used to signal the user that the webapp can proceed wit h the docusign stuffs.

2. We also then expose an endpoint `POST /templates` so that user can upload a new template to the system.

3. After the template is created for the user to use / re-use, the property owner then can instantiate `the envelope`.

4. The envelope is the document that needs to be signed by respective parties. Most third parties can send emails but some require manual intervention. The document signing apps that require manual intervention will require a seperate api call to fulfill.

#### Webhook Comms

1. There are many events that can be associated with. Different parties have various events, but the general idea is to populate the event response into the db table displaying the status of each signed or attempted to sign documents.
