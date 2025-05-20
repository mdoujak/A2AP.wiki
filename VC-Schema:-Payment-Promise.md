# VC Schema: Payment Promise



### Issuer (Bank) Information
* issuerName – Legal name of the issuing bank
* issuerId – Unique identifier of the bank (e.g. DID, BIC, LEI)
* issueDate – Date the payment promise is issued

### Bill Reference
* relatedBillCredential – Reference to the verifiable credential representing the bill <br/> the entire **bill proof**, as the bank received it, is embedded here. This includes the signature and identity information of the payer.


### Promise Metadata
* promiseDate – Date when the promise is made
* dueDate – Deadline by which the bank commits to fulfilling the payment
* executionTimestamp – Actual timestamp of payment execution (if fulfilled)
* Optional cleims
  * conditions – Optional field describing conditional terms (e.g. "subject to delivery")
  * status – E.g. "promised", "fulfilled", "cancelled"
 

### Trust and VC Metadata
* credentialSchema – URI pointing to this schema definition
* credentialSubject – Object containing the above claims
* proof – Cryptographic signature ensuring authenticity and integrity

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/schemas/payment-promise-vc.json",
  "title": "Payment Promise Verifiable Credential",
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
        "relatedBillCredential",
        "promiseDate",
        "dueDate"
      ],
      "properties": {
        // Issuer (Bank) Information
        "issuerName": {
          "type": "string",
          "description": "Legal name of the issuing bank"
        },
        "issuerId": {
          "type": "string",
          "description": "Unique identifier of the bank (e.g. DID, BIC, LEI)"
        },
        "issueDate": {
          "type": "string",
          "format": "date",
          "description": "Date the payment promise is issued"
        },

        // Bill Reference
        "relatedBillCredential": {
          "type": "object",
          "description": "Embedded verifiable credential representing the original bill",
          "additionalProperties": true
        },

        // Promise Metadata
        "promiseDate": {
          "type": "string",
          "format": "date",
          "description": "Date when the promise is made"
        },
        "dueDate": {
          "type": "string",
          "format": "date",
          "description": "Deadline by which the payment should be fulfilled"
        },
        "executionTimestamp": {
          "type": "string",
          "format": "date-time",
          "description": "Timestamp when the payment was executed"
        },
        "conditions": {
          "type": "string",
          "description": "Conditional terms under which the promise is valid"
        },
        "status": {
          "type": "string",
          "enum": ["promised", "fulfilled", "cancelled"],
          "description": "Current status of the payment promise"
        }
      }
    },
    "proof": {
      "type": "object",
      "description": "Cryptographic proof in accordance with the Verifiable Credentials standard",
      "additionalProperties": true
    }
  }
}
```
