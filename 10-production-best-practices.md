# Chapter 10: Production Best Practices

> **Goal:** Learn security best practices, performance optimization, error handling, and compliance considerations for production Canton Network applications.

---

## 1. Security Best Practices

### 1.1 Authorization Security

**Rule: Principle of Least Privilege**

Only grant the minimum necessary authorization. Every signatory, observer, and controller should be there for a reason.

```haskell
-- BAD: Too many stakeholders
template SensitiveData
  with
    owner: Party
    data: Text
    allParties: [Party]  -- everyone is a stakeholder!
  where
    signatory owner
    observer allParties  -- data leaks to everyone

-- GOOD: Minimal stakeholders
template SensitiveData
  with
    owner: Party
    data: Text
  where
    signatory owner
    -- Only add observers when explicitly needed
```

**Rule: Validate All Inputs in Choices**

```haskell
template SafeTransfer
  with
    sender: Party
    receiver: Party
    amount: Decimal
  where
    signatory sender, receiver

    choice Execute : ()
      controller sender, receiver
      do
        -- Always validate
        assertMsg "Amount must be positive" (amount > 0.0)
        assertMsg "Amount too large" (amount <= 1000000.0)
        assertMsg "Sender and receiver must differ" (sender /= receiver)
        archive self
```

**Rule: Use Multi-Party Authorization for High-Value Operations**

```haskell
template HighValueTransfer
  with
    initiator: Party
    approver: Party
    amount: Decimal
  where
    signatory initiator, approver  -- both must authorize

    choice Execute : ()
      controller initiator, approver  -- both must exercise
      do
        archive self
```

### 1.2 API Security

**JWT Token Management**

```typescript
// GOOD: Short-lived tokens with specific scopes
function createUserToken(userId: string, parties: string[]): string {
  return jwt.sign(
    {
      ledgerId: 'my-ledger',
      applicationId: 'my-app',
      actAs: parties,           // Can only act as specific parties
      readAs: [],               // No extra read access
      admin: false,             // Never grant admin to end users
    },
    process.env.JWT_SECRET!,
    { expiresIn: '15m' }       // Short-lived tokens
  );
}

// BAD: Long-lived admin tokens
function insecureToken(): string {
  return jwt.sign(
    { admin: true },           // Full admin access!
    process.env.JWT_SECRET!,
    { expiresIn: '365d' }      // Valid for a year!
  );
}
```

**Rate Limiting**

```typescript
import rateLimit from 'express-rate-limit';

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100,                   // Max 100 requests per window
  message: 'Too many requests',
});

app.use('/api/', apiLimiter);
```

### 1.3 Key Management

- Use **KMS** (AWS KMS, GCP KMS) for production key storage
- **Rotate keys** regularly
- Use **external signing** for high-value parties
- Never store private keys in code or config files
- Use environment variables or secret managers

```bash
# Production key generation
openssl genpkey -algorithm Ed25519 -out production-key.pem

# Store in KMS, not on disk
aws kms create-key --key-usage SIGN_VERIFY --key-spec ECC_NIST_P256
```

---

## 2. Performance Best Practices

### 2.1 Contract Design for Performance

**Minimize Contract Count**

In Canton, you pay for **traffic** (transaction volume), not computation. Fewer contracts = less traffic.

```haskell
-- BAD: One contract per small unit
template MicroToken
  with
    issuer: Party
    owner: Party
    amount: Decimal  -- 0.001 each
  where
    signatory issuer
    observer owner
-- 1000 tokens = 1000 contracts = 1000 transactions to transfer

-- GOOD: One contract per meaningful holding
template TokenHolding
  with
    issuer: Party
    owner: Party
    amount: Decimal  -- 1000.0 total
  where
    signatory issuer
    observer owner
    key (issuer, owner) : (Party, Party)
    maintainer issuer
-- 1 holding = 1 contract = 1 transaction to transfer
```

**Batch Operations**

