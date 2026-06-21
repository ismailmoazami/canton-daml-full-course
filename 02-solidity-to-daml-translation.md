# Chapter 02: Solidity → Daml Concept Translation

> **Goal:** Map your existing Ethereum/Solidity knowledge to Canton/Daml concepts so you can leverage what you already know.

---

## 1. Master Translation Table

| Solidity / Ethereum | Canton / Daml | Notes |
|---|---|---|
| `contract` | `template` | Templates define contract structure and behavior |
| `address` | `Party` | Parties are identities, not raw addresses |
| `msg.sender` | `controller` / `signatory` | Authorization is declared, not implicit |
| `mapping` | Contract instances + keys | No global mappings; use contract keys for lookups |
| `require()` | Type system + `assert` | Compile-time + runtime checks |
| `modifier` | `controller` clause | Authorization is structural |
| `event` | Contract creation/archiving | State changes ARE the events |
| `emit` | `create` / `archive` | Side effects are ledger actions |
| `constructor` | Template `create` | Creation is just a `create` action |
| `selfdestruct` | `archive` | Contracts are archived, not destroyed |
| `tx.origin` / `msg.sender` | `signatory` / `controller` | No implicit sender chain |
| `payable` | Any contract can hold value | Canton Coin integration via token standard |
| `view` / `pure` | `query` (in Script) / pure functions | Daml separates ledger effects from pure computation |
| `modifier onlyOwner` | `controller owner` | Built into the choice declaration |
| `interface` | `interface` | Similar concept, different syntax |
| `library` | `module` / functions | Daml modules group related types/functions |
| `import` | `import` | Similar |
| `pragma solidity` | `daml.yaml` sdk-version | Version is in project config |
| `fallback` / `receive` | N/A | No implicit function calls |
| `revert()` / `require(false)` | `abort` / type errors | Failures abort the entire transaction |
| `try/catch` | `catch` (in `try` expressions) | Functional error handling |
| Gas | Traffic (Canton Coin) | Pay for throughput, not computation |
| `block.timestamp` | `getTime` / `effectiveAt` | Time model is different (see Ch. 6) |
| `block.number` | Ledger offset | Sequential transaction ID |
| ERC-20 | Token standard (CIP-0056) | UTXO-based token model |
| `approve/transferFrom` | Transfer instruction / allocation | Two-step transfer pattern |
| OpenZeppelin | Daml standard library + Splice packages | Built-in + network packages |
| Hardhat / Foundry | Daml Script + DPM | Testing and project management |
| `ether(1)` | `Decimal` | Native numeric type for amounts |
| `keccak256` | `SHA256` / `hash` | Cryptographic primitives available |

---

## 2. Side-by-Side: ERC-20 Token

### Solidity (ERC-20)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    address public owner;

    constructor(uint256 initialSupply) ERC20("MyToken", "MTK") {
        owner = msg.sender;
        _mint(msg.sender, initialSupply);
    }

    function mint(address to, uint256 amount) external {
        require(msg.sender == owner, "Only owner");
        _mint(to, amount);
    }
}
```

### Daml Equivalent

```haskell
module MyToken where

-- A token holding contract — one per (issuer, owner) pair
template Token
  with
    issuer: Party
    owner: Party
    amount: Decimal
  where
    signatory issuer
    observer owner

    -- Transfer part of the balance to a new owner
    choice Transfer : ContractId Token
      with
        newOwner: Party
        transferAmount: Decimal
      controller owner
      do
        assertMsg "Insufficient balance" (amount >= transferAmount)
        -- Archive this token (consume it)
        archive self
        -- Create remaining token for original owner (if non-zero)
        remainderCid <-
          if amount > transferAmount
          then create Token with issuer, owner, amount = amount - transferAmount
          else pure ()
        -- Create the transferred token for the new owner
        create Token with issuer, owner = newOwner, amount = transferAmount

-- Minting: issuer creates new Token contracts
template Minter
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
        create Token with issuer, owner = recipient, amount
