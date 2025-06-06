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

      note over merchant, bank: Initiation of the flow starts with the payment selection on the checkout page. \\ The customer select the A2AP rail.

      merchant->>mssi: deliver invoice
      mssi->>Holder: invoice as VC offering
      Holder->>bssi: VP including invoice VC and account VC
      bssi->>bssi: payment initiation
      bssi->>Holder: payment promise as VC offering
      Holder->> mssi: VP including payment promise
      bssi->>mssi: payment execution over SIC
```