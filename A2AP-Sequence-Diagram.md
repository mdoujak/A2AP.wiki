# A2A Process Sequence Diagram
The following diagram gives a high level presentation of the interaction between a merchant, a holder and a bank to pay a bill. From the customers perspective this is the last step in the procurement process.


```mermaid
sequenceDiagram
      accTitle: Account to Account Payment
      accDescr: Sequence diagram for A2A using SSI technology

      participant merchant as Merchant Checkout API
      participant mssi as Merchant SSI Actor
      actor Holder
      participant bssi as Bank SSI Actor
      participant bank as Bank Payment API

      note over merchant, bank: Initiation of the flow starts with the payment selection on the checkout page.<br/>The customer select the A2AP rail.

      merchant->>mssi: deliver invoice

      note over merchant, bank: this is where the A2AP simulation starts. 
      mssi->>Holder: Merchant presents QR Code to the Holder.<br/>This is an offer for a VC
      Holder->>Holder: Customer accepts the VC offer containing the invoice.
      note over merchant, bank: Phase 1: The Holder connects to the Bank<br/>to authenticate with Bank ID VC and<br/>present the invoice VC 
      Holder->>bssi: VP including invoice VC and account VC to the Bank
      note over merchant, bank: The authentication was successful, the validation of the invoice and the Merchant were successful, and the Bank now processes the invoice.
      bssi->>bssi: payment initiation
      bssi->>Holder: payment promise as VC offering
      Holder->> mssi: VP including payment promise
      bssi->>mssi: payment execution over SIC
```