```

### Key Differences to Notice

1. **No global mapping** — Instead of `mapping(address => uint)`, each balance is its own contract instance. Multiple Token contracts can exist for the same owner.
2. **Transfer = archive + create** — The old token is consumed, new tokens are created for both parties.
3. **Authorization is structural** — `controller owner` replaces `require(msg.sender == owner)`.
4. **Privacy** — The issuer and owner can see the Token contract; no one else can (unless added as observers).

---

## 3. Side-by-Side: Access Control

### Solidity (Ownable)

```solidity
contract Ownable {
    address private _owner;

    constructor() {
        _owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == _owner, "Ownable: not owner");
        _;
    }

    function transferOwnership(address newOwner) external onlyOwner {
        _owner = newOwner;
    }
}
```

### Daml Equivalent

```haskell
template Ownable
  with
    owner: Party
  where
    signatory owner

    choice TransferOwnership : ContractId Ownable
      with
        newOwner: Party
      controller owner
      do
        archive self
        create Ownable with owner = newOwner
```

In Daml, the authorization is **baked into the type system**. There's no way to call a choice without being the declared controller — the ledger enforces it.

---

## 4. Side-by-Side: Multi-Sig Wallet

### Solidity (simplified)

```solidity
contract MultiSig {
    address[] public owners;
    uint public required;
    mapping(uint => mapping(address => bool)) public confirmations;
    mapping(uint => Transaction) public transactions;
    uint public transactionCount;

    struct Transaction {
        address destination;
        uint value;
        bytes data;
        bool executed;
    }

    function submitTransaction(address dest, uint value, bytes memory data)
        external
    {
        // ... create pending transaction
    }

    function confirmTransaction(uint txId) external {
        require(isOwner(msg.sender), "Not owner");
        confirmations[txId][msg.sender] = true;
        if (isConfirmed(txId)) {
            executeTransaction(txId);
        }
    }
}
```

### Daml Equivalent

```haskell
-- A proposed transaction that needs N-of-M signatures
template Proposal
  with
    requiredSigners: [Party]
    confirmations: [Party]
    threshold: Int
    payload: Text  -- describes the action to execute
  where
    signatory requiredSigners  -- all required signers are signatories

    -- Each signer confirms
    choice Confirm : ContractId Proposal
      with
        confirmer: Party
      controller confirmer
      do
        assertMsg "Not a required signer" (elem confirmer requiredSigners)
        assertMsg "Already confirmed" (notElem confirmer confirmations)
        let newConfirmations = confirmers ++ [confirmer]
        if length newConfirmations >= threshold
          then do
            -- Threshold reached — execute the proposal
            archive self
            -- ... execute the payload (create contracts, etc.)
            create Proposal with  -- or create an Executed marker
              requiredSigners, confirmations = newConfirmations,
              threshold, payload
          else do
            -- Not enough confirmations yet — update the proposal
            archive self
            create Proposal with
              requiredSigners, confirmations = newConfirmations,
              threshold, payload
```

### Key Differences

1. **No external call execution** — Daml doesn't have arbitrary external calls. The "execution" is creating/archiving contracts.
2. **State tracked in contract fields** — `confirmations` is a list on the contract, not a mapping.
3. **All required signers are signatories** — This ensures they all see the proposal and its updates.
4. **Atomic** — The confirm + threshold check + execution happens atomically.

---

## 5. Privacy Model Differences

### Ethereum

```
All transaction data is public:
- Sender, receiver, amount
- Contract state changes
- Internal function calls (via trace)
- Event logs

Privacy requires:
- ZK proofs (expensive, complex)
- Off-chain channels (state channels, rollups)
- Encryption (but nodes still see encrypted data)
```

### Canton

```
Privacy is structural and default:
- Only signatories and observers see a contract
- Only controllers and stakeholders see a choice exercise
- Sub-transaction privacy: different parties see different parts
- The synchronizer sees NOTHING about contract content

You opt IN to sharing by:
- Adding parties as observers
- Using explicit contract disclosure
- Creating shared contracts
```

### Practical Example: Private Transfer

```haskell
-- Alice wants to transfer $100 to Bob privately
-- Charlie (a third party) should NOT see this