```haskell
-- Use a single transaction to process multiple items
template BatchProcessor
  with
    operator: Party
  where
    signatory operator

    choice ProcessBatch : Int
      with
        items: [BatchItem]
      controller operator
      do
        -- Process all items in a single transaction
        mapA_ (\item -> do
          create ProcessedItem with
            operator
            data = item.data
        ) items
        return (length items)
```

**Use Non-Consuming Choices for Reads**

```haskell
-- GOOD: Non-consuming read
nonconsuming choice GetBalance : Decimal
  controller owner
  do
    return balance

-- BAD: Consuming read (archives and recreates unnecessarily)
choice GetBalance : ContractId Account
  controller owner
  do
    archive self
    create Account with owner, balance
```

### 2.2 Query Optimization

**Use Contract Keys for Lookups**

```haskell
-- GOOD: O(1) lookup by key
maybeAccount <- queryContractKey @Account (bank, owner)

-- BAD: Scan all contracts (O(n))
allAccounts <- query @Account bank
let maybeAccount = find (\(_, a) -> a.owner == owner) allAccounts
```

**Use PQS for Complex Queries**

```sql
-- PQS can do efficient SQL queries
SELECT owner, SUM(amount) as total
FROM token_holding
WHERE archived = false AND issuer = $1
GROUP BY owner
ORDER BY total DESC
LIMIT 10;
```

### 2.3 Transaction Batching

Batch multiple commands into a single transaction to reduce traffic:

```typescript
// GOOD: Single transaction with multiple commands
async function batchTransfer(transfers: Transfer[]) {
  const commands = transfers.map(t => ({
    templateId: 'myproject:main:Token',
    exercise: {
      contractId: t.tokenCid,
      choice: 'Transfer',
      value: { newOwner: t.to, transferAmount: t.amount },
    },
  }));

  await client.submitCommands(commands, { actAs: [sender] });
}

// BAD: Multiple separate transactions
async function slowTransfer(transfers: Transfer[]) {
  for (const t of transfers) {
    await client.exercise('Token', t.tokenCid, 'Transfer', { ... });
  }
}
```

---

## 3. Error Handling

### 3.1 Daml-Level Error Handling

**Use Assert with Descriptive Messages**

```haskell
choice Withdraw : ContractId Account
  with amount: Decimal
  controller owner
  do
    assertMsg "Amount must be positive" (amount > 0.0)
    assertMsg "Insufficient funds: balance=" <> show balance <> ", requested=" <> show amount
      (balance >= amount)
    archive self
    create Account with owner, balance = balance - amount
```

**Use Try-Catch for Optional Operations**

```haskell
choice SafeTransfer : Optional (ContractId Token)
  with
    tokenCid: ContractId Token
    newOwner: Party
  controller owner
  do
    result <- try @Text (exercise tokenCid Transfer with newOwner)
    case result of
      Right newCid -> pure (Some newCid)
      Left err -> do
        debug "Transfer failed: " <> err
        pure None
```

### 3.2 Backend Error Handling

```typescript
class CantonError extends Error {
  constructor(
    public code: string,
    message: string,
    public details?: any
  ) {
    super(message);
  }
}

async function safeExercise(
  templateId: string,
  contractId: string,
  choice: string,
  args: any,
  actAs: string[]
): Promise<any> {
  try {
    const result = await client.exercise(templateId, contractId, choice, args, { actAs });
    return result;
  } catch (err) {
    if (err.status === 401) {
      throw new CantonError('UNAUTHORIZED', 'Authentication failed');
    } else if (err.status === 403) {
      throw new CantonError('FORBIDDEN', 'Not authorized to act as this party');
    } else if (err.status === 409) {
      throw new CantonError('CONFLICT', 'Contract already archived or choice already exercised');
    } else if (err.status === 422) {
      throw new CantonError('VALIDATION_ERROR', err.body?.message || 'Transaction rejected', err.body);
    } else {
      throw new CantonError('UNKNOWN', 'Unexpected error', err);
    }
  }
}
```

### 3.3 Idempotency and Command Deduplication

