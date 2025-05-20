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
