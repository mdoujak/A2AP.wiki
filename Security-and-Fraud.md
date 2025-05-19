# Security and Fraud

A key strength of A2A payments is the enhanced security model, especially when Self-Sovereign Identity (SSI) is used to identify both the merchant and the bank. By leveraging SSI, each participant in the transaction can be cryptographically verified through decentralized credentials, ensuring that only trusted entities are involved in the payment flow. This eliminates anonymity and significantly reduces the risk of fraud, phishing, and spoofing attacks. Unlike traditional card payments, where fraud often involves compromised card data, A2A payments with SSI provide end-to-end identity assurance, reinforcing trust while maintaining privacy and regulatory compliance.

## Security Features

To take full advantage of the E-ID trust infrastructure, the following functionality must be implemented:
* merchant
  * The merchant must be a member in at least one trusted ecosystem in Switzerland. This membership enables the merchant to obtain a trust credential, to prove both identity and trustworthiness.
  * The bill VC offered by the merchant to the customer must be linked to the trust credential of the merchant (i.e. it must reference the same DID).

* customer
  * The wallet of the customer should verify the validity and integrity of both the bill VC and the trust credential of the merchant. This is optional as the real verification is handled by the bank.



## Fraud