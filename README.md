# 🟧 SatoshiVault Protocol

> **Unlock Bitcoin's dormant value through decentralized collateralized lending.**

SatoshiVault is a **Bitcoin-collateralized lending protocol** built on the **Stacks blockchain**, enabling BTC holders to **access on-chain liquidity without selling their Bitcoin**.
By leveraging overcollateralized smart contracts, users maintain full Bitcoin sovereignty while borrowing stable assets in a **secure, trust-minimized** manner.

---

## 🧭 System Overview

SatoshiVault bridges Bitcoin’s liquidity and the programmability of Stacks smart contracts.
It enables users to **deposit BTC as collateral**, **borrow stablecoins**, and **repay loans** — all governed by deterministic Clarity logic without intermediaries.

### Key Features

* ⚖️ **Overcollateralized Lending** — Borrow against BTC while maintaining ownership.
* 🧱 **Trustless Architecture** — Fully on-chain logic ensures transparent, predictable outcomes.
* 🔄 **Automated Liquidation** — Intelligent ratio monitoring to safeguard solvency.
* 💰 **Configurable Parameters** — Adjustable collateral and liquidation ratios for risk tuning.
* 📊 **Oracle-Integrated Price Feeds** — Real-time BTC valuation from trusted sources.

---

## 🧩 Contract Architecture

The SatoshiVault protocol is built around **modular Clarity components**, designed for transparency, security, and upgradability.

### Core Components

| Component                              | Description                                                                               |
| -------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Platform Variables**                 | Global parameters managing system initialization, risk thresholds, and protocol fees.     |
| **Loan Registry (`loans`)**            | Tracks all active and historical loans, including collateral, principal, and loan status. |
| **User Index (`user-loans`)**          | Maps each borrower to their list of active loan IDs.                                      |
| **Oracle Feeds (`collateral-prices`)** | Maintains validated BTC and STX price data for real-time collateralization checks.        |

---

### Administrative Functions

| Function                       | Description                                                |
| ------------------------------ | ---------------------------------------------------------- |
| `initialize-platform`          | One-time setup by contract owner to activate the protocol. |
| `update-collateral-ratio`      | Adjusts the minimum collateralization ratio for new loans. |
| `update-liquidation-threshold` | Sets the ratio at which loans are liquidated.              |
| `update-price-feed`            | Updates BTC/STX price feeds (oracle integration).          |

---

### Core Protocol Operations

| Function                         | Description                                                                       |
| -------------------------------- | --------------------------------------------------------------------------------- |
| `deposit-collateral`             | Records BTC collateral deposits into the system.                                  |
| `request-loan`                   | Opens a new overcollateralized loan position.                                     |
| `repay-loan`                     | Settles outstanding loan principal and accrued interest.                          |
| `check-liquidation` *(private)*  | Monitors collateral ratios and triggers liquidation when below threshold.         |
| `liquidate-position` *(private)* | Force-closes undercollateralized positions and releases collateral to cover debt. |

---

## 🏗️ Data Flow Overview

Below is a simplified view of how data and value move through the protocol:

```
   ┌────────────────────────┐
   │  User deposits BTC     │
   └──────────┬─────────────┘
              │
              ▼
     ┌────────────────────┐
     │ Record Collateral  │
     │   in loan registry │
     └─────────┬──────────┘
               │
               ▼
     ┌────────────────────┐
     │ Price Oracle Feed  │
     │ Validates BTC Value│
     └─────────┬──────────┘
               │
               ▼
     ┌────────────────────┐
     │   Request Loan     │
     │ Validate Collateral│
     └─────────┬──────────┘
               │
               ▼
     ┌────────────────────┐
     │  Loan Disbursed    │
     │  (Stablecoin)      │
     └─────────┬──────────┘
               │
               ▼
     ┌────────────────────┐
     │ Repay Loan or      │
     │ Auto-Liquidate     │
     └────────────────────┘
```

---

## 🧮 Core Parameters

| Parameter                  | Description                                       | Default |
| -------------------------- | ------------------------------------------------- | ------- |
| `minimum-collateral-ratio` | Minimum BTC value required per loan amount (in %) | 150%    |
| `liquidation-threshold`    | Ratio below which positions are liquidated        | 120%    |
| `platform-fee-rate`        | Protocol-level fee applied to interest            | 1%      |
| `interest-rate`            | Default loan interest (annualized, block-based)   | 5%      |

---

## ⚙️ Technical Notes

* **Language:** [Clarity](https://docs.stacks.co/write-smart-contracts/clarity-overview)
* **Platform:** [Stacks Blockchain](https://stacks.co) (secured by Bitcoin finality)
* **Design Principles:**

  * All state transitions are deterministic and verifiable on-chain.
  * Loan state changes are atomic — ensuring protocol safety.
  * Price feeds are externally updatable, supporting future oracle integrations.

---

## 🔐 Security Considerations

* **Owner-only Administrative Control** — Initialization and oracle updates restricted to `CONTRACT-OWNER`.
* **Collateral Safety** — Liquidation only occurs under verifiable, ratio-based conditions.
* **Loan Validation** — Each loan ID is strictly validated before state mutations.
* **Immutable Logic** — Once deployed, Clarity contracts are non-upgradable, ensuring predictable execution.

---

## 🧪 Example Usage

```clarity
;; Initialize platform (admin only)
(contract-call? .satoshi-vault initialize-platform)

;; Update BTC price feed
(contract-call? .satoshi-vault update-price-feed "BTC" u65000000000)

;; Deposit BTC collateral
(contract-call? .satoshi-vault deposit-collateral u100000)

;; Request a loan
(contract-call? .satoshi-vault request-loan u100000 u50000)

;; Repay a loan
(contract-call? .satoshi-vault repay-loan u1 u50500)
```

---

## 🧱 Future Extensions

* 🪙 Integration with **native BTC bridges** for actual on-chain Bitcoin deposits
* 🔮 Integration with **Decentralized Price Oracles** (e.g., Stacks Nakamoto Oracle, Chainlink)
* 🧾 Support for multiple collateral types beyond BTC
* 🧠 Dynamic interest rate models based on utilization

---

## 🧑‍💻 Developer Notes

* Ensure the **price feed** is initialized before loan operations.
* All values are denominated in **micro-units** (e.g., uSTX, uBTC) for precision.
* `CONTRACT-OWNER` is defined at deployment and used for all administrative actions.
