

# Account to Account Payments Wiki
* [Account to Account Payments][A2AP]
  * [A2A Sequence Diagram][A2ASD]
  * [VC Schema Definitions][schema]
    * [VC Schema: bill][bill]
    * [VC Schema: payment promise][pay]


[A2AP]: https://github.com/mdoujak/A2AP/wiki/Account-to-Account-payments
[A2ASD]: https://github.com/mdoujak/A2AP/wiki/A2A-Sequence-Diagram
[bill]: https://github.com/mdoujak/A2AP/wiki/VC-Schema:-bill
[pay]: https://github.com/mdoujak/A2AP/wiki/VC-Schema:-Payment-Promise
[schema]: https://github.com/mdoujak/A2AP/wiki/VC-Schema-Overview


# A2A Process Sequence Diagram
The following diagram gives a high level presentation of the interaction between a merchant, a holder and a bank to pay a bill. From the customers perspective this is the last step in the procurement process.


```mermaid
sequenceDiagram
      accTitle: Account to Account Payment
      accDescr: Sequence diagram for A2A using SSI technology

      merchant->>holder: bill as VC offering
      holder->>bank: VP including bill VC and account VC
      bank->>bank: payment initiation
      bank->>holder: payment promise as VC offering
      holder->> merchant: VP including payment promise
      bank->>merchant: payment over SIC
```