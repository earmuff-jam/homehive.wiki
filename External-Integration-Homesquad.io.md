The purpose of this document is to provide a schematic guide to use the ability to create invoice pdf via the application.

## Overview

To create an invoice pdf third party vendors can attempt a HTTP `POST` request with authorized 

1. Request URL `http://homehivesolutions.com/.netlify/functions/0019_create_invoice`
2. Request Method `POST`
3. Requires API key `yes`

### Schema
Invoice Fields
| Field         | Type              | Required | Notes |
|--------------|-------------------|----------|-------|
| title        | string            | yes      | Invoice main title |
| caption      | string            | no       | Centered subtitle under title |
| note         | string            | no       | Freeform note or explanation for the invoice |
| startDate    | ISO string        | yes      | Beginning of billing period |
| endDate      | ISO string        | yes      | End of billing period |
| taxRate      | string            | yes      | Percentage (e.g. "1.00") parsed as decimal |
| invoiceHeader| string            | no       | Section header, usually for item table |
| lineItems    | array<object>     | yes      | Items or services being billed |
| updatedOn    | ISO string        | yes      | Timestamp for PDF creation |
| invoiceStatus| object            | yes      | Controls invoice badge/status display |

LineItem Object
| Field            | Type   | Required | Notes |
|------------------|--------|----------|-------|
| category.label   | string | yes      | Display name (e.g. "Services") |
| category.value   | string | yes      | Internal identifier (e.g. "services") |
| description      | string | yes      | Description of the line item |
| caption          | string | no       | Optional extra info |
| quantity         | string | yes      | Quantity as string |
| price            | string | yes      | Price per unit as string |
| payment          | string | yes      | Payment applied as string |
| paymentMethod    | string | no       | Optional method (Cash/Zelle/etc.) |

InvoiceStatus Object
| Field    | Type    | Required | Notes |
|---------|---------|----------|-------|
| id      | number  | yes      | Unique numeric ID |
| label   | string  | yes      | Status label ("Paid", "Draft", etc.) |
| selected| boolean | no       | True if selected |
| display | boolean | no       | True if badge should render |

### Sample Request
```
{
  "title": "Water Repair",
  "caption": "Water repair invoice details",
  "note": "Had to fix the concrete flooring as well. The leakage was in the inner beam. Fixed leak and patched concrete as well.",
  "startDate": "2026-01-01T06:00:00.000Z",
  "endDate": "2026-01-02T06:00:00.000Z",
  "taxRate": "1.00",
  "invoiceHeader": "Invoice Details",
  "lineItems": [
    {
      "category": { "label": "Services", "value": "services" },
      "description": "Break concrete foundation",
      "quantity": "1",
      "price": "273.00",
      "payment": "0",
      "paymentMethod": "Cash"
    },
    {
      "category": { "label": "Services", "value": "services" },
      "description": "Fix water pipe line",
      "quantity": "1",
      "price": "345.00",
      "payment": "0",
      "paymentMethod": "Cash"
    },
    {
      "category": { "label": "Fees", "value": "fees" },
      "description": "Labor",
      "quantity": "1",
      "price": "240.00",
      "payment": "0",
      "paymentMethod": "Cash"
    }
  ],
  "updatedOn": "2026-01-24T17:09:03.597Z",
  "invoiceStatus": {
    "label": "Paid",
  }
}

```

#### Sample Response
<img width="1028" height="835" alt="image" src="https://github.com/user-attachments/assets/9f22d98f-ba76-451b-8a4c-73a5e034d5d9" />
