# Chapter 08: Full-Stack Application Development

> **Goal:** Learn how to build a full-stack Canton Network application — from Daml contracts to backend API to React frontend. Covers the JSON Ledger API, SDKs, code generation, and PQS.

---

## 1. Application Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Frontend (React)                    │
│  UI components, wallet integration, TypeScript types   │
├─────────────────────────────────────────────────────┤
│                    Backend (Node.js)                   │
│  Business logic, auth, JSON Ledger API client          │
├─────────────────────────────────────────────────────┤
│              JSON Ledger API (REST)                    │
│  /v2/commands, /v2/state, /v2/updates, /v2/packages   │
├─────────────────────────────────────────────────────┤
│              Participant Node                          │
│  Hosts parties, validates transactions                 │
├─────────────────────────────────────────────────────┤
│              Daml Smart Contracts (DAR)                │
│  Templates, choices, authorization                     │
├─────────────────────────────────────────────────────┤
│              Global Synchronizer                       │
│  Orders transactions across network                    │
└─────────────────────────────────────────────────────┘
```

### Solidity Comparison

| Ethereum Stack | Canton Stack |
|---|---|
| React + wagmi/viem | React + Canton SDK + wallet adapter |
| Node.js + ethers.js | Node.js + Ledger API client |
| JSON-RPC (eth_* methods) | JSON Ledger API (REST endpoints) |
| Smart contract ABI | Generated TypeScript bindings |
| The Graph (subgraphs) | PQS (Participant Query Store) |
| MetaMask / WalletConnect | Canton Wallet / dApp SDK |
| Infura / Alchemy | Participant node (your own or hosted) |

---

## 2. The JSON Ledger API

The **JSON Ledger API** is a REST API for interacting with a Canton participant node. It's the primary way backend services communicate with the ledger.

### Key Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/v2/commands/submit-and-wait` | POST | Submit a command and wait for result |
| `/v2/commands/async-submit` | POST | Submit a command asynchronously |
| `/v2/state/active-contracts` | POST | Query active contracts |
| `/v2/updates` | POST | Stream transaction updates |
| `/v2/packages` | GET/POST | List/upload Daml packages |
| `/v2/parties` | GET/POST | List/allocate parties |
| `/v2/users` | GET/POST | Manage users |
| `/v2/state/ledger-end` | GET | Get current ledger offset |

### Authentication

The JSON Ledger API uses JWT-based authentication. Each request includes a token that identifies the user and the parties they can act as:

```bash
# Example: Submit a command with JWT auth
curl -X POST https://participant.example.com/v2/commands/submit-and-wait \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "commands": [
      {
        "templateId": "my-project:main:Token",
        "create": {
          "issuer": "alice",
          "owner": "bob",
          "amount": "100.0"
        }
      }
    ],
    "actAs": ["alice"],
    "readAs": [],
    "workflowId": "mint-token"
  }'
```

---

## 3. Creating Commands

### Create Command

```json
{
  "commands": [
    {
      "templateId": "myproject:main:Token",
      "create": {
        "issuer": "alice::1220abc...",
        "owner": "bob::1220def...",
        "amount": "100.0"
      }
    }
  ],
  "actAs": ["alice::1220abc..."],
  "readAs": [],
  "commandId": "mint-001",
  "deduplicationPeriod": { "duration": "300s" }
}
```

### Exercise Command

```json
{
  "commands": [
    {
      "templateId": "myproject:main:Token",
      "exercise": {
        "contractId": "00abc123...",
        "choice": "Transfer",
        "value": {
          "newOwner": "charlie::1220ghi...",
          "transferAmount": "30.0"
        }
      }
    }
  ],
  "actAs": ["bob::1220def..."],
  "readAs": [],
  "commandId": "transfer-001"
}
```

### Create-and-Exercise Command

```json
{
  "commands": [
    {
      "templateId": "myproject:main:TokenFactory",
      "createAndExercise": {
        "create": {
          "issuer": "alice::1220abc..."
        },
        "choice": "Mint",
        "value": {
          "recipient": "bob::1220def...",
          "amount": "100.0"
        }
      }
    }
  ],
  "actAs": ["alice::1220abc..."]
}
```

---

## 4. Querying Contracts

### Active Contracts Query

```bash
# Query all active Token contracts visible to the authenticated user
curl -X POST https://participant.example.com/v2/state/active-contracts \
  -H "Authorization: Bearer $JWT" \
  -H "Content-Type: application/json" \
  -d '{
    "filter": {
      "filters": [
        {
          "template": {
            "templateId": "myproject:main:Token"
          }
        }
      ]
    }
  }'
```

### Streaming Updates

```bash
# Stream transaction updates (Server-Sent Events)
curl -N https://participant.example.com/v2/updates \
  -H "Authorization: Bearer $JWT" \
  -H "Content-Type: application/json" \
  -d '{
    "begin": { "offset": "0" },
    "filter": {
      "filters": [
        {
          "template": {
            "templateId": "myproject:main:Token"
          }
        }
      ]
    }
  }'
```

---

## 5. Backend Development (TypeScript)