```typescript
// Use command IDs for idempotency
async function idempotentTransfer(
  tokenCid: string,
  newOwner: string,
  amount: string,
  idempotencyKey: string  // Unique per logical operation
): Promise<any> {
  const commandId = `transfer-${idempotencyKey}`;
  
  try {
    return await client.exercise(
      'myproject:main:Token',
      tokenCid,
      'Transfer',
      { newOwner, transferAmount: amount },
      { actAs: [sender], commandId }
    );
  } catch (err) {
    // If duplicate command, the ledger will return the original result
    if (err.code === 'DUPLICATE_COMMAND') {
      return await client.getCommandResult(commandId);
    }
    throw err;
  }
}
```

---

## 4. Compliance Considerations

### 4.1 Privacy and Data Protection

Canton's privacy model is a significant advantage for compliance:

- **GDPR**: Personal data can be stored in contracts visible only to relevant parties
- **Audit trails**: Every contract creation/archival is recorded in the ledger
- **Data minimization**: Only stakeholders see contract data

```haskell
-- Design for GDPR compliance
template PersonalData
  with
    controller: Party  -- Data controller (GDPR term)
    subject: Party     -- Data subject
    data: Text
  where
    signatory controller
    observer subject

    -- Right to erasure
    choice EraseData : ()
      controller controller, subject  -- Both must agree
      do
        archive self
        -- Once archived, data is no longer active
        -- (historical records may still exist in pruned ledger)
```

### 4.2 Audit Logging

```haskell
-- Every state change creates an immutable audit trail
template AuditEntry
  with
    auditor: Party
    actor: Party
    action: Text
    timestamp: Time
    details: Text
  where
    signatory auditor
    observer actor

    -- Non-consuming: audit entries are never modified
    -- They form an append-only log
```

### 4.3 Regulatory Access

Design contracts so regulators can be added as observers when needed:

```haskell
template RegulatedAsset
  with
    issuer: Party
    owner: Party
    regulator: Optional Party  -- Can add regulator when needed
  where
    signatory issuer
    observer owner
    -- Conditionally add regulator as observer
    -- (implemented via a separate disclosure mechanism)
```

---

## 5. Monitoring and Alerting

### Key Metrics to Monitor

| Metric | Alert Threshold |
|---|---|
| Transaction success rate | < 95% |
| Transaction latency (P99) | > 5 seconds |
| Active contract count | Unexpected growth |
| Traffic consumption rate | Approaching limit |
| PQS lag | > 60 seconds behind ledger |
| Participant node health | Node down |
| JWT auth failures | Spike in failures |

### Prometheus + Grafana

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'canton-participant'
    metrics_path: /metrics
    static_configs:
      - targets: ['participant:10001']
  
  - job_name: 'my-backend'
    static_configs:
      - targets: ['backend:3000']
```

```typescript
// Expose metrics from your backend
import { Counter, Histogram, register } from 'prom-client';

const txCounter = new Counter({
  name: 'canton_transactions_total',
  help: 'Total transactions submitted',
  labelNames: ['type', 'status'],
});

const txLatency = new Histogram({
  name: 'canton_transaction_latency_seconds',
  help: 'Transaction latency',
  labelNames: ['type'],
  buckets: [0.1, 0.5, 1, 2, 5, 10],
});

// Track in your code
async function submitTransaction(type: string, fn: () => Promise<any>) {
  const start = Date.now();
  try {
    const result = await fn();
    txCounter.inc({ type, status: 'success' });
    return result;
  } catch (err) {
    txCounter.inc({ type, status: 'error' });
    throw err;
  } finally {
    txLatency.observe({ type }, (Date.now() - start) / 1000);
  }
}
```

---

## 6. Disaster Recovery

### Backup Strategy

1. **Participant database** — Regular PostgreSQL backups
2. **DAR files** — Store in version control + artifact registry
3. **Configuration** — Store in version control
4. **Keys** — Backup KMS keys (but never export private keys)

### Multi-Hosting for Resilience

A party can be hosted on **multiple participant nodes** for high availability:

```
┌─────────────┐     ┌─────────────┐
│ Participant A │     │ Participant B │
│  (Primary)    │     │  (Backup)     │
│               │     │               │
│  Hosts: Alice │     │  Hosts: Alice │
└───────────────┘     └───────────────┘
         │                    │
         └── Synchronized ────┘
