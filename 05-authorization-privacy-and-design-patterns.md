# Chapter 05: Authorization, Privacy & Design Patterns

> **Goal:** Deeply understand Daml's authorization model, how privacy works in practice, and learn the key design patterns for multi-party workflows.

---

## 1. The Authorization Model in Depth

### Three Roles in Daml Authorization

| Role | Declared With | Can Do |
|---|---|---|
| **Signatory** | `signatory` | Authorizes contract creation; is a permanent stakeholder |
| **Observer** | `observer` | Can see the contract; is a stakeholder |
| **Controller** | `controller` (in choices) | Can exercise a specific choice |

### Authorization Rules

1. **Creating a contract** requires authorization from **all signatories**.
2. **Exercising a choice** requires authorization from **all controllers**.
3. **Archiving a contract** requires authorization from **all signatories** (by default).

### How Authorization Works in Transactions

When you submit a command to create a contract, the submitting party must be authorized to act on behalf of **all signatories**. In practice:

- If Alice submits a command to create a contract where `signatory alice, bob`, the command fails unless Bob also authorizes it.
- This is typically handled through **multi-party submission** or by having a template where one party creates and the other accepts.

```haskell
-- This CANNOT be created by Alice alone:
template Agreement
  with
    partyA: Party
    partyB: Party
  where
    signatory partyA, partyB  -- Both must authorize

-- Solution: Use a proposal pattern
template AgreementProposal
  with
    partyA: Party
    partyB: Party
  where
    signatory partyA  -- Only A needs to authorize the proposal
    observer partyB

    choice Accept : ContractId Agreement
      controller partyB  -- B accepts
      do
        archive self
        create Agreement with partyA, partyB  -- Now both authorize
```

---

## 2. Privacy in Practice

### Sub-Transaction Privacy

The most powerful privacy feature in Canton is **sub-transaction privacy**: different stakeholders see different parts of a transaction.

```haskell
-- Alice has an asset she wants to sell to Bob for $100
-- Charlie is an auditor who should only see the asset transfer, not the payment

template AssetTransfer
  with
    seller: Party  -- Alice
    buyer: Party   -- Bob
  where
    signatory seller, buyer

template Payment
  with
    payer: Party   -- Bob
    payee: Party   -- Alice
    amount: Decimal
  where
    signatory payer, payee

template Settlement
  with
    operator: Party
    assetCid: ContractId AssetTransfer
    paymentCid: ContractId Payment
  where
    signatory operator

    choice Execute : ()
      controller operator
      do
        exercise assetCid Complete
        exercise paymentCid Settle
```

### Projection (What Each Party Sees)

When a transaction executes, each stakeholder receives a **projection** — their view of the transaction:

```
Full Transaction Tree:
    Create Settlement
    ├── Exercise AssetTransfer.Complete
    │   ├── Archive AssetTransfer
    │   └── Create Asset (transferred)
    └── Exercise Payment.Settle
        ├── Archive Payment
        └── Create Receipt

Alice's View (stakeholder on AssetTransfer + Payment):
    Sees everything above

Bob's View (stakeholder on AssetTransfer + Payment):
    Sees everything above

Charlie's View (not a stakeholder on anything):
    Sees NOTHING
```

### Adding Observers for Transparency

If you want an auditor to see part of a transaction, add them as an observer on specific contracts:

```haskell
template AssetTransfer
  with
    seller: Party
    buyer: Party
    auditor: Party
  where
    signatory seller, buyer
    observer auditor  -- auditor sees this contract

    choice Complete : ()
      controller seller, buyer
      do
        archive self
        create Asset with owner = buyer
        -- auditor sees: Archive AssetTransfer, Create Asset
        -- auditor does NOT see the Payment part
```

---

## 3. Design Pattern: Proposal-Accept

The most fundamental multi-party pattern. Used when two or more parties need to agree on something:

```haskell
template TradeProposal
  with
    proposer: Party
    acceptor: Party
    offerAsset: Text
    requestAsset: Text
    quantity: Decimal
  where
    signatory proposer
    observer acceptor

    choice Accept : ContractId Trade
      controller acceptor
      do
        archive self
        create Trade with
          partyA = proposer
          partyB = acceptor
          offerAsset
          requestAsset
          quantity

    choice Cancel : ()
      controller proposer
      do
        archive self

template Trade
  with
    partyA: Party
    partyB: Party
    offerAsset: Text
    requestAsset: Text
    quantity: Decimal
  where
    signatory partyA, partyB

    choice Execute : ()
      controller partyA, partyB
      do
        archive self
```

---

## 4. Design Pattern: Delegation

Delegation allows one party to act on behalf of another:

```haskell
template Delegation
  with
    delegator: Party
    delegate: Party
    scope: Text
  where
    signatory delegator
    observer delegate

    choice Revoke : ()
      controller delegator
      do
        archive self

template ManagedAsset
  with
    owner: Party
    manager: Party
    value: Decimal
  where
    signatory owner
    observer manager

    choice Sell : ContractId ManagedAsset
      with
        newOwner: Party
        salePrice: Decimal
      controller manager
      do
        archive self
        create ManagedAsset with owner = newOwner, manager, value = salePrice
```

---

## 5. Design Pattern: State Machine

