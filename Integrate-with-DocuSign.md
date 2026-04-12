## ~~Integrate with Docusign~~ Deprecated

In this document, we outline how we manage the ability to sign documents and view them for future use.

### Developer Guide

1. Install the docusign sdk. [ npm install --save docusign-esign ]
2. Use provided "api" to manage "envelope" ( aka the individual record of document )

### Architecture Overview

There is no concept of individual docusign accounts in this scenario. Every user is allocated the ability to use docusign when communicating between tenants. A general conceptual diagram workflow can consists of multiple edge cases. In our scenario of "Creating a lease document" - we can simply allow the property owner to send a pre-defined template of lease agreement to the tenant. The validity of the document is going to be handled by "Docusign" itself. To view a list of signed documents, we should display a dropdown of each individual record and fetch those data from docusign to display them. If the document itself is not that huge, we can probably just persist it in our db.


#### Developer view : General Idea

To ensure that our clients get same feedback loop like what we have exposed in stripe, we want to surface same workflow as we have in stripe. 

1. The client presses "Link Docusign" button to connect their account to docusign account. We should update the user db with associated values.  `docusignAccountId` and `docusignAccountIsActive`. We probably do not need `docusignAccountType` type.

2. Since the client is using the application provided "docusign" variation, the user does not need to log in or establish connection with the 3rd party vendor. Here, it is `docusign`.

3. The client should then see associated account number and status.

#### Developer View : Widget mode

1. This is how the client ( both the property owner and renter ) access and use docusign.
2. We expose a `button` component on the widget to allow property owners to add documents.
3. This `Add Document` button component would open a dialog box where users can upload a `.docx` file.
4. We then allow users simple operations to manipulate the document.
5. The document widget should display a list of previously signed or attempted to sign documents. We can store a 
link that the users can view the document later on. Lets also be aware of the validation time because of all security purposes as well.





