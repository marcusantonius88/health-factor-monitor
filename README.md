# Health Factor Monitor

**Monitor decentralized lending positions on Aave and Kamino directly from the terminal.**

A Go CLI for querying lending positions' Health Factors, ranking risk, and presenting results clearly — built with fault tolerance and an extensible provider architecture.

The Aave position used by the Base integration runs on **Base**, an Ethereum
Layer 2 network. Ethereum remains the EVM compatibility reference and the
`ethereum` entry is used separately for Aave on Ethereum Mainnet.

---

## 🎯 Problem

In the DeFi ecosystem, the Health Factor is a core metric to assess the risk of a credit position. In protocols such as Aave and Kamino, a position's health can change quickly due to market conditions, volatility, and leverage.

For users managing multiple positions across protocols, tracking this metric manually is slow and often affected by integration issues.

Health Factor Monitor solves this by providing a simple, automated experience to:

- Load positions configured in JSON;
- Validate required network entries and wallet address formats before execution;
- Query multiple protocols in a single flow;
- Display results in a readable terminal summary grouped by network;
- Maintain robustness even when some providers fail.

---

## 🚀 Delivered MVP

The MVP focuses on productivity and reliability.

### Current Features

- Support for Aave on Ethereum Mainnet;
- Support for Aave on **Base, an Ethereum Layer 2 network**;
- Support for Kamino on Solana;
- Load and validate configuration from JSON;
- Validate RPC endpoint entries and wallet addresses;
- Visual Health Factor indicators rendered by the CLI:
  - 🟩 Safe: HF >= 1.50
  - 🟨 Attention: 1.10 <= HF < 1.50
  - 🟥 Critical: HF < 1.10
- Run checks per protocol or for all configured positions;
- Per-position fault tolerance;
- Terminal output with emoji indicators and Health Factor values;
- Exit status `0` when at least one position succeeds, or `1` when no position succeeds.

### Estimated Contribution for Desired Health Factor

The classification remains: `HF >= 1.50` is Safe. Separately, the desired
Health Factor for contribution estimates is `2.00`.

When a supported Aave/Base or Kamino/Solana position has a Health Factor below
`2.00`, the CLI estimates the additional collateral needed to reach at least
`2.00`, even when the position is currently classified as Safe.

- Aave on Base reports the estimate for an eligible BTC-denominated collateral
  asset accepted by the position.
- Kamino on Solana reports the estimate for SOL.
- If Kamino does not expose the active elevation group, the SOL estimate uses a
  conservative public fallback based on the SOL reserve LTV and obligation
  aggregate liquidation LTV, plus public borrow factors.
- Values are displayed only in USD, directly below the corresponding network
  summary.
- A position with `HF >= 2.00` does not show an estimate or unavailable
  contribution line.
- If current prices or protocol risk parameters cannot be verified, the CLI
  reports the contribution as unavailable and does not print a numeric amount.
- The estimate is informational only. The application does not purchase,
  deposit, or otherwise execute any transaction.

Example:

```text
HEALTH FACTOR MONITOR
---------------------
Desired Health Factor: 2.00
Base:	🟩 1.52
	Required contribution BTC: USD 2,599.77
Solana:	🟩 1.76
	Required contribution SOL: USD 188.56
```

### How the Application Works

The CLI reads a configuration file, validates the provided data, and then queries each position using the corresponding provider. Configuration validation checks required fields, supported protocols and networks, wallet address formats, and whether an endpoint entry exists for each position's network. It does not probe endpoint availability before querying.

For Aave on Ethereum, the provider first queries the V3 contract and falls back to the V2 pool when V3 returns an effectively infinite health factor. For Kamino, the health factor is derived from portfolio LTV data and supply-only positions are ignored as they do not represent active debt.

If a position fails due to timeout, unavailable RPC/API, malformed response, or missing active debt, the rest of positions are still processed and the program continues running. HTTP requests use a 30-second client timeout.

### Architecture

The application is designed with a clear separation of concerns between domain, application, and infrastructure.

```mermaid
flowchart TD
    CLI["CLI\nhf"] --> CHECK["Check Service\n orchestration"]
    CHECK --> AAVE["Aave Provider\nEthereum / Base RPC"]
    CHECK --> KAMINO["Kamino Provider\nKamino API"]
    AAVE --> DOMAIN["Domain / Models\nConfig / Provider\nHealthFactor"]
    KAMINO --> DOMAIN
```

### Layers

- **Domain**: entities and business rules such as `Config`, `HealthFactor`, `ProviderResult`, and risk classification.
- **Application**: orchestrator responsible for mapping positions to providers and handling failures in a resilient way.
- **Infrastructure**: adapters for Aave and Kamino, plus the JSON configuration loader.
- **Interface**: CLI that renders a readable network-based summary with emoji indicators and defines exit status behavior.

### Main Contracts

The architecture follows a provider interface pattern, enabling the addition of new protocols without coupling service logic to concrete protocol implementations.

---

## 🛠️ Technology Stack

### Language and Runtime

- Go
- Terminal-first CLI

### Supported Protocols and Networks

- Aave on Ethereum Mainnet;
- Aave on Base, an Ethereum-compatible Layer 2 network;
- Kamino on Solana;

### Integrations and Formats

- JSON-RPC for Ethereum and Base;
- REST API for Kamino
- Ethereum and Solana address validation
- JSON configuration loading
- Emoji-based Health Factor classification

### Tests

- Unit tests for the domain, providers, and service
- Validation of behavior in success, timeout, and error scenarios
- Coverage for classification rules, configuration, and failure recovery

---

## 🚀 How to Use

