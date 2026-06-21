# Chapter 04: Contract Templates & Choices

> **Goal:** Master the core building blocks of Daml smart contracts — templates, signatories, observers, choices, and the archive/create lifecycle.

---

## 1. Template Anatomy

A **template** is the blueprint for a contract. Every contract instance on the ledger is an instantiation of a template.

```haskell
template Asset
  with
    -- FIELDS: the data stored in each contract instance
    issuer: Party
    owner: Party
    name: Text
    quantity: Decimal
  where
    -- SIGNATORY: who authorizes the creation of this contract (required)
    signatory issuer

    -- OBSERVER: additional parties who can see this contract (optional)
    observer owner

    -- AGREEMENT: human-readable text stored with the contract
    agreement "Issuer issues quantity of name to owner"

    -- CHOICES: the actions that can be taken on this contract
    choice Transfer : ContractId Asset
      with
        newOwner: Party
      controller owner
      do
        archive self
        create Asset with
          issuer
          owner = newOwner
          name
          quantity
```

### Template Components

| Component | Required | Purpose |
|---|---|---|
| `template Name with` fields | Yes | Define the contract's data structure |
| `signatory` | Yes | Parties who authorize creation and are stakeholders |
| `observer` | No | Additional parties who can see the contract |
| `agreement` | No | Human-readable contract text |
| `choice` | No | Actions that transform the contract |
| `key` | No | Stable lookup key (Chapter 6) |

---

## 2. Signatories and Observers

### Signatories

**Signatories** are the parties who authorize the contract's existence:

```haskell
template Invoice
  with
    seller: Party
    buyer: Party
    amount: Decimal
  where
    signatory seller, buyer  -- both must authorize the invoice
```

Key rules:
- Every contract **must** have at least one signatory.
- Signatories **cannot change** after creation.
- All signatories see the contract and all its updates.
- Signatories must authorize the contract's creation.

### Observers

**Observers** are parties who can see the contract but don't authorize it:

```haskell
template Invoice
  with
    seller: Party
    buyer: Party
    auditor: Party
    amount: Decimal
  where
    signatory seller, buyer
    observer auditor  -- auditor can see but doesn't authorize
```

### Stakeholders

The **stakeholders** of a contract are the union of signatories and observers. These are the parties who can see the contract and are notified of changes.

---

## 3. Creating Contracts

```haskell
-- Creating a contract returns a ContractId
cid : ContractId Asset <- create Asset with
  issuer = alice
  owner = bob
  name = "Gold Certificate"
  quantity = 100.0
```

### In a Choice

```haskell
template AssetFactory
  with
    issuer: Party
  where
    signatory issuer

    choice MintAsset : ContractId Asset
      with
        owner: Party
        name: Text
        quantity: Decimal
      controller issuer
      do
        create Asset with issuer, owner, name, quantity
```

### In Daml Script

```haskell
script do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"
  cid <- submit alice do
    create Asset with
      issuer = alice
      owner = bob
      name = "Gold"
      quantity = 100.0
  pure cid
```

---

## 4. Archiving Contracts

Archiving **consumes** a contract — it's removed from the active set:

```haskell
-- Archive by contract ID
archive cid

-- Archive the current contract (inside a choice)
archive self
```

### The Archive Choice

Every template automatically gets an `Archive` choice where all signatories must authorize:

```haskell
-- Implicitly added to every template:
choice Archive : ()
  controller <all signatories>
  do
    archive self
```

You can override it:

```haskell
template Document
  with
    author: Party
    reader: Party
  where
    signatory author
    observer reader

    choice Archive : ()
      controller author  -- only the author can archive
      do
        archive self
```

---

## 5. Choices

### Basic Choice

```haskell
template Counter
  with
    owner: Party
    count: Int
  where
    signatory owner

    choice Increment : ContractId Counter
      controller owner
      do
        archive self
        create Counter with owner, count = count + 1
```

### Choice With Arguments

```haskell
template Account
  with
    owner: Party
    balance: Decimal
  where
    signatory owner

    choice Withdraw : ContractId Account
      with amount: Decimal
      controller owner
      do
        assertMsg "Insufficient funds" (balance >= amount)
        archive self
        create Account with owner, balance = balance - amount
```

### Consuming vs. Non-Consuming

By default, choices **consume** the contract (archive it). Use `nonconsuming` for reads:

```haskell
    -- Consuming: archives and recreates
    choice Deposit : ContractId Account
      with amount: Decimal
      controller owner
      do
        archive self
        create Account with owner, balance = balance + amount

    -- Non-consuming: doesn't archive
    nonconsuming choice CheckBalance : Decimal
      controller owner
      do
        return balance
```

### Controller

The **controller** is the party authorized to exercise the choice — replaces `require(msg.sender == ...)`:

```haskell
    choice Transfer : ContractId Asset
      with newOwner: Party
      controller owner  -- only owner can transfer
      do
        archive self
        create Asset with issuer, owner = newOwner

    choice Recall : ()
      controller issuer  -- only issuer can recall
      do
        archive self
```

### Multiple Controllers (Any Of)

```haskell
    choice Terminate : ()
      controller owner, issuer  -- any one can exercise
      do
        archive self
```

---

## 6. Exercising a Choice

```haskell
-- In Daml Script
script do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"

  cid <- submit alice do
    create Asset with issuer = alice, owner = bob, name = "Gold", quantity = 100.0

  newCid <- submit bob do
    exercise cid Transfer with newOwner = alice

  pure newCid
```

