# VC Schema: bill

The following list shows which claims should be included in a bill VC:

### Issuer Information
* issuerName – Legal name of the bill issuer (e.g. utility company)
* issuerId – Unique identifier (e.g. DID, company number)
* issueDate – Date the bill was issued
* Optional claims
  * issuerAddress – Optional physical or billing address

### Bill Details
* billId – Unique identifier for the bill (invoice or reference number)
* dueDate – Date payment is due
* billAmount – Total amount to be paid
* taxAmount – Total tax included
* taxPercentage - Percentage of tax included in billAmount
* currency – ISO currency code (e.g. "CHF", "EUR")
* Optional claims
  * description – Brief description of the billed goods/services
  * lineItems – Array of individual goods/services billed (if needed)
  * attachments – URLs or hashes of related documents (e.g. PDFs)

### Payment Instructions
* paymentReference – Payment-specific reference for reconciliation
* paymentMethod – probably a static string like "A2A"
* paymentAccount – IBAN
* Optional claims
  * paymentURL – Optional link for online payment

### Trust Layer
credentialSchema – URI to the schema definition
credentialSubject – Root object encapsulating the claims
proof – Cryptographic signature data (managed by VC infrastructure)


## Example JSON structure for a bill VC schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/schemas/bill-vc-schema.json",
  "title": "Bill Verifiable Credential",
  "type": "object",
  "required": ["credentialSchema", "credentialSubject", "proof"],
  "properties": {
    "credentialSchema": {
      "type": "string",
      "format": "uri",
      "description": "URI to the schema definition"
    },
    "credentialSubject": {
      "type": "object",
      "required": [
        "issuerName",
        "issuerId",
        "issueDate",
        "billId",
        "dueDate",
        "billAmount",
        "taxAmount",
        "taxPercentage",
        "currency",
        "paymentReference",
        "paymentMethod",
        "paymentAccount"
      ],
      "properties": {
        // Issuer Information
        "issuerName": { "type": "string" },
        "issuerId": { "type": "string" },
        "issueDate": { "type": "string", "format": "date" },
        "issuerAddress": { "type": "string" },

        // Bill Details
        "billId": { "type": "string" },
        "dueDate": { "type": "string", "format": "date" },
        "billAmount": { "type": "number" },
        "taxAmount": { "type": "number" },
        "taxPercentage": { "type": "number" },
        "currency": { "type": "string", "pattern": "^[A-Z]{3}$" },
        "description": { "type": "string" },
        "lineItems": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "itemName": { "type": "string" },
              "quantity": { "type": "number" },
              "unitPrice": { "type": "number" }
            },
            "required": ["itemName", "quantity", "unitPrice"]
          }
        },
        "attachments": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uri"
          }
        },

        // Payment Instructions
        "paymentReference": { "type": "string" },
        "paymentMethod": { "type": "string", "enum": ["A2A"] },
        "paymentAccount": { "type": "string" },
        "paymentURL": { "type": "string", "format": "uri" }
      }
    },
    "proof": {
      "type": "object",
      "description": "Cryptographic proof object as per VC spec"
    }
  }
}
```