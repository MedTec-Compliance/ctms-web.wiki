# 01 Initial Setup

Welcome to the **`ctms-web`** initialization guide. This section provides the core setup procedures, environment verification, and architectural prerequisites required by Frontend Engineers, Systems Architects, and IT Leads to ensure the web surface is completely operational and ready for use.

---

## Section Index

| Document | Description | Target Audience |
|---|---|---|
| **[02-overview-and-architecture.md](./02-overview-and-architecture.md)** | Technical breakdown of `ctms-web`, surface boundaries, and runtime architecture. | Frontend Engineers / Architects |
| **[02-environment-bootstrap.md](./02-environment-bootstrap.md)** | Scripted setup, toolchain validation, and container runtime initialization. | Frontend Engineers / IT Leads |
| **[03-environment-configuration.md](./03-environment-configuration.md)** | Configuration parameters, security flags, and backend endpoint targeting. | IT Leads / DevOps / Architects |

---

## Surface Operational Objective

`ctms-web` is the user-facing operational surface of the platform. Initializing this surface establishes the local/staging runtime, connects frontend clients to isolated backend endpoints (`ctms-api`, `ctms-secure-core`), and enforces the dual-landscape RBAC engine directly within the client bundle.

### Workstation Readiness Criteria
Completing the setup in this section guarantees that the workstation or deployment node has:
* **Validated Toolchains:** Environment runtime engines verified and aligned with strict version controls.
* **Isolated Mock API Ingress:** Functional mock services running locally to emulate `ctms-api` streams without external cloud dependencies.
* **Dual-Landscape Permission Contexts:** Active security profiles configured for local debugging of Investigator, Biostatistician, and QA roles.
* **Hermetic Build Pipeline:** Local package parity enforced via lockfile verification.

---

## Automated Environment Bootstrap

To automate toolchain verification (Node, pnpm, container sockets) and prepare the application workspace in a single execution, run:

```bash
pnpm run setup