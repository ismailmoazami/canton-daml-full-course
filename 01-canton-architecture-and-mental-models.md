# Chapter 01: Canton Architecture & Mental Models

> **Goal:** Understand how Canton Network fundamentally differs from Ethereum, build the right mental models, and learn the core architecture components.

---

## 1. Why Canton Exists — The Problem Canton Solves

On Ethereum, every smart contract interaction is **globally visible**. Every state change, every balance, every conditional is replayed by every node. This creates a fundamental tension: **you cannot have both privacy and public verifiability on a single global state machine.**

Canton solves this with a radically different architecture:

| Ethereum | Canton |
|---|---|
| Single global state machine | Network of synchronized ledgers |
| All state visible to all nodes | Sub-transaction privacy by default |
| `msg.sender` for authorization | Explicit signatory/controller model |
| Mutate storage in place | Archive + create (immutable contracts) |
| Gas for computation | Canton Coin for traffic/throughput |
| One consensus layer for everything | Two-layer consensus (ordering + validation) |

### The Three Pillars of Canton

1. **Privacy without sacrificing integrity** — Participants only see the parts of a transaction they're involved in, but cryptographic proofs ensure the whole transaction is valid.
2. **Synchronized independent ledgers** — Different parties maintain their own ledger views, synchronized through a shared ordering layer.
3. **Scalability through parallelism** — Because transactions are scoped to their stakeholders, unrelated transactions process in parallel.

---

## 2. Core Concepts

### 2.1 Parties

A **party** is the fundamental identity unit in Canton. In Solidity terms, a party is like an address, but with key differences:

- Parties are **not derived from private keys directly** — they are allocated by a participant node.
- A party can be **hosted by a participant node** (which signs on its behalf) or be **external** (signing transactions with its own keys off-node).
- Parties are the **unit of authorization** — every contract has signatories (parties who authorized its creation) and controllers (parties authorized to exercise choices).

```
Solidity:  msg.sender == address derived from ECDSA private key
Canton:    party == identity allocated on a participant, with authorization
              semantics defined by signatory/controller/observer declarations
```

### 2.2 Participant Nodes

A **participant node** is the software that hosts parties and maintains their ledger view. Think of it as a **personal full node** for a set of parties.

- Each participant stores only the contracts its parties are stakeholders on.
- Participants validate transactions involving their parties.
- Multiple parties can be hosted on one participant.
- A party can be hosted on multiple participants (for resilience).

### 2.3 Synchronizers

A **synchronizer** (formerly called a "domain") is the ordering layer that sequences transactions. It provides:

- **Ordering** — determines the global order of transactions.
- **Mediation** — ensures that all stakeholders agree on the transaction's validity before it's committed.

The **Global Synchronizer** is the public, shared ordering infrastructure of Canton Network — analogous to Ethereum mainnet's consensus layer, but it **only orders, it doesn't execute**.

```
Ethereum:  Consensus layer orders AND executes transactions globally
Canton:   Synchronizer orders transactions; participants execute privately
```

### 2.4 Contracts and the Ledger Model

Canton uses a **UTXO-like (Unspent Transaction Output) model**, not an account-based model:

- A **contract instance** is an immutable record created from a **template**.
- Contracts are **active** (live on the ledger) or **archived** (consumed).
- State changes happen by **archiving** old contracts and **creating** new ones — never by mutating.
- Each contract has **signatories** (who authorized it), **observers** (who can see it), and a **contract ID**.

```
Solidity:  contract Token { mapping(address => uint) balances; }
           // State is mutated in place: balances[alice] = 100;

Daml:      template Token
             with
               owner: Party
               amount: Decimal
             where
               signatory issuer
               observer owner
           // State change = archive old Token, create new Token
```

### 2.5 Transactions

A **transaction** in Canton is a tree of **actions**:

- **Create** — instantiate a new contract from a template
- **Exercise** — consume a contract via a choice, which can archive it and create new contracts
- **Fetch** — read a contract as part of a transaction (for validation)
- **Lookup by key** — find a contract by its key

All actions in a transaction are **atomic** — they either all succeed or all fail. This is similar to Ethereum's atomic transaction execution, but the privacy model is fundamentally different: **each stakeholder only sees the nodes of the transaction tree they're authorized to see**.

---

## 3. Two-Layer Consensus

This is one of the most important concepts to internalize:

### Layer 1: Ordering Consensus (Synchronizer)

- Sequencers order transactions and deliver them to participants.
- Uses BFT consensus (CometBFT on the Global Synchronizer).
- **Does not see transaction content** — only encrypted/hashed data.
- Analogous to Ethereum's beacon chain consensus, but content-agnostic.

### Layer 2: Smart Contract Consensus (Participants)

- Each participant validates the transaction against the Daml model.
- Participants confirm they agree with the transaction's effects.
- Only stakeholders participate — non-stakeholders are not involved.
- This is where **privacy** comes from: only relevant participants validate relevant parts.

```
┌─────────────────────────────────────────────────────┐
│                   Global Synchronizer                 │
│  (Orders transactions, does NOT see content)          │
│  Sequencer → Mediator → Confirmation                  │
└──────────┬──────────────────┬────────────────────────┘
           │                  │
     ┌─────▼─────┐     ┌─────▼─────┐
     │ Participant │     │ Participant │
     │  (Alice)    │     │   (Bob)     │
     │             │     │             │
     │ Validates   │     │  Validates  │
     │ her view    │     │  his view   │
     │ of tx       │     │  of tx      │
     └─────────────┘     └─────────────┘
```

