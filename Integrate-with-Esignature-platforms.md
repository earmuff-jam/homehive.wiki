# Integrate with Esign

In this document, we outline how we can use Esign services in our application from a architecture point of view.

## Developer Guide

The general idea behind allowing a authenticated user sign documents is fulfilled via restful apis. The events however are published via the webhook notification handler published by the third party system.

### Architecture Overview

#### API Comms 

**Key points of discussion:**
1. We expose `workspaces` to each user. In this workspace, the user can create `templates`. Once the templates are created, the user can create the `envelope`.
2. Workspaces also support `Custom Branding` which we can use ( if needed post MVP ) and has its own `workspace/id/settings` route where we can update many other fields as well.
3. The user can now send signed documents / documents for signing. To prevent tampering, once sent the data cannot be modified again.
4. We also have the feature of embedded template where we can edit a template if necessary. ( this is also post MVP )

#### Webhook Comms

1. There are many events that can be associated with. Different parties have various events, but the general idea is to populate the event response into the db table displaying the status of each signed or attempted to sign documents.


### Application Usage Guide

1. Users are displayed E-sign options in settings page. Once the user presses the `Link E-sign` button, then we create a workspace for that selected user.
2. Recent documents will also support creating templates and will display a list of all templates that the user created.
3. A good nice to have feature is to have some rate limits posted for the Esign page inside of the Esign Account Info tab.
4. Once the accounts are linked, then the user is able to Upload document in the E-sign widget under each property.