Model a contract that goes through multiple states:

```haskell
data OrderState = Created | Paid | Shipped | Delivered | Cancelled

template Order
  with
    buyer: Party
    seller: Party
    item: Text
    price: Decimal
    state: OrderState
  where
    signatory buyer, seller

    choice Pay : ContractId Order
      controller buyer
      do
        assertMsg "Must be in Created state" (state == Created)
        archive self
        create Order with buyer, seller, item, price, state = Paid

    choice Ship : ContractId Order
      with trackingNumber: Text
      controller seller
      do
        assertMsg "Must be in Paid state" (state == Paid)
        archive self
        create Order with buyer, seller, item, price, state = Shipped

    choice ConfirmDelivery : ContractId Order
      controller buyer
      do
        assertMsg "Must be in Shipped state" (state == Shipped)
        archive self
        create Order with buyer, seller, item, price, state = Delivered

    choice Cancel : ContractId Order
      controller buyer, seller
      do
        assertMsg "Cannot cancel delivered orders" (state /= Delivered)
        archive self
        create Order with buyer, seller, item, price, state = Cancelled
```

---

## 6. Design Pattern: Factory

A factory template creates and manages other contracts:

```haskell
template AssetRegistry
  with
    operator: Party
  where
    signatory operator

    choice RegisterAsset : ContractId RegisteredAsset
      with
        assetId: Text
        owner: Party
        metadata: Text
      controller operator
      do
        create RegisteredAsset with registry = self, assetId, owner, metadata

template RegisteredAsset
  with
    registry: ContractId AssetRegistry
    assetId: Text
    owner: Party
    metadata: Text
  where
    signatory registry
    observer owner

    choice Transfer : ContractId RegisteredAsset
      with newOwner: Party
      controller owner
      do
        archive self
        create RegisteredAsset with registry, assetId, owner = newOwner, metadata
```

---

## 7. Design Pattern: Auction

```haskell
template Auction
  with
    seller: Party
    item: Text
    minimumBid: Decimal
    endTime: Time
  where
    signatory seller

    choice Bid : ContractId Auction
      with
        bidder: Party
        bidAmount: Decimal
      controller bidder
      do
        now <- getTime
        assertMsg "Auction ended" (now < endTime)
        assertMsg "Bid too low" (bidAmount >= minimumBid)
        archive self
        create Auction with seller, item, minimumBid = bidAmount, endTime

    choice Close : ContractId Sale
      controller seller
      do
        now <- getTime
        assertMsg "Auction not ended yet" (now >= endTime)
        archive self
        create Sale with seller, buyer = seller, item, price = minimumBid
```

---

## 8. Composition — Multi-Step Atomic Transactions

Daml's power comes from **composing** multiple operations in a single atomic transaction:

```haskell
template AtomicSwap
  with
    alice: Party
    bob: Party
    aliceAssetCid: ContractId Token
    bobAssetCid: ContractId Token
  where
    signatory alice, bob

    choice Execute : ()
      controller alice, bob
      do
        aliceAsset <- fetch aliceAssetCid
        bobAsset <- fetch bobAssetCid
        assertMsg "Wrong owner" (aliceAsset.owner == alice)
        assertMsg "Wrong owner" (bobAsset.owner == bob)
        archive aliceAssetCid
        archive bobAssetCid
        create Token with issuer = aliceAsset.issuer, owner = bob, amount = aliceAsset.amount
        create Token with issuer = bobAsset.issuer, owner = alice, amount = bobAsset.amount
```

This entire swap is **atomic** — either both tokens transfer or neither does. No HTLCs needed.

---

## 9. Privacy Design Principles

### Principle 1: Minimal Stakeholder Set

Only include parties as signatories/observers who **need** to see the contract.

### Principle 2: Separate Sensitive Data

Split sensitive operations into separate contracts so different stakeholders see different things.

### Principle 3: Use Disclosure Deliberately

Daml has **explicit contract disclosure** for sharing contracts with non-stakeholders. Use it sparingly.

---

## 10. Common Authorization Patterns

### Pattern: Multi-Sig (N-of-M)

```haskell
template MultiSigProposal
  with
    signers: [Party]
    threshold: Int
    confirmations: [Party]
    action: Text
  where
    signatory signers

    choice Confirm : ContractId MultiSigProposal
      with confirmer: Party
      controller confirmer
      do
        assertMsg "Not a signer" (elem confirmer signers)
        assertMsg "Already confirmed" (notElem confirmer confirmations)
        let newConfirms = confirmations ++ [confirmer]
        archive self
        if length newConfirms >= threshold
          then create ExecutedAction with action, authorizedBy = newConfirms
          else create MultiSigProposal with signers, threshold, confirmations = newConfirms, action
```

---

## Exercises

1. **Supply Chain Privacy:** Design a supply chain with manufacturer, distributor, and retailer where each party only sees relevant data.

2. **Multi-Step Workflow:** Implement a loan approval process with borrower, underwriter, and bank — each step visible only to relevant parties.

3. **Authorization Challenge:** Design a custodian system where a custodian manages assets for multiple clients, but each client only sees their own assets.

---

## Next Steps

→ [Chapter 06: Contract Keys, Interfaces & Time](./06-contract-keys-interfaces-and-time.md)