### 1. Configuration

Create a configuration file with positions and RPC endpoints.

```json
{
  "rpc_endpoints": {
    "ethereum": "https://ethereum-rpc.publicnode.com",
    "base": "https://mainnet.base.org",
    "solana": "https://api.mainnet-beta.solana.com"
  },
  "positions": [
    {
      "alias": "ethereum-borrower",
      "address": "0x168378977EDcB8B5c93025213e41cDD76e5EE058",
      "network": "base",
      "protocol": "aave"
    },
    {
      "alias": "solana-borrower",
      "address": "HX7qXRFZhgBFmJdE46BnsLEvtLdb14cBh1rMZiAA1x8C",
      "network": "solana",
      "protocol": "kamino"
    }
  ]
}
```

### 2. Install the CLI

Build and install the `hf` command in the Go binary directory:

```bash
make install
```

If the Go binary directory is not already in your `PATH`, add it to your shell configuration:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

### 3. Run

```bash
hf
```

The CLI loads the configuration automatically from the user configuration
directory (`hf/config.json`) or a local `config.json`. Use `-config` only when
you want to select a different configuration file.

For development, the CLI can still be run from the source tree:

```bash
go run ./cmd/hfmon
```

### 4. Example Output

```text
HEALTH FACTOR MONITOR
---------------------
Desired Health Factor: 2.00
Base:	🟩 1.52
	Required contribution BTC: USD 2,599.77
Solana:	🟩 1.76
	Required contribution SOL: USD 188.56
```

Contribution amounts are illustrative. The CLI shows an estimate (or an
unavailable status) when the Health Factor is below `2.00`; otherwise, it
omits the contribution line.

The output uses the network name rather than the configured alias or protocol. A position without an active debt is rendered as `no active debt` only when the provider returns an effectively infinite Aave health factor; provider failures or missing active borrow records are shown as `HF: unavailable`.

### Running `hf` from Any Directory

After installing with `make install`, the CLI can discover the configuration
automatically. Configure the global file in the OS user configuration directory:

```bash
mkdir -p "$HOME/.config/hf"
# Run this command from the project root.
cp ./config.json "$HOME/.config/hf/config.json"
hf
```

You can also set an environment override:

```bash
export HFMON_CONFIG="$HOME/.config/hf/config.json"
hf
```

Resolution order:

1. `-config` explicit flag
2. `HFMON_CONFIG`
3. User configuration directory: `hf/config.json`
4. Local `config.json`

### 5. Filter by Protocol

```bash
hf -protocol aave
```

---

## 🧪 Validation and Robustness

The application is built with realistic operational failures:

- Invalid or unavailable RPC;
- Malformed provider response;
- Query timeout;
- Invalid address;
- Unsupported protocol;
- Missing configuration or required data.

When an item fails, the system continues processing the rest without crashing. The CLI prints the unavailable result but does not print the underlying provider error. If at least one result succeeds, the process exits with status `0`; otherwise it exits with status `1`.

---

## 📁 Project Structure

```text
cmd/
  hfmon/
internal/
  application/
  domain/
  infrastructure/
    aave/
    kamino/
    config/
  interfaces/
    cli/
tests/
  integration/
  testdata/
specs/
```

---

## 🤖 AI-Assisted Development

This project was developed using Spec-Driven Development (SDD), with GitHub Spec Kit and OpenCode supporting the development workflow.

AI was used as part of the software engineering process, not just as a code generator. Product, architecture, and scope decisions were defined and reviewed by humans before and during implementation.

### 🧠 Development Workflow

1. **Constitution** — definition of architectural principles, technologies, constraints, and project guidelines. ( `/speckit.constitution` )
2. **Specification** — definition of the problem, expected behavior, functional requirements, and business value. ( `/speckit.specify` )
3. **Planning** — definition of the architecture, project structure, and technical decisions. ( `/speckit.plan` )
4. **Research** — investigation of APIs, protocols, integrations, and technical alternatives. ( `/speckit.plan` )
5. **Data Model & Contracts** — definition of the domain entities and required contracts. ( `/speckit.plan` )
6. **Task Breakdown** — decomposition of the plan into small, incremental tasks. ( `/speckit.tasks` )
7. **Implementation** — implementation of one task at a time using OpenCode. ( `/speckit.implement` )
8. **Validation & Review** — execution of tests, static analysis, and implementation review. ( `/speckit.analyze` )
9. **Commit** — versioning of each completed task. ( `git commit` )

### 🛠️ Tools Used

- **GitHub Spec Kit** — specification and planning driven by SDD.
- **OpenCode** — AI agent used during implementation and code review.
- **AI Models** — used as development agents within OpenCode.
- **Git/GitHub** — version control and code management.

### 👨‍💻 Human-in-the-loop

AI-assisted implementation does not replace engineering decisions.

The workflow keeps human participation in key moments:

- Definition of the problem and requirements.
- Definition of architectural principles.
- Selection and review of technical decisions.
- Review of artifacts generated by Spec Kit.
- Validation of implementations produced by AI.
- Investigation and correction of issues.
- Final review before commits.

The goal is to use AI to accelerate execution and reduce repetitive work while keeping engineering decisions, validation, and technical responsibility under human supervision.

### 📚 Specification Artifacts

The artifacts used during development are versioned in the project itself, allowing tracking not only the code produced but also the decisions and specifications that guided its implementation.

```text
constitution.md
      ↓
spec.md
      ↓
plan.md
      ↓
research.md
      ↓
data-model.md
      ↓
contracts/
      ↓
tasks.md
      ↓
implementation
```

---

## 📄 License

This project is licensed under the MIT License.
