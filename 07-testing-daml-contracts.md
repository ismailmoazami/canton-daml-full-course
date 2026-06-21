# Chapter 07: Testing Daml Contracts

> **Goal:** Learn how to write comprehensive tests for Daml smart contracts using Daml Script, understand the testing pyramid, and set up automated test suites.

---

## 1. The Testing Pyramid for Canton Applications

| Level | Tool | What to Test |
|---|---|---|
| **Unit** | Daml Script | Individual choices, assertions, edge cases |
| **Integration** | Daml Script | Multi-contract workflows, multi-party interactions |
| **End-to-End** | JSON Ledger API + test framework | Backend integration, API responses, frontend |

---

## 2. Daml Script — The Primary Testing Tool

Daml Script is a way to write programs that interact with the ledger. It's used for testing, initialization, and automation.

### Basic Test Structure

```haskell
module Test.Token where

import Token hiding (Token)

test_basic_transfer : Script ()
test_basic_transfer = do
  -- 1. Set up parties
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"
  issuer <- allocateParty "Issuer"

  -- 2. Create initial state
  tokenCid <- submit issuer do
    create Token with issuer, owner = alice, amount = 100.0

  -- 3. Exercise a choice
  newCid <- submit alice do
    exercise tokenCid Transfer with newOwner = bob, transferAmount = 30.0

  -- 4. Verify the results
  aliceTokens <- query @Token alice
  assertMsg "Alice should have 1 token with 70.0" $
    case aliceTokens of
      [(_, t)] -> t.amount == 70.0
      _ -> False

  bobTokens <- query @Token bob
  assertMsg "Bob should have 1 token with 30.0" $
    case bobTokens of
      [(_, t)] -> t.amount == 30.0
      _ -> False
```

### Key Daml Script Functions

| Function | Purpose |
|---|---|
| `allocateParty "name"` | Create a new party |
| `submit party do ...` | Submit a transaction as a party |
| `submitMustFail party do ...` | Assert that a transaction fails |
| `query @Template party` | Query active contracts visible to a party |
| `getTime` | Get current ledger time |
| `setTime` | Set ledger time (testing only) |
| `assertMsg "msg" condition` | Assert a condition |
| `fetch cid` | Fetch a contract by ID |

---

## 3. Writing Unit Tests

### Testing a Single Choice

```haskell
test_withdraw : Script ()
test_withdraw = do
  owner <- allocateParty "Owner"
  cid <- submit owner do
    create Account with owner, balance = 100.0
  newCid <- submit owner do
    exercise cid Withdraw with amount = 40.0
  (_, account) <- submit owner do
    fetch newCid
  assertMsg "Balance should be 60.0" (account.balance == 60.0)
```

### Testing Failure Cases

```haskell
test_insufficient_funds : Script ()
test_insufficient_funds = do
  owner <- allocateParty "Owner"
  cid <- submit owner do
    create Account with owner, balance = 50.0
  submitMustFail owner do
    exercise cid Withdraw with amount = 100.0
```

### Testing Authorization

```haskell
test_unauthorized_access : Script ()
test_unauthorized_access = do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"
  cid <- submit alice do
    create Asset with issuer = alice, owner = alice, name = "Gold", quantity = 10.0
  submitMustFail bob do
    exercise cid Transfer with newOwner = bob
```

---

## 4. Writing Integration Tests

### Multi-Party Workflow Test

```haskell
test_trade_workflow : Script ()
test_trade_workflow = do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"

  proposalCid <- submit alice do
    create TradeProposal with
      proposer = alice
      acceptor = bob
      offerAsset = "Gold"
      requestAsset = "Silver"
      quantity = 10.0

  tradeCid <- submit bob do
    exercise proposalCid Accept

  aliceTrades <- query @Trade alice
  bobTrades <- query @Trade bob
  assertMsg "Alice should see the trade" (length aliceTrades == 1)
  assertMsg "Bob should see the trade" (length bobTrades == 1)

  aliceProposals <- query @TradeProposal alice
  assertMsg "Proposal should be archived" (length aliceProposals == 0)
```

### Multi-Step Workflow with Time

```haskell
test_auction_lifecycle : Script ()
test_auction_lifecycle = do
  seller <- allocateParty "Seller"
  bidder1 <- allocateParty "Bidder1"
  bidder2 <- allocateParty "Bidder2"

  setTime (time 2024 6 15 10 0 0)

  auctionCid <- submit seller do
    create Auction with
      seller, item = "Painting", minimumBid = 100.0
      endTime = time 2024 6 15 12 0 0, highestBidder = None

  auctionCid2 <- submit bidder1 do
    exercise auctionCid Bid with bidder = bidder1, bidAmount = 150.0

  auctionCid3 <- submit bidder2 do
    exercise auctionCid2 Bid with bidder = bidder2, bidAmount = 200.0

  (_, auction) <- submit seller do
    fetch auctionCid3
  assertMsg "Bidder2 should be highest" (auction.highestBidder == Some bidder2)

  setTime (time 2024 6 15 12 30 0)
  submit seller do
    exercise auctionCid3 Close
```

---

## 5. Test Helpers and Utilities

### Reusable Setup Functions

```haskell
setupToken : Party -> Party -> Decimal -> Script (ContractId Token)
setupToken issuer owner amount =
  submit issuer do
    create Token with issuer, owner, amount
```

### Parameterized Tests

```haskell
test_transfer_amounts : Decimal -> Decimal -> Script ()
test_transfer_amounts initial transferAmount = do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"
  issuer <- allocateParty "Issuer"
  cid <- setupToken issuer alice initial

  if transferAmount <= initial
    then submit alice do
      exercise cid Transfer with newOwner = bob, transferAmount
    else submitMustFail alice do
      exercise cid Transfer with newOwner = bob, transferAmount
```

---

## 6. Running Tests

```bash
# Run all tests
daml test

# Run a specific test module
daml test --test-module Test.Token
```

### Test File Structure

```
my-project/
├── daml/
│   ├── Main.daml
│   └── Token.daml
├── test/
│   ├── Token_test.daml
│   ├── Account_test.daml
│   └── Workflow_test.daml
└── daml.yaml
```

---

## 7. Testing Best Practices

1. **Test the happy path first** — verify valid operations succeed
2. **Test edge cases** — zero amounts, maximum values, empty lists, expired deadlines
3. **Test authorization failures** — wrong party trying to exercise a choice
4. **Test state invariants** — total supply unchanged after transfer
5. **Test privacy** — third parties should not see contracts they're not stakeholders on
6. **Use `submitMustFail` liberally** — every `assert` should have a corresponding failure test

---

## 8. CI/CD Integration

### GitHub Actions

```yaml
name: Daml CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Daml SDK
        run: curl -sSL https://get.daml.com | sh
      - name: Build
        run: daml build
      - name: Test
        run: daml test
```

---

## Exercises

1. **Unit Test:** Write a complete test suite for the `Token` template from Chapter 4. Test mint, transfer, merge, burn, insufficient balance, and unauthorized access.

2. **Integration Test:** Write a test for a full trade lifecycle: proposal → acceptance → execution → settlement.

3. **Privacy Test:** Verify that a third party (Charlie) cannot see contracts between Alice and Bob.

4. **Time Test:** Test the auction contract — bidding before end time succeeds, bidding after end time fails.

5. **Failure Tests:** Write tests for at least 5 failure scenarios using `submitMustFail`.

---

## Next Steps

→ [Chapter 08: Full-Stack Application Development](./08-full-stack-application-development.md)