```

If Participant A goes down, Participant B can continue submitting transactions for Alice.

---

## 7. The Complete Production Checklist

### Security
- [ ] Principle of least privilege for all signatories/observers/controllers
- [ ] All inputs validated with `assertMsg`
- [ ] JWT tokens are short-lived with minimal scopes
- [ ] Rate limiting on all API endpoints
- [ ] Keys stored in KMS, never in code
- [ ] External signing for high-value parties
- [ ] Security review of all Daml code

### Performance
- [ ] Contracts designed to minimize contract count
- [ ] Batch operations where possible
- [ ] Non-consuming choices for reads
- [ ] Contract keys for lookups
- [ ] PQS for complex queries
- [ ] Load tested under expected production volume

### Reliability
- [ ] Comprehensive error handling in backend
- [ ] Idempotent operations with command deduplication
- [ ] Monitoring and alerting configured
- [ ] Multi-hosting for critical parties
- [ ] Backup and restore procedures tested
- [ ] Disaster recovery plan documented

### Compliance
- [ ] Privacy design reviewed for regulatory requirements
- [ ] Audit trail for all critical operations
- [ ] Data retention policies defined
- [ ] Regulatory access mechanisms in place

### Operations
- [ ] CI/CD pipeline with automated tests
- [ ] Upgrade strategy documented and tested
- [ ] Rollback procedure tested
- [ ] On-call runbook with common incident responses
- [ ] Traffic consumption monitored
- [ ] PQS lag monitored

---

## Final Project: Build a Production-Ready Token System

Combine everything you've learned to build a complete token system:

### Requirements

1. **Token Contract** with mint, transfer, burn, and merge
2. **Multi-sig** admin operations (minting, pausing)
3. **Pausable** mechanism for emergency stops
4. **Allowance** pattern for delegated transfers
5. **Interfaces** implementing the Canton Network Token Standard
6. **Contract keys** for efficient lookups
7. **Full test suite** covering all choices and failure cases
8. **Backend API** with JWT auth, rate limiting, and error handling
9. **React frontend** with wallet integration
10. **CI/CD pipeline** deploying to DevNet
11. **Monitoring** with Prometheus metrics
12. **Upgrade path** for future V2 with new features

### Getting Started

```bash
# Initialize the project
dpm init production-token
cd production-token

# Structure
# daml/         — Smart contracts
# test/         — Daml Script tests
# backend/      — Node.js API
# frontend/     — React app
# .github/      — CI/CD workflows
# docker/       — Docker Compose for LocalNet
```

This project will take you through every concept in this course and produce a portfolio-worthy production application.

---

## Course Complete!

Congratulations! You've completed the **Canton & Daml Deep Course for Blockchain Developers**. You now have the knowledge to:

✅ Understand Canton's architecture and how it differs from Ethereum
✅ Map Solidity concepts to Daml equivalents
✅ Write Daml smart contracts with templates, choices, and authorization
✅ Design multi-party workflows with privacy
✅ Use contract keys, interfaces, and time-based logic
✅ Write comprehensive tests with Daml Script
✅ Build full-stack applications with JSON Ledger API
✅ Deploy and upgrade contracts in production
✅ Apply security, performance, and compliance best practices

### Where to Go Next

- **Official Docs**: [docs.canton.network](https://docs.canton.network)
- **cn-quickstart**: Clone and explore the reference application
- **Canton Network Discord**: Join the developer community
- **CIPs**: Read Canton Improvement Proposals for upcoming standards
- **Build**: Start your own project — the best way to learn is by building!

---

> *"The best way to learn Canton is to build on Canton. Start small, iterate, and ship."*