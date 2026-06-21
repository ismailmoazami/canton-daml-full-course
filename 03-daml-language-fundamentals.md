# Chapter 03: Daml Language Fundamentals

> **Goal:** Learn the Daml language — types, functions, pattern matching, control flow, and the standard library. By the end you'll be comfortable reading and writing Daml code.

---

## 1. Daml Is Haskell-Like

Daml is a **purely functional** language inspired by Haskell. If you've never done functional programming, the key shifts are:

1. **No mutable variables** — `x = 5` means `x` is *always* 5; you can't reassign it.
2. **No loops** — Use recursion or higher-order functions like `map`, `filter`, `fold`.
3. **Expressions, not statements** — Everything returns a value, including `if/else`.
4. **Functions are first-class** — Pass them as arguments, return them, store them.

```haskell
-- This is NOT valid Daml:
x = 5
x = x + 1  -- ERROR: cannot reassign

-- Instead, use new names:
x = 5
y = x + 1  -- y is 6
```

---

## 2. Basic Types

### Primitive Types

```haskell
-- Integers
a: Int = 42

-- Natural numbers (non-negative)
b: Int64 = 9223372036854775807

-- Decimal (for financial amounts — use this for money!)
c: Decimal = 100.50

-- Text (strings)
d: Text = "Hello, Canton"

-- Boolean
e: Bool = True

-- Unit (like void — represents "no meaningful value")
f: () = ()

-- Date and Time
g: Date = date 2024 1 15
h: Time = time 2024 1 15 12 30 0
```

### Important: Use `Decimal` for Money

```haskell
-- GOOD: Decimal for financial amounts
amount: Decimal = 100.50

-- BAD: Don't use Int for money (loses precision)
amount: Int = 100  -- No decimal places!
```

`Decimal` has 38 digits of precision with 10 decimal places — ideal for financial applications.

### Party Type

`Party` is the identity type in Daml. You'll use it extensively:

```haskell
alice: Party = ...  -- allocated by the ledger
bob: Party = ...
```

### ContractId

A `ContractId a` is a reference to an active contract instance of type `a`:

```haskell
tokenCid: ContractId Token = ...  -- reference to a Token contract
```

---

## 3. Records and Type Aliases

### Records

Records are the primary way to group data. Think of them like structs in Solidity:

```haskell
data Person = Person
  with
    name: Text
    age: Int
    email: Optional Text    -- Optional = Maybe in Haskell (Some / None)
```

Create and use records:

```haskell
alice: Person = Person with name = "Alice", age = 30, email = Some "alice@example.com"

-- Access fields with dot notation
aliceName: Text = alice.name

-- Update a field (creates a new record — no mutation!)
olderAlice: Person = alice with age = alice.age + 1
```

### Record Update Syntax

```haskell
-- The `with` syntax for partial updates
updatedPerson = alice with
  age = 31
  email = None
```

### Type Aliases

```haskell
type UserId = Text
type Amount = Decimal
```

---

## 4. Variants (Sum Types / Enums on Steroids)

Variants let you represent choices. Think of them as enums that can carry data:

```haskell
data OrderStatus
  = Pending
  | Fulfilled with trackingNumber: Text
  | Cancelled with reason: Text
  | Refunded with amount: Decimal
```

Pattern match on variants:

```haskell
describeStatus : OrderStatus -> Text
describeStatus status = case status of
  Pending -> "Order is pending"
  Fulfilled with trackingNumber -> "Shipped: " <> trackingNumber
  Cancelled with reason -> "Cancelled: " <> reason
  Refunded with amount -> "Refunded " <> show amount
```

### Solidity Comparison

```solidity
// Solidity enum — can't carry data
enum OrderStatus { Pending, Fulfilled, Cancelled, Refunded }
// Need separate mappings for tracking number, reason, etc.
```

```haskell
-- Daml variant — each case carries its own data
-- No need for separate state variables
```

---

## 5. Optional and List

### Optional (`Optional a`)

`Optional` represents a value that may or may not exist (like `null` but safe):

```haskell
-- Optional is a variant: data Optional a = None | Some a
value: Optional Int = Some 42
empty: Optional Int = None

-- Safe access with pattern matching
doubleValue : Optional Int -> Optional Int
doubleValue maybeX = case maybeX of
  None -> None
  Some x -> Some (x * 2)
```

### Lists

```haskell
-- Lists are linked lists, not arrays
numbers: [Int] = [1, 2, 3, 4, 5]

-- Common operations
doubled = map (\x -> x * 2) numbers           -- [2, 4, 6, 8, 10]
evens = filter (\x -> x `mod` 2 == 0) numbers -- [2, 4]
total = foldl (+) 0 numbers                    -- 15
firstTwo = take 2 numbers                      -- [1, 2]
combined = [1, 2] <> [3, 4]                    -- [1, 2, 3, 4]
```