### Why This Matters

On Ethereum, every node executes every transaction. On Canton:
- Alice's participant only validates contracts Alice is a stakeholder on.
- Bob's participant only validates contracts Bob is a stakeholder on.
- The synchronizer never sees the actual contract data.
- A third party (Charlie) doesn't even know the transaction happened.

---

## 4. The Canton Development Stack

```
┌─────────────────────────────────────────────────┐
│              Your Application                     │
│  Frontend (React) + Backend (TS/Java/Python)     │
├─────────────────────────────────────────────────┤
│            JSON Ledger API / gRPC                 │
│  (Submit commands, query contracts, stream updates)│
├─────────────────────────────────────────────────┤
│            Participant Node                       │
│  (Hosts parties, validates transactions)          │
├─────────────────────────────────────────────────┤
│            Daml Smart Contracts                   │
│  (Templates, choices, authorization)              │
├─────────────────────────────────────────────────┤
│            Global Synchronizer                    │
│  (Orders transactions across network)             │
└─────────────────────────────────────────────────┘
```

### Key Tools

| Tool | Purpose | Solidity Equivalent |
|---|---|---|
| **Daml SDK** | Compiler, runtime, standard library | `solc` + Hardhat |
| **Daml Studio** | VS Code extension for Daml | Solidity extension |
| **DPM** | Daml Package Manager for Canton Network projects | `forge` / `npm` |
| **Canton Console** | Interactive REPL for node administration | `cast` / `forge` |
| **PQS** | Participant Query Store — SQL queries on contracts | The Graph subgraphs |
| **JSON Ledger API** | REST API for submitting commands & querying | JSON-RPC to an Ethereum node |
| **Daml Script** | In-ledger scripting for testing and automation | Foundry scripts |

---

## 5. Mental Model Shifts

If you're coming from Solidity, these are the three biggest mental shifts:

### Shift 1: No Mutable State

```solidity
// Solidity — mutate in place
contract Counter {
    uint public count;
    function increment() external {
        count += 1;  // Direct mutation
    }
}
```

```haskell
-- Daml — archive and create
template Counter
  with
    owner: Party
    count: Int
  where
    signatory owner

    choice Increment : ContractId Counter
      controller owner
      do
        create Counter with owner, count = count + 1
```

Every "state change" creates a **new** contract instance and archives the old one. The old contract is still in the ledger history — it's just no longer active.

### Shift 2: Authorization Is Explicit

```solidity
// Solidity — implicit from msg.sender
require(msg.sender == owner, "Not authorized");
```

```haskell
-- Daml — declared in the template
template Asset
  with
    owner: Party
  where
    signatory owner  -- owner authorizes creation

    choice Transfer : ()
      controller owner  -- only owner can exercise this choice
      do
        -- ...
```

There is no `msg.sender`. Authorization is **declared** via `signatory`, `observer`, and `controller` clauses, and enforced by the ledger.

### Shift 3: Privacy Is the Default

In Solidity, everything is public. To get privacy, you'd need zero-knowledge proofs or off-chain channels.

In Daml, privacy is **structural**:
- A contract's `signatory` and `observer` fields define who can see it.
- When you exercise a choice, only the stakeholders of the contracts involved see the transaction.
- You **opt in** to sharing information by adding observers — not opt out.

---

## 6. Multi-Synchronizer Architecture

Canton supports **multiple synchronizers**. This means:

- The **Global Synchronizer** is the public network for cross-organization transactions.
- **Private synchronizers** can exist for confidential workflows between known parties.
- Contracts can be **reassigned** (moved) between synchronizers.

This is fundamentally different from Ethereum, where all contracts live on one chain (or separate L2s with bridges).

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Global     │     │   Private    │     │   Private    │
│ Synchronizer │     │ Synchronizer │     │ Synchronizer │
│  (public)    │     │  (Bank A-B)  │     │  (Bank B-C)  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └───────── Participant Nodes ─────────────┘
                    (can connect to multiple
                     synchronizers simultaneously)
```

---

## 7. Canton Coin and Traffic

Canton Network uses **Canton Coin (CC)** as its native token, but its economic model is different from ETH:

- Canton Coin pays for **traffic** (transaction throughput), not for computation.
- Participants buy traffic credits from the synchronizer.
- The cost model is **per-transaction-volume**, not per-gas-unit.
- **App Rewards**: applications that generate activity can earn Canton Coin rewards.

### What This Means for Developers

- You don't optimize "gas" (computation cost) — you optimize **number of contracts** and **transaction size**.
- Your app may need to manage Canton Coin for its users (preapprovals, wallet integration).
- High-throughput apps should batch operations to reduce transaction count.

---

## Exercises

1. **Conceptual:** Take a simple ERC-20 transfer. Describe how the same operation would work in Canton's UTXO model. What contracts are created? What contracts are archived? Who sees what?

2. **Architecture:** Draw the transaction flow for a two-party asset trade where Alice gives Bob a token and Bob gives Alice payment. Which participants are involved? What does the synchronizer see?

3. **Research:** Browse the [Canton Architecture Overview](https://docs.canton.network/overview/learn/architecture) and identify three components that have no direct Ethereum equivalent.

---

## Next Steps

→ [Chapter 02: Solidity → Daml Concept Translation](./02-solidity-to-daml-translation.md)