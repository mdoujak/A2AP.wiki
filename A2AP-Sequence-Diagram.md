# A2A Process Sequence Diagram
The following diagram gives a high level presentation of the interaction between a merchant, a holder and a bank to pay a bill. From the customers perspective this is the last step in the procurement process.


```mermaid
sequenceDiagram
      accTitle: Account to Account Payment
      accDescr: Sequence diagram for A2A using SSI technology

      participant merchant as "Merchant Checkout API"
      participant "Merchant SSI Actor" as mssi
      actor Holder
      participant "Bank SSI Actor" as bssi
      participant "Bank Payment API" as bank

      merchant->>Holder: invoice as VC offering
      Holder->>Bank: VP including invoice VC and account VC
      Bank->>Bank: payment initiation
      Bank->>Holder: payment promise as VC offering
      Holder->> Merchant: VP including payment promise
      Bank->>Merchant: payment execution over SIC
```