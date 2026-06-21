# Chapter 06: Contract Keys, Interfaces & Time

> **Goal:** Learn advanced Daml modeling — contract keys for lookups, interfaces for polymorphism, and time-based logic for deadlines and expiration.

---

## 1. Contract Keys

### The Problem

In Solidity, you use `mapping(address => uint)` to look up a balance by address. In Daml, there are no global mappings. Contract keys solve this — they provide a **stable, queryable reference** to a contract.

### Defining a Key

```haskell
template Account
  with
    bank: Party       -- signatory
    owner: Party      -- account holder
    balance: Decimal
  where
    signatory bank
    observer owner

    -- Define a key: (bank, owner) uniquely identifies an account
    key (bank, owner) : (Party, Party)
    maintainer bank   -- the bank is responsible for key uniqueness
```

### Key Components

1. **Key expression** — the value that uniquely identifies the contract (here: `(bank, owner)`)
2. **Key type** — the type of the key (here: `(Party, Party)`)
3. **Maintainer** — the party responsible for ensuring key uniqueness (must be a signatory)

### Using Keys

#### Lookup by Key (in a choice or script)

```haskell
-- Query a contract by its key
-- Returns Optional (ContractId Account, Account)
maybeAccount <- queryContractKey @Account (bank, owner)
case maybeAccount of
  Some (cid, account) -> -- found it
  None -> -- no account with this key
```

#### Exercise by Key

```haskell
-- Exercise a choice using the key instead of the contract ID
exerciseByKey @Account (bank, owner) Deposit with amount = 100.0
```

#### Query Active Contracts by Key

```haskell
-- In Daml Script or via the Ledger API
results <- queryContractKeyFilter @Account [(bank, owner1), (bank, owner2)]
```

### Key Uniqueness

The ledger enforces that **at most one active contract** can have a given key (per maintainer). If you try to create a second contract with the same key, the transaction aborts.

```haskell
template Account
  with
    bank: Party
    owner: Party
    balance: Decimal
  where
    signatory bank
    observer owner
    key (bank, owner) : (Party, Party)
    maintainer bank

-- This will FAIL if an account with (bank, alice) already exists:
-- create Account with bank, owner = alice, balance = 50.0
-- ERROR: "Duplicate key"
```

### Practical Example: Token Holdings with Keys

```haskell
template TokenHolding
  with
    issuer: Party
    owner: Party
    amount: Decimal
  where
    signatory issuer
    observer owner
    key (issuer, owner) : (Party, Party)
    maintainer issuer

    choice Transfer : ContractId TokenHolding
      with
        to: Party
        transferAmount: Decimal
      controller owner
      do
        assertMsg "Insufficient" (amount >= transferAmount)
        archive self

        -- Check if recipient already has a holding (to avoid duplicate key)
        maybeExisting <- queryContractKey @TokenHolding (issuer, to)
        case maybeExisting of
          Some (existingCid, existing) -> do
            -- Recipient has a holding — archive and create merged
            archive existingCid
            create TokenHolding with
              issuer
              owner = to
              amount = existing.amount + transferAmount
          None -> do
            -- No existing holding — create new
            create TokenHolding with
              issuer
              owner = to
              amount = transferAmount

        -- Create remainder for sender
        when amount > transferAmount do
          create TokenHolding with
            issuer
            owner
            amount = amount - transferAmount
```

### Key Design Rules

1. The **maintainer** must be a signatory.
2. Keys should be **immutable** — don't include fields that change.
3. Use keys for **lookups** — not for data storage.
4. Keys are scoped to the **maintainer's view** — different maintainers can have the same key value.

---

## 2. Interfaces

Interfaces allow you to define **polymorphic behavior** across different templates. Think of them like Solidity interfaces, but more powerful.

### Defining an Interface

```haskell
interface Transferable where
  -- A view is a projection of the contract's data
  viewtype TransferableView
    with
      owner: Party
      amount: Decimal

  -- A choice that all implementations must support
  choice Transfer : ContractId Transferable
    with newOwner: Party
```

### Implementing an Interface

```haskell
template Token
  with
    issuer: Party
    owner: Party
    amount: Decimal
  where
    signatory issuer
    observer owner

    -- Implement the Transferable interface
    implements Transferable

    -- Define the view
    view = TransferableView with owner, amount

    -- Implement the required choice
    choice Transfer : ContractId Token
      with newOwner: Party
      controller owner
      do
        archive self
        create Token with issuer, owner = newOwner, amount
```

### Using Interfaces Polymorphically

```haskell
-- This function works with ANY template that implements Transferable
transferAsset : ContractId Transferable -> Party -> Update (ContractId Transferable)
transferAsset cid newOwner = exercise cid Transfer with newOwner
```

### Interface with Methods

Interfaces can also define **methods** — functions that implementations must provide:

```haskell
interface Valuable where
  viewtype ValueView
    with
      owner: Party

  -- Method declaration
  method getValue : Decimal

  -- Choice using the method
  choice GetValue : Decimal
    do
      return getValue

-- Implementation
template Bond
  with
    issuer: Party
    owner: Party
    faceValue: Decimal
    maturityDate: Date
  where
    signatory issuer
    observer owner
    implements Valuable

    view = ValueView with owner

    -- Implement the method
    getValue = faceValue
```

### Why Use Interfaces?

1. **Polymorphism** — Write code that works across multiple template types.
2. **Standardization** — Define common behavior (e.g., the Canton Network Token Standard).
3. **Composability** — Other contracts can reference your contracts via the interface without knowing the concrete type.

### The Token Standard (CIP-0056)

Canton Network defines a token standard via interfaces. Any template implementing these interfaces is compatible with the standard wallet and exchange infrastructure:

