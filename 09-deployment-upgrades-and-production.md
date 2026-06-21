# Chapter 09: Deployment, Upgrades & Production

> **Goal:** Learn the full deployment lifecycle — from LocalNet to DevNet to TestNet to MainNet — package management, CI/CD, and Daml's native smart contract upgrade mechanism.

---

## 1. The Deployment Progression

```
LocalNet → DevNet → TestNet → MainNet
   ↑          ↑         ↑         ↑
  Dev      Testing   Staging   Production
```

| Environment | Purpose | Who Operates |
|---|---|---|
| **LocalNet** | Development & debugging | You (Docker Compose) |
| **DevNet** | Integration testing | Canton Network SVs (public, reset frequently) |
| **TestNet** | Pre-production staging | Canton Network SVs (stable, public) |
| **MainNet** | Production | Canton Network SVs (production, public) |

---

## 2. LocalNet — Your Development Environment

LocalNet is a full Canton Network running locally via Docker Compose. It includes participant nodes, a local synchronizer, PQS, and JSON Ledger API endpoints.

### Starting LocalNet with cn-quickstart

```bash
git clone https://github.com/canton-network/cn-quickstart.git
cd cn-quickstart
dpm start
```

### DPM (Daml Package Manager)

DPM is the project management tool for Canton Network applications:

```bash
dpm init my-project    # Initialize a new project
dpm build              # Build Daml contracts
dpm test               # Run tests
dpm upload --participant http://localhost:10001 --dar ./dist/my-project.dar
dpm vet --participant http://localhost:10001 --package my-project:0.1.0
dpm allocate-party --participant http://localhost:10001 --name "Alice"
```

---

## 3. Package Management — DARs

A **DAR (Daml Archive)** is the compiled output of your Daml project — like compiled bytecode in Solidity, but a zip file containing Daml-LF.

### Building and Uploading

```bash
# Build
daml build
# Output: .daml/dist/my-project-0.1.0.dar

# Upload to participant
dpm upload --participant http://localhost:10001 --dar ./dist/my-project-0.1.0.dar

# Vet the package (enable it)
dpm vet --participant http://localhost:10001 --package my-project:0.1.0
```

### Best Practices

1. **Version your packages** — Use semantic versioning
2. **Test before uploading** — Run `daml test` first
3. **Vet on all participants** — Each participant must vet independently
4. **Document dependencies** — List all DAR dependencies in daml.yaml

---

## 4. Smart Contract Upgrades (SCU)

One of Canton's biggest advantages over Ethereum is **native smart contract upgrades** — no proxy patterns, no migration scripts.

### What Can Be Upgraded?

| Change | Allowed? |
|---|---|
| Add new template | ✅ |
| Add new choice | ✅ |
| Add new field with default | ✅ |
| Change signatory/controller | ❌ |
| Change field type | ❌ |
| Remove a field | ❌ |
| Remove a choice | ❌ |

### Writing an Upgrade

#### V1: Original

```haskell
template Asset
  with
    issuer: Party
    owner: Party
    name: Text
  where
    signatory issuer
    observer owner

    choice Transfer : ContractId Asset
      with newOwner: Party
      controller owner
      do
        archive self
        create Asset with issuer, owner = newOwner, name
```

#### V2: Upgraded

```haskell
template Asset
  with
    issuer: Party
    owner: Party
    name: Text
    description: Text  -- NEW FIELD with default
  where
    signatory issuer
    observer owner

    choice Transfer : ContractId Asset
      with newOwner: Party
      controller owner
      do
        archive self
        create Asset with issuer, owner = newOwner, name, description

    -- NEW CHOICE
    choice UpdateDescription : ContractId Asset
      with newDescription: Text
      controller owner
      do
        archive self
        create Asset with issuer, owner, name, description = newDescription
```

### Deploying an Upgrade

```bash
# 1. Build V2
daml build

# 2. Upload V2 DAR
dpm upload --participant http://localhost:10001 --dar ./dist/my-project-0.2.0.dar

# 3. Vet V2
dpm vet --participant http://localhost:10001 --package my-project:0.2.0

# V1 contracts are now accessible via V2 code!
```

### Testing Upgrades

```haskell
test_upgrade : Script ()
test_upgrade = do
  alice <- allocateParty "Alice"
  v1Cid <- submit alice do
    create V1.Asset with issuer = alice, owner = alice, name = "Gold"
  v2Cid <- submit alice do
    exercise v1Cid V2.UpdateDescription with newDescription = "Shiny gold"
  (_, asset) <- submit alice do
    fetch v2Cid
  assertMsg "Description set" (asset.description == "Shiny gold")
```