### Map and TextMap

For key-value storage **within a contract** (not for global state):

```haskell
import DA.Map qualified as Map

balances: Map Text Decimal = Map.fromList [("alice", 100.0), ("bob", 50.0)]

-- Lookups return Optional
aliceBalance: Optional Decimal = Map.lookup "alice" balances

-- Insert
updated = Map.insert "charlie" 25.0 balances
```

> **Note:** `Map` and `TextMap` are data structures **inside contract fields**, not global state. For cross-contract lookups, use contract keys (Chapter 6).

---

## 6. Functions

### Defining Functions

```haskell
-- Simple function
add : Int -> Int -> Int
add x y = x + y

-- With type annotation (recommended)
multiply : Decimal -> Decimal -> Decimal
multiply x y = x * y
```

### Anonymous Functions (Lambdas)

```haskell
-- Lambda syntax: \arg1 arg2 -> body
square = \x -> x * x
addTwo = \x y -> x + y

-- Using lambdas with higher-order functions
doubled = map (\x -> x * 2) [1, 2, 3]
```

### Function Application

```haskell
-- Functions are applied with space, not parentheses
result = add 3 4  -- 7 (not add(3, 4))

-- Partial application
add5 = add 5      -- A function that adds 5 to its argument
result = add5 10  -- 15
```

### Composition

```haskell
-- Function composition with .
process = double . addOne    -- First addOne, then double
-- equivalent to: \x -> double (addOne x)
```

---

## 7. Control Flow

### If-Then-Else (It's an Expression!)

```haskell
-- if is an EXPRESSION that returns a value
sign : Int -> Text
sign n = if n > 0 then "positive"
         else if n < 0 then "negative"
         else "zero"
```

### Case Expressions (Pattern Matching)

```haskell
describe : Optional Int -> Text
describe maybeN = case maybeN of
  None -> "No value"
  Some 0 -> "Zero"
  Some n -> "Value: " <> show n
```

### Let Bindings

```haskell
compute : Int -> Int
compute x =
  let doubled = x * 2
      squared = doubled * doubled
  in squared + 1
```

### Do Notation (For Ledger Effects)

`do` blocks are used for actions that have **ledger effects** — creating contracts, archiving, exercising choices:

```haskell
choice Transfer : ContractId Token
  with newOwner: Party
  controller owner
  do  -- This is a `do` block
    archive self                       -- Ledger effect
    create Token with                  -- Ledger effect
      issuer
      owner = newOwner
      amount
```

Inside `do` blocks, you can use `<-` to bind results of effects:

```haskell
do
  cid <- create Token with issuer, owner, amount  -- bind contract ID
  pure cid  -- return the contract ID
```

### No Loops — Use Recursion and Folds

```haskell
-- Instead of a for loop, use recursion
sumList : [Int] -> Int
sumList [] = 0
sumList (x :: xs) = x + sumList xs

-- Or use foldl
sumList' : [Int] -> Int
sumList' = foldl (+) 0

-- Map over a list (like a for loop that collects results)
incrementAll : [Int] -> [Int]
incrementAll = map (\x -> x + 1)
```

---

## 8. The Daml Standard Library (Prelude)

Daml has a rich standard library (the `Prelude`) that's automatically imported. Key modules:

### DA.List

```haskell
import DA.List qualified as L

L.head [1, 2, 3]           -- 1 (crashes on empty list!)
L.head [] : Optional Int   -- Use headOrDefault instead
L.length [1, 2, 3]         -- 3
L.reverse [1, 2, 3]        -- [3, 2, 1]
L.sort [3, 1, 2]           -- [1, 2, 3]
L.nub [1, 1, 2, 3, 3]     -- [1, 2, 3] (deduplicates)
L.intercalate ", " ["a", "b", "c"]  -- "a, b, c"
```

### DA.Text

```haskell
import DA.Text qualified as T

T.toUpper "hello"           -- "HELLO"
T.toLower "WORLD"           -- "world"
T.splitOn "," "a,b,c"      -- ["a", "b", "c"]
T.concat ["a", "b", "c"]   -- "abc"
T.strip "  hello  "        -- "hello"
T.replace "o" "0" "foo"    -- "f00"
```

### DA.Date and DA.Time

```haskell
import DA.Date as D
import DA.Time as T

now : Time = getTime  -- Current ledger time
today : Date = D.date 2024 6 15
tomorrow = D.addDays 1 today
```

### DA.Optional

```haskell
import DA.Optional

-- fromOptional: default value for Optional
val = fromOptional 0 (Some 42)  -- 42
val' = fromOptional 0 None       -- 0

-- mapOptional: apply function if present
doubled = mapOptional (\x -> x * 2) (Some 5)  -- Some 10
```

### DA.Foldable