```haskell
-- Simplified version of the token standard
interface HasHolding where
  viewtype HoldingView
    with
      owner: Party
      amount: Decimal

  choice Transfer : ContractId HasHolding
    with newOwner: Party
```

---

## 3. Working with Time

### Ledger Time vs. Wall Clock Time

Daml has a specific time model:

- **Ledger time** is the time as known to the ledger. It's monotonic and managed by the synchronizer.
- In production, ledger time is close to wall clock time.
- In testing, you can control ledger time explicitly.

### Getting the Current Time

```haskell
template TimeAware
  with
    owner: Party
  where
    signatory owner

    choice CheckTime : Time
      controller owner
      do
        now <- getTime
        return now
```

### Time-Based Expiration

```haskell
template Offer
  with
    seller: Party
    buyer: Party
    item: Text
    price: Decimal
    expiresAt: Time
  where
    signatory seller
    observer buyer

    choice Accept : ContractId Sale
      controller buyer
      do
        now <- getTime
        assertMsg "Offer has expired" (now < expiresAt)
        archive self
        create Sale with seller, buyer, item, price

    choice Expire : ()
      controller seller
      do
        now <- getTime
        assertMsg "Offer not yet expired" (now >= expiresAt)
        archive self
```

### Time-Based Deadlines

```haskell
template Loan
  with
    lender: Party
    borrower: Party
    principal: Decimal
    dueDate: Date
  where
    signatory lender, borrower

    choice Repay : ()
      with amount: Decimal
      controller borrower
      do
        assertMsg "Must repay full principal" (amount == principal)
        archive self
        create Receipt with lender, borrower, amount

    choice Default : ()
      controller lender
      do
        now <- getTime
        today = utcDate now
        assertMsg "Loan not past due" (today > dueDate)
        archive self
        create DefaultNotice with lender, borrower, principal
```

### Date and Time Utilities

```haskell
import DA.Date as Date
import DA.Time as Time

-- Create dates and times
christmas = date 2024 12 25
noon = time 2024 6 15 12 0 0

-- Date arithmetic
tomorrow = Date.addDays 1 (date 2024 6 15)
nextWeek = Date.addDays 7 (date 2024 6 15)

-- Compare dates
isPastDue : Date -> Date -> Bool
isPastDue deadline today = today > deadline

-- Convert Time to Date
timeToDate : Time -> Date
timeToDate t = utcDate t
```

### Time in Testing (Daml Script)

In Daml Script tests, you can control time:

```haskell
script do
  -- Set the ledger time
  setTime (time 2024 6 15 12 0 0)

  -- Now getTime returns the set time
  now <- getTime
  assertMsg "Time mismatch" (now == time 2024 6 15 12 0 0)
```

---

## 4. Complete Example: Auction with Keys and Interfaces

```haskell
module AdvancedAuction where

import DA.Time

-- Interface for any transferable asset
interface Transferable where
  viewtype TransferableView
    with
      owner: Party
      description: Text

  choice Transfer : ContractId Transferable
    with newOwner: Party

-- An asset that implements Transferable
template Asset
  with
    issuer: Party
    owner: Party
    description: Text
  where
    signatory issuer
    observer owner
    key (issuer, description) : (Party, Text)
    maintainer issuer

    implements Transferable
    view = TransferableView with owner, description

    choice Transfer : ContractId Asset
      with newOwner: Party
      controller owner
      do
        archive self
        create Asset with issuer, owner = newOwner, description

-- The auction itself
template Auction
  with
    seller: Party
    assetDescription: Text
    minimumBid: Decimal
    endTime: Time
    highestBidder: Optional Party
  where
    signatory seller
    key seller : Party
    maintainer seller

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
        create Auction with
          seller
          assetDescription
          minimumBid = bidAmount
          endTime
          highestBidder = Some bidder

    choice Close : ()
      controller seller
      do
        now <- getTime
        assertMsg "Auction not ended" (now >= endTime)
        archive self
        -- In a real implementation, transfer the asset to highestBidder
```

---

## 5. Best Practices for Keys and Interfaces

### Keys

1. **Use keys for identity** — not for data you need to query by range.
2. **Keep keys simple** — tuples of Party + identifier work best.
3. **Archive before recreate** — when updating a keyed contract, archive first, then create.
4. **Handle key conflicts** — always check for existing keys before creating.

### Interfaces

1. **Define interfaces for cross-template behavior** — Transfer, Approve, Inspect.
2. **Use viewtypes for safe projections** — don't expose internal fields unnecessarily.
3. **Implement standard interfaces** — especially the Canton Network Token Standard.
4. **Keep interface choices minimal** — only include choices that make sense for all implementers.

### Time

1. **Use `getTime` for ledger time** — never wall clock time.
2. **Store deadlines as fields** — don't compute them dynamically.
3. **Test time-based logic** — use `setTime` in Daml Script.
4. **Be aware of timezone handling** — use `utcDate` for date conversion.

---

## Exercises

1. **Key-Based Lookup:** Create a `User` template with a key on `(platform, userId)`. Write a choice `UpdateProfile` that archives and recreates the user with new data. Ensure the key remains the same.

2. **Interface Design:** Define an `Approvable` interface with an `Approve` choice. Implement it for an `Invoice` template and a `PurchaseOrder` template. Write a function that approves any `Approvable` contract.

3. **Timed Escrow:** Build an escrow contract where:
   - Buyer locks funds
   - Seller has 7 days to deliver
   - Buyer has 3 days after delivery to confirm
   - If neither happens, funds are refundable after 10 days
   - Use `getTime` and `Date` arithmetic for all deadlines

---

## Next Steps

→ [Chapter 07: Testing Daml Contracts](./07-testing-daml-contracts.md)