### Project Setup

```bash
mkdir my-canton-app && cd my-canton-app
npm init -y
npm install @daml/ledger typescript @types/node
npx tsc --init
```

### Generated TypeScript Bindings

When you build your Daml project, you can generate TypeScript bindings:

```bash
# In your Daml project
daml build
daml codegen ts -o ../backend/src/generated daml/main.daml
```

This generates TypeScript classes for each template:

```typescript
// Generated code: Token.ts
export interface Token {
  issuer: Party;
  owner: Party;
  amount: Decimal;
}

export class Token {
  static templateId = 'myproject:main:Token';
  
  // Create command
  static create(args: Token): CreateCommand<Token> { ... }
  
  // Exercise Transfer choice
  static Transfer(cid: ContractId<Token>, args: { newOwner: Party, transferAmount: Decimal }): ExerciseCommand { ... }
}
```

### Backend Service Example

```typescript
import { LedgerClient } from '@daml/ledger';
import * as jwt from 'jsonwebtoken';
import { Token } from './generated/Token';

// Create a ledger client
const client = new LedgerClient({
  baseUrl: 'https://participant.example.com',
  token: getUserToken(userId),
});

// Mint tokens
async function mintTokens(issuerId: string, recipient: string, amount: string) {
  const result = await client.createAndExercise(
    Token.TokenFactory.templateId,
    { issuer: issuerId },
    'Mint',
    { recipient, amount }
  );
  return result;
}

// Transfer tokens
async function transferTokens(
  tokenContractId: string,
  newOwner: string,
  transferAmount: string,
  senderActAs: string
) {
  const result = await client.exercise(
    Token.templateId,
    tokenContractId,
    'Transfer',
    { newOwner, transferAmount },
    { actAs: [senderActAs] }
  );
  return result;
}

// Query user's tokens
async function getUserTokens(userParty: string) {
  const contracts = await client.activeContracts(
    Token.templateId,
    { readAs: [userParty] }
  );
  return contracts;
}

// Stream updates
async function subscribeToTokenUpdates(userParty: string, callback: (update: any) => void) {
  const stream = client.updates(
    Token.templateId,
    { readAs: [userParty] }
  );
  
  stream.on('data', (update) => {
    callback(update);
  });
  
  stream.on('error', (err) => {
    console.error('Stream error:', err);
  });
}
```

### JWT Token Generation

```typescript
function getUserToken(userId: string): string {
  return jwt.sign(
    {
      ledgerId: 'my-ledger',
      applicationId: 'my-canton-app',
      participant: 'participant.example.com',
      admin: false,
      actAs: [`party-${userId}`],
      readAs: [],
    },
    process.env.JWT_SECRET!,
    { expiresIn: '1h' }
  );
}
```

---

## 6. Frontend Development (React)

### Setup

```bash
npx create-react-app frontend --template typescript
cd frontend
npm install @daml/ledger @daml/react
```

### React Hook for Daml Contracts

```typescript
import { useLedger, useStreamQuery, useQuery } from '@daml/react';
import { Token } from './generated/Token';

function TokenDashboard({ userParty }: { userParty: string }) {
  const ledger = useLedger();
  
  // Query all Token contracts visible to this user
  const tokens = useStreamQuery(Token, () => [], [userParty]);
  
  // Mint new tokens
  async function handleMint(amount: string, recipient: string) {
    await ledger.create(Token, {
      issuer: userParty,
      owner: recipient,
      amount,
    });
  }
  
  // Transfer tokens
  async function handleTransfer(contractId: string, newOwner: string, amount: string) {
    await ledger.exercise(Token.Transfer, contractId, {
      newOwner,
      transferAmount: amount,
    });
  }

  return (
    <div>
      <h1>My Tokens</h1>
      {tokens.contracts.map(({ contractId, payload }) => (
        <div key={contractId}>
          <span>Amount: {payload.amount}</span>
          <span>Owner: {payload.owner}</span>
          <button onClick={() => handleTransfer(contractId, 'bob', '10.0')}>
            Transfer 10
          </button>
        </div>
      ))}
      <button onClick={() => handleMint('100.0', userParty)}>
        Mint 100 Tokens
      </button>
    </div>
  );
}
```

### App Provider Setup

```typescript
import { DamlLedger } from '@daml/react';

function App() {
  return (
    <DamlLedger
      token={getToken()}
      party={userParty}
      httpBaseUrl={process.env.REACT_APP_LEDGER_API_URL}
    >
      <TokenDashboard userParty={userParty} />
    </DamlLedger>
  );
}
```

---

## 7. Participant Query Store (PQS)

PQS is a SQL-based query layer that mirrors your Daml contracts into PostgreSQL. It's like **The Graph** for Canton.

### What PQS Provides

- SQL queries across all contract types
- Historical queries (not just active contracts)
- Aggregations and joins
- Integration with existing BI tools

### Configuring PQS

```hocon
# pqs.conf
participant-query-store {
  enabled = true
  database {
    driver = "org.postgresql.Driver"
    url = "jdbc:postgresql://localhost:5432/pqs"
    user = "pqs"
    password = "pqs"
  }
  # Which templates to mirror
  templates = [
    "myproject:main:Token"
    "myproject:main:Trade"
  ]
}
```