```haskell
-- Works with lists, optional, etc.
sumOf [1, 2, 3]           -- 6
productOf [1, 2, 3]       -- 6
any (\x -> x > 5) [1, 3, 7]  -- True
all (\x -> x > 0) [1, 2, 3]  -- True
```

---

## 9. Typeclasses

Typeclasses are like **interfaces** for types. They define behavior that multiple types can implement:

```haskell
-- Eq: equality comparison
-- Ord: ordering (comparison)
-- Show: convert to text
-- ToJSON / FromJSON: JSON serialization

-- You can use typeclass constraints in function signatures
isEqual : Eq a => a -> a -> Bool
isEqual x y = x == y
```

Common typeclasses you'll use:

| Typeclass | Purpose | Solidity Equivalent |
|---|---|---|
| `Eq` | `==` and `/=` | `==` operator |
| `Ord` | `<`, `>`, `<=`, `>=`, `compare` | comparison operators |
| `Show` | `show` (convert to Text) | `toString()` |
| `ToJSON` | Serialize to JSON | ABI encoding |
| `FromJSON` | Deserialize from JSON | ABI decoding |

---

## 10. Error Handling

### Assert

```haskell
-- assert aborts the transaction if False
assertMsg "Amount must be positive" (amount > 0)
```

### Abort

```haskell
-- Explicitly abort
if balance < amount
  then abort "Insufficient funds"
  else do
    -- continue
    ...
```

### Try-Catch

```haskell
-- Try to exercise a choice, catch errors
result <- try @Text (exercise cid Accept) 
case result of
  Right val -> pure ()  -- success
  Left err -> do
    -- handle error
    debug "Failed: " <> err
```

---

## 11. Modules and Imports

```haml
-- File: MyModule.daml
module MyModule where

import DA.List qualified as L
import DA.Text qualified as T
import MyOtherModule (MyType, myFunction)
```

### Module Structure

A Daml project is organized into modules. Each file typically contains one module:

```
my-project/
├── daml.yaml
├── daml/
│   ├── Main.daml          -- module Main where
│   ├── Token.daml         -- module Token where
│   └── Utils.daml         -- module Utils where
├── test/
│   └── Main_test.daml     -- test scripts
```

---

## 12. Putting It Together — A Simple Example

```haskell
module Counter where

data CounterState = CounterState
  with
    owner: Party
    value: Int
    history: [Int]
  deriving (Eq, Show)

-- A pure function to increment (no ledger effects)
incrementState : CounterState -> CounterState
incrementState state =
  state with
    value = state.value + 1
    history = state.history ++ [state.value + 1]

-- The template that lives on the ledger
template Counter
  with
    owner: Party
    value: Int
  where
    signatory owner

    choice Increment : ContractId Counter
      controller owner
      do
        archive self
        create Counter with owner, value = value + 1

    choice Reset : ContractId Counter
      controller owner
      do
        assertMsg "Must be positive to reset" (value > 0)
        archive self
        create Counter with owner, value = 0

    choice GetValue : Int
      controller owner
      do
        -- Non-consuming choice — returns a value without archiving
        return value
```

### Key Points in This Example

1. `data CounterState` is a pure data type — no ledger interaction
2. `incrementState` is a pure function — testable without a ledger
3. `template Counter` is the ledger entity with choices
4. `Increment` and `Reset` are **consuming choices** — they archive `self`
5. `GetValue` is a **non-consuming choice** — uses `return` instead of creating/archiving

---

## 13. Non-Consuming Choices

By default, choices **consume** the contract (archive it). You can make a choice **non-consuming** to read data without destroying the contract:

```haskell
template Account
  with
    owner: Party
    balance: Decimal
  where
    signatory owner

    -- Consuming: archives the account
    choice Close : ()
      controller owner
      do
        archive self

    -- Non-consuming: just reads data
    nonconsuming choice GetBalance : Decimal
      controller owner
      do
        return balance
```

Use `nonconsuming` for queries, assertions, and read-only operations.

---

## Exercises

1. **Types:** Define a `data` type for a bank account that has an owner, a balance, a list of transaction records, and an optional overdraft limit. Write a function `canWithdraw` that takes an account and an amount, returning a `Bool`.

2. **Functional:** Write a function `sumEvenSquares : [Int] -> Int` that squares each number, filters for even squares, and sums them. Use `map`, `filter`, and `foldl`.

3. **Pattern Matching:** Define a variant `PaymentMethod` with cases for `Cash`, `BankTransfer` (with account number and routing number), and `Crypto` (with wallet address and chain). Write a function that pretty-prints each case.

4. **Records:** Create a `Person` record, then write a function `birthday` that increments their age and returns a new `Person`.

---

## Next Steps

→ [Chapter 04: Contract Templates & Choices](./04-contract-templates-and-choices.md)