## Integrate with Docusign

In this document, we outline how we manage the ability to sign documents and view them for future use.

### Developer Guide

1. Install the docusign sdk. [ npm install --save docusign-esign ]
2. Use provided "api" to manage "envelope" ( aka the individual record of document )

### Architecture Overview

There is no concept of individual docusign accounts in this scenario. Every user is allocated the ability to use docusign when communicating between tenants. A general conceptual diagram workflow can consists of multiple edge cases. In our scenario of "Creating a lease document" - we can simply allow the property owner to send a pre-defined template of lease agreement to the tenant. The validity of the document is going to be handled by "Docusign" itself. To view a list of signed documents, we should display a dropdown of each individual record and fetch those data from docusign to display them. If the document itself is not that huge, we can probably just persist it in our db.


#### Developer view

To ensure that our clients get same feedback loop like what we have exposed in stripe, we want to surface same workflow as we have in stripe. 

1. The client presses "Link Docusign" button to connect their account to docusign account. We should update the user db with associated values.  `docusignAccountId` and `docusignAccountIsActive`. We probably do not need `docusignAccountType` type.

2.  





