The goal here is to create the ability to invoke auto renew feature with EsignX. The auto renew is tied to the property. If the selected property has auto renew capability, then at the time of auto renew, we send in a new EsignX document so that the tenant can sign the template lease.

# Description

When the property owner creates their property, they have the ability to tie or tenant to that property. This tenant and property association has the ability to invoke auto renew features. If a selected property is auto renewed with its existing tenant, we send a new document to the tenant so that they can sign the same document, hence, completing the auto renew feature.

# Requirements
1. The property must have a tenant associated.
2. The association between the tenant and the property must include auto renew features.
3. During the association between the tenant and the property, the creator has the ability to set up the day in which the auto renew suit execute.
4. The ETSS token must be fulfilled to execute the prepared document.
5. The new lease would have the rent amount alongside the adjusted projected rent increase. However, the security deposit shall remain the same since the same tenant does not pay for a new security deposit.

## Architecture Overview
Using firebase document strategy, we save the populated form fields alongside the signature replacement boxes into the database. During the timer for to renew, we update the same document with the new form fields alongside the signature replacement boxes. We also taken to consideration the projected rent increase for the upcoming year. 