template PrivateTransfer
  with
    sender: Party     -- Alice
    receiver: Party   -- Bob
    amount: Decimal
  where
    signatory sender       -- Alice authorizes
    observer receiver      -- Bob can see it

    choice Accept : ()
      controller receiver  -- Bob accepts
      do
        archive self
        -- Only Alice and Bob see this transaction
        -- The synchronizer only sees encrypted data
```

On Ethereum, this transaction would be visible to everyone. On Canton, only Alice and Bob's participants know it happened.

---

## 6. Smart Contract Paradigm Shift

### Imperative vs. Declarative

Solidity is **imperative** — you describe *how* to change state step by step.

Daml is **declarative** — you describe *what* contracts should exist and *who* authorizes them.

```solidity
// Solidity: HOW
function setPrice(uint _price) external onlyOwner {
    price = _price;
    emit PriceUpdated(_price);
}
```

```haskell
-- Daml: WHAT
template PricedItem
  with
    owner: Party
    price: Decimal
  where
    signatory owner

    choice SetPrice : ContractId PricedItem
      with
        newPrice: Decimal
      controller owner
      do
        archive self
        create PricedItem with owner, price = newPrice
        -- The "event" is the creation of the new contract
        -- Anyone watching PricedItem contracts sees the update
```

### State Management

| Solidity | Daml |
|---|---|
| State stored in storage variables | State stored in contract instance fields |
| State mutated in place | Old contract archived, new contract created |
| History requires event log parsing | History is the ledger itself |
| State is global (all visible) | State is local (per-party views) |
| Read state via view functions | Read state via contract queries |

---

## 7. Network Architecture Comparison

| Aspect | Ethereum | Canton |
|---|---|---|
| **Nodes** | All nodes execute all transactions | Participant nodes only process their parties' transactions |
| **Consensus** | Single global consensus (execution + ordering) | Two-layer: ordering (synchronizer) + validation (participants) |
| **Chain** | One canonical chain | Multiple synchronized ledgers with shared ordering |
| **RPC** | JSON-RPC to any node | JSON Ledger API to participant node |
| **Gas** | Per-computation-step cost | Per-transaction traffic cost (Canton Coin) |
| **Deployment** | Deploy bytecode to chain | Upload DAR (Daml archive) to participant, vet package |
| **Upgrades** | Proxy patterns (complex, error-prone) | Native smart contract upgrades (SCU) |
| **Bridges** | External protocols (risk-prone) | Native multi-synchronizer reassignment |

---

## 8. Migration Checklist for Solidity Developers

- [ ] **Stop thinking about mutable state** — Every state change = archive + create
- [ ] **Stop thinking about `msg.sender`** — Authorization is declared via `signatory`/`controller`
- [ ] **Stop thinking about global state** — There are no global mappings; use contract keys
- [ ] **Start thinking about privacy** — Who should see each contract? Who should see each choice?
- [ ] **Learn functional programming basics** — Daml is Haskell-like; no loops, no mutation
- [ ] **Learn the UTXO model** — Contracts are consumed, not updated
- [ ] **Understand the authorization model** — Signatories authorize creation, controllers authorize choices
- [ ] **Learn Daml Script** — It replaces your testing/debugging workflow
- [ ] **Understand package management** — DARs replace deployed bytecode
- [ ] **Plan for upgrades** — SCU is native, but requires compatible changes

---

## Exercises

1. **Translation:** Take an ERC-721 (NFT) contract and sketch its Daml equivalent. What template would you define? How would ownership transfer work?

2. **Privacy Design:** Design a supply chain workflow where a manufacturer, a logistics company, and a retailer all participate, but the retailer should not see the manufacturer's pricing. Which parties are signatories, observers, and controllers on each contract?

3. **Anti-pattern:** Why can't you implement a Uniswap V2-style AMM pool directly in Daml? What architectural differences prevent this? (Hint: think about global state and reentrancy.)

---

## Next Steps

→ [Chapter 03: Daml Language Fundamentals](./03-daml-language-fundamentals.md)