---

## 5. CI/CD Pipeline

### GitHub Actions

```yaml
name: Canton CI/CD
on:
  push:
    branches: [main, develop]
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Daml SDK
        run: curl -sSL https://get.daml.com | sh
      - name: Build
        run: dpm build
      - name: Test
        run: dpm test
      - name: Generate TypeScript bindings
        run: daml codegen ts -o backend/src/generated daml/main.daml
      - name: Upload DAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: my-project-dar
          path: .daml/dist/*.dar

  deploy-devnet:
    needs: build-and-test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: my-project-dar
      - name: Upload to DevNet
        run: |
          dpm upload \
            --participant ${{ secrets.DEVNET_PARTICIPANT_URL }} \
            --token ${{ secrets.DEVNET_JWT }} \
            --dar ./my-project-0.1.0.dar
      - name: Vet on DevNet
        run: |
          dpm vet \
            --participant ${{ secrets.DEVNET_PARTICIPANT_URL }} \
            --token ${{ secrets.DEVNET_JWT }} \
            --package my-project:0.1.0
```

---

## 6. Environment Configuration

```yaml
# dpm.yaml
environments:
  local:
    participant_url: http://localhost:10001
    admin_token: ${LOCAL_ADMIN_TOKEN}
    synchronizer_id: my-local-synchronizer
  devnet:
    participant_url: https://devnet-participant.canton.network
    admin_token: ${DEVNET_ADMIN_TOKEN}
    synchronizer_id: global::devnet
  testnet:
    participant_url: https://testnet-participant.canton.network
    admin_token: ${TESTNET_ADMIN_TOKEN}
    synchronizer_id: global::testnet
  mainnet:
    participant_url: https://mainnet-participant.canton.network
    admin_token: ${MAINNET_ADMIN_TOKEN}
    synchronizer_id: global::mainnet
```

---

## 7. Party Management in Production

### Allocating Parties

```bash
dpm allocate-party \
  --participant http://localhost:10001 \
  --name "alice@example.com" \
  --display-name "Alice"
```

### User Management

Users authenticate via JWT/OIDC and can act as one or more parties:

```bash
curl -X POST http://localhost:10001/v2/users \
  -H "Authorization: Bearer $ADMIN_JWT" \
  -d '{
    "user": {
      "userId": "alice-user",
      "primaryParty": "alice::1220abc..."
    },
    "rights": [
      { "canActAs": { "party": "alice::1220abc..." } }
    ]
  }'
```

### External Parties

For production, external parties manage their own keys off-node:

```bash
openssl genpkey -algorithm Ed25519 -out alice-key.pem
dpm allocate-external-party \
  --participant http://localhost:10001 \
  --public-key alice-key.pub
```

---

## 8. Upgrade Deployment Strategy

### Rolling Out

1. Build and test V2 locally
2. Upload V2 DAR to DevNet — test with real data
3. Upload V2 DAR to TestNet — validate with staging data
4. Upload V2 DAR to MainNet
5. Vet V2 on all participants
6. Update backend/frontend to use V2 bindings
7. Monitor for errors

### Rollback Strategy

1. Unvet V2 on all participants
2. V1 remains active — existing contracts still use V1
3. Fix V2 and redeploy as V3

---

## 9. Production Checklist

### Pre-Deployment
- [ ] All Daml tests pass
- [ ] Integration tests pass
- [ ] E2E tests pass
- [ ] DAR built and versioned
- [ ] Upgrade compatibility tested
- [ ] Security review completed

### Deployment
- [ ] DAR uploaded to all participant nodes
- [ ] Package vetted on all participants
- [ ] Parties allocated
- [ ] Users created with correct rights
- [ ] Backend connected to correct participant
- [ ] PQS configured and running
- [ ] Monitoring configured

### Post-Deployment
- [ ] Smoke test: create a contract, exercise a choice
- [ ] Monitor transaction success rate
- [ ] Check PQS is indexing correctly
- [ ] Verify privacy boundaries

---

## Exercises

1. **Local Setup:** Clone cn-quickstart, start LocalNet, create and exercise contracts.

2. **Upgrade Lab:** Create V1 with a simple template. Build V2 adding a new field and choice. Upload both, verify V2 works on V1 contracts.

3. **CI/CD:** Set up a GitHub Actions pipeline that builds, tests, and deploys.

4. **Rollback Drill:** Deploy V2, then unvet V2. Verify V1 contracts still work.

---

## Next Steps

→ [Chapter 10: Production Best Practices](./10-production-best-practices.md)