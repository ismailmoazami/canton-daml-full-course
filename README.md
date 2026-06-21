# Canton & Daml — A Deep Course for Blockchain Developers

> **Audience:** Developers with Solidity/blockchain experience who want to build production-ready applications on Canton Network.
>
> **Goal:** Go from zero to production — understand the paradigm, master the Daml language, build full-stack apps, test, deploy, upgrade, and operate in production.

---

## How to Use This Course

This course is organized into 10 chapters that mirror the official Canton Network developer documentation but are **restructured and deepened** for someone who already understands blockchain fundamentals. Each chapter includes:

- Concept explanations with **Solidity comparisons** where relevant
- **Code examples** you can run
- **Exercises** to reinforce learning
- **Production notes** for real-world readiness

### Prerequisites

| Required | Helpful |
|---|---|
| Programming experience (any language) | Functional programming (Haskell, OCaml, F#) |
| Command-line familiarity | Docker |
| Git | PostgreSQL |
| Blockchain/Solidity background | |

### Setup Quick Reference

```bash
# Install the Daml SDK
curl -sSL https://get.daml.com | sh

# Verify installation
daml version

# Install the VS Code extension
code --install-extension digitalasset.daml

# Install DPM (Daml Package Manager — used for Canton Network projects)
# Follow: https://docs.canton.network/appdev/modules/m3-dev-environment
```

---

## Course Outline

| Chapter | Title | Focus |
|---|---|---|
| [01](./01-canton-architecture-and-mental-models.md) | Canton Architecture & Mental Models | How Canton differs from Ethereum; privacy, parties, synchronizers |
| [02](./02-solidity-to-daml-translation.md) | Solidity → Daml: Concept Translation | Side-by-side mapping of EVM concepts to Canton equivalents |
| [03](./03-daml-language-fundamentals.md) | Daml Language Fundamentals | Types, functions, pattern matching, the Prelude |
| [04](./04-contract-templates-and-choices.md) | Contract Templates & Choices | The core building blocks: templates, signatories, observers, choices |
| [05](./05-authorization-privacy-and-design-patterns.md) | Authorization, Privacy & Design Patterns | Controllers, stakeholder consensus, multi-party workflows |
| [06](./06-contract-keys-interfaces-and-time.md) | Contract Keys, Interfaces & Time | Advanced modeling: keys, interfaces, time-based logic |
| [07](./07-testing-daml-contracts.md) | Testing Daml Contracts | Daml Script, test frameworks, strategies |
| [08](./08-full-stack-application-development.md) | Full-Stack Application Development | JSON Ledger API, SDKs, backend, frontend, PQS |
| [09](./09-deployment-upgrades-and-production.md) | Deployment, Upgrades & Production | LocalNet → DevNet → TestNet → MainNet, CI/CD, SCUs |
| [10](./10-production-best-practices.md) | Production Best Practices | Security, performance, error handling, compliance |

---

## Official Documentation Reference

This course is built from the [Canton Network Docs](https://docs.canton.network). After completing it, the official docs serve as your reference manual. Key sections:

- [Choose Your Path](https://docs.canton.network/appdev/get-started/choose-your-path)
- [Daml Language Reference](https://docs.canton.network/appdev/reference/daml-language-reference)
- [JSON Ledger API Reference](https://docs.canton.network/api-reference)
- [Smart Contract Upgrading Reference](https://docs.canton.network/appdev/deep-dives/smart-contract-upgrading-reference)

---

## License

Course material is original, based on publicly available Canton Network documentation (CC-BY-4.0) and Daml open-source projects (Apache-2.0).