### SQL Queries

```sql
-- Total token supply by issuer
SELECT issuer, SUM(amount) as total_supply
FROM token
WHERE archived = false
GROUP BY issuer;

-- Active trades by status
SELECT state, COUNT(*) as count
FROM trade
WHERE archived = false
GROUP BY state;

-- Transaction history for a user
SELECT * FROM token_events
WHERE owner = 'alice'
ORDER BY event_offset DESC;
```

### Using PQS from Backend

```typescript
import { Pool } from 'pg';

const pool = new Pool({
  host: 'localhost',
  database: 'pqs',
  user: 'pqs',
  password: 'pqs',
});

async function getTotalSupply(issuer: string): Promise<number> {
  const result = await pool.query(
    'SELECT SUM(amount) as total FROM token WHERE issuer = $1 AND archived = false',
    [issuer]
  );
  return parseFloat(result.rows[0].total || '0');
}
```

---

## 8. The cn-quickstart Project

The Canton Network provides a reference application called **cn-quickstart** that demonstrates a full-stack Canton app:

```bash
# Clone the quickstart
git clone https://github.com/canton-network/cn-quickstart.git
cd cn-quickstart

# Start the local network
dpm start

# The quickstart includes:
# - Daml contracts (daml/)
# - Backend service (backend/)
# - Frontend app (frontend/)
# - Docker Compose for local participant nodes
# - PQS configuration
```

### Quickstart Architecture

```
cn-quickstart/
├── daml/               # Smart contracts
│   ├── Main.daml
│   └── daml.yaml
├── backend/            # Node.js backend
│   ├── src/
│   │   ├── generated/  # TypeScript bindings
│   │   ├── routes/     # API routes
│   │   └── services/   # Business logic
│   └── package.json
├── frontend/           # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── generated/  # Frontend bindings
│   └── package.json
├── docker-compose.yml  # Local participant nodes
└── dpm.yaml            # DPM project config
```

---

## 9. Canton Coin and Traffic

Your application needs Canton Coin for transaction traffic. Key concepts:

### Traffic Credits

- Each transaction consumes **traffic credits** from the participant node.
- The participant buys traffic from the synchronizer using Canton Coin.
- Your app doesn't pay per-transaction gas — the participant handles traffic costs.

### App Rewards

- Applications that generate network activity can earn **Canton Coin rewards**.
- Create `FeaturedAppActivityMarker` contracts to record app activity.
- The network distributes rewards based on activity.

### Integration with Canton Coin

```haskell
-- Your app can integrate with the Canton Coin token standard
-- to enable payments, preapprovals, and wallet integration

template MyProduct
  with
    provider: Party
    customer: Party
    price: Decimal
  where
    signatory provider
    observer customer

    choice Purchase : ()
      controller customer
      do
        -- Use the token standard to transfer Canton Coin
        -- as payment for the product
        ...
```

---

## 10. Observability

### Logging

```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'app.log' }),
  ],
});

// Log all ledger interactions
async function exerciseWithLogging(cid: string, choice: string, args: any) {
  logger.info('Exercising choice', { cid, choice, args });
  try {
    const result = await ledger.exercise(cid, choice, args);
    logger.info('Choice exercised', { cid, result });
    return result;
  } catch (err) {
    logger.error('Exercise failed', { cid, error: err.message });
    throw err;
  }
}
```

### Metrics

Track key metrics:
- Transaction submission latency
- Transaction success/failure rate
- Active contract count per template
- PQS query latency

### Tracing

Use OpenTelemetry for distributed tracing across frontend → backend → ledger API → participant:

```typescript
import { trace, context } from '@opentelemetry/api';

const tracer = trace.getTracer('my-canton-app');

async function transferWithTracing(cid: string, newOwner: string) {
  return tracer.startActiveSpan('transfer-tokens', async (span) => {
    span.setAttribute('contract.id', cid);
    span.setAttribute('transfer.newOwner', newOwner);
    
    try {
      const result = await ledger.exercise(Token.Transfer, cid, { newOwner });
      span.setAttribute('transfer.success', true);
      return result;
    } catch (err) {
      span.setAttribute('transfer.success', false);
      span.recordException(err);
      throw err;
    } finally {
      span.end();
    }
  });
}
```

---

## Exercises

1. **Backend API:** Build a REST API with endpoints for minting tokens, querying balances, and transferring tokens. Use the generated TypeScript bindings.

2. **Frontend:** Build a React component that displays a user's token holdings and allows transferring tokens to another user.

3. **PQS Query:** Write a SQL query that shows the top 5 token holders by total amount, excluding archived contracts.

4. **Real-Time Updates:** Implement a WebSocket endpoint that streams token updates to the frontend in real-time.

5. **Observability:** Add structured logging and metrics to your backend service. Track transaction latency and success rate.

---

## Next Steps

→ [Chapter 09: Deployment, Upgrades & Production](./09-deployment-upgrades-and-production.md)