### Exercising from Another Choice

```haskell
template Marketplace
  with
    operator: Party
  where
    signatory operator

    choice Buy : ContractId Asset
      with
        assetCid: ContractId Asset
        buyer: Party
      controller buyer
      do
        exercise assetCid Transfer with newOwner = buyer
```

---

## 7. `self` and `this`

Inside a choice, `self` refers to the contract ID, and the contract's fields are directly in scope:

```haskell
template Asset
  with
    issuer: Party
    owner: Party
    name: Text
    quantity: Decimal
  where
    signatory issuer
    observer owner

    choice Split : (ContractId Asset, ContractId Asset)
      with splitAmount: Decimal
      controller owner
      do
        assertMsg "Cannot split" (quantity > splitAmount)
        archive self
        -- `this` refers to the full Asset record
        cid1 <- create this with quantity = splitAmount
        cid2 <- create this with quantity = quantity - splitAmount
        pure (cid1, cid2)
```

---

## 8. The Update Type

Choices execute in the `Update` monad — atomic computations with ledger effects:

| Operation | Syntax | Effect |
|---|---|---|
| Create | `create Template with ...` | Creates a new contract |
| Archive | `archive cid` | Archives a contract by ID |
| Exercise | `exercise cid ChoiceName with ...` | Exercises a choice |
| Fetch | `fetch cid` | Reads a contract (for validation) |
| Assert | `assertMsg "..." condition` | Aborts if False |
| Return | `return value` | Return a value (non-consuming) |
| Get time | `getTime` | Get the current ledger time |

---

## 9. Real-World Example: Issuable Token

```haskell
module IssuableToken where

template Token
  with
    issuer: Party
    owner: Party
    amount: Decimal
  where
    signatory issuer
    observer owner

    agreement "issuer issues amount tokens to owner"

    choice Transfer : ContractId Token
      with
        newOwner: Party
        transferAmount: Decimal
      controller owner
      do
        assertMsg "Insufficient balance" (amount >= transferAmount)
        archive self

        when amount > transferAmount do
          create Token with issuer, owner, amount = amount - transferAmount

        create Token with issuer, owner = newOwner, amount = transferAmount

    choice Merge : ContractId Token
      with otherCid: ContractId Token
      controller owner
      do
        otherToken <- fetch otherCid
        assertMsg "Different issuers" (otherToken.issuer == issuer)
        assertMsg "Different owners" (otherToken.owner == owner)
        archive self
        archive otherCid
        create Token with issuer, owner, amount = amount + otherToken.amount

    choice Burn : ()
      with burnAmount: Decimal
      controller owner
      do
        assertMsg "Insufficient balance" (amount >= burnAmount)
        archive self
        when amount > burnAmount do
          create Token with issuer, owner, amount = amount - burnAmount

template TokenFactory
  with
    issuer: Party
  where
    signatory issuer

    choice Mint : ContractId Token
      with
        recipient: Party
        amount: Decimal
      controller issuer
      do
        assertMsg "Amount must be positive" (amount > 0)
        create Token with issuer, owner = recipient, amount
```

### Design Notes

1. **Multiple token contracts per owner** — Each "holding" is a separate contract. Use `Merge` to consolidate.
2. **Privacy** — Each Token contract is only visible to issuer and owner.
3. **Atomic operations** — Transfer archives and creates in one atomic transaction.
4. **No reentrancy risk** — Daml's execution model prevents reentrancy attacks.

---

## 10. `when` and `unless`

```haskell
-- `when condition do action` — executes action if True
when amount > transferAmount do
  create Token with issuer, owner, amount = amount - transferAmount

-- `unless condition do action` — executes action if False
unless (amount == 0) do
  debug "Non-zero amount"
```

---

## 11. Fetching Contracts

To read another contract within a transaction:

```haskell
template Trade
  with
    buyer: Party
    seller: Party
    assetCid: ContractId Asset
    paymentCid: ContractId Payment
  where
    signatory buyer, seller

    choice Execute : ()
      controller buyer, seller
      do
        asset <- fetch assetCid
        payment <- fetch paymentCid
        assertMsg "Wrong seller" (asset.owner == seller)
        assertMsg "Wrong buyer" (payment.sender == buyer)
        assertMsg "Mismatched amounts" (asset.quantity == payment.amount)
        archive assetCid
        archive paymentCid
        create Asset with
          issuer = asset.issuer
          owner = buyer
          name = asset.name
          quantity = asset.quantity
```

When you `fetch` a contract:
- The fetching party must be a **stakeholder** of that contract.
- The contract's data becomes visible in the current transaction.
- Both contracts' stakeholders are included in the transaction's visibility.

---

## Exercises

1. **Build a TODO List:** Create a `Todo` template with fields for owner, title, description, and completed status. Add choices to `Complete` and `Delete`.

2. **Two-Step Transfer:** Implement a two-step token transfer where the sender creates a `TransferProposal`, and the receiver must `Accept` or `Reject` it.

3. **Escrow:** Build an escrow contract where a buyer locks funds, a seller delivers goods, the buyer confirms receipt, and funds are released to the seller.

4. **Fungible Token with Allowance:** Adapt the ERC-20 `approve/transferFrom` pattern to Daml's UTXO model.

---

## Next Steps

→ [Chapter 05: Authorization, Privacy & Design Patterns](./05-authorization-privacy-and-design-patterns.md)