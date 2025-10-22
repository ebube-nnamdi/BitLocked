# BitLocked Protocol – Smart Contract Documentation

## Overview

**BitLocked** is a Bitcoin-collateralized lending protocol built on the [Stacks](https://www.stacks.co/) Layer 2 blockchain. The protocol enables users to **lock BTC as collateral**, **mint stablecoin loans**, and **retain full upside exposure** to Bitcoin — all without the need to sell their BTC. The system is designed with **trustless security guarantees**, anchoring all critical state transitions to Bitcoin's base layer.

---

## Table of Contents

* [System Overview](#system-overview)
* [Architecture](#architecture)

  * [Contract Architecture](#contract-architecture)
  * [Data Model](#data-model)
* [Core Features](#core-features)
* [Error Handling](#error-handling)
* [Security Considerations](#security-considerations)

---

## System Overview

BitLocked aims to unlock the productive potential of idle Bitcoin holdings by transforming them into **on-chain capital** within a secure and decentralized environment. The protocol supports:

* **Trustless BTC Collateralization**
* **Overcollateralized Stablecoin Loans**
* **Algorithmic Risk Management (LTV enforcement, Liquidations)**
* **Bitcoin Settlement via Stacks Layer 2**
* **Oracle-driven Price Feeds**

All critical events such as loan issuance, repayments, and liquidations are governed by deterministic logic on-chain, and all user positions are individually tracked for safety and transparency.

---

## Architecture

### Contract Architecture

The core logic is encapsulated in a **single Clarity smart contract**, with modular separation between:

* **Administrative Controls**
* **User-facing Protocol Functions**
* **Risk Management & Liquidation Logic**
* **Collateral & Price Feed Management**
* **Read-Only & Helper Functions**

Each functional domain is implemented with data integrity, validation layers, and clearly defined error codes.

---

### Data Model

#### 1. **Global State**

| Variable                   | Type   | Description                                |
| -------------------------- | ------ | ------------------------------------------ |
| `platform-initialized`     | `bool` | Tracks if the protocol is active           |
| `minimum-collateral-ratio` | `uint` | LTV requirement (e.g., 150%)               |
| `liquidation-threshold`    | `uint` | LTV threshold for liquidation (e.g., 120%) |
| `total-btc-locked`         | `uint` | Global BTC collateral count                |
| `total-loans-issued`       | `uint` | Monotonic counter of total loan IDs issued |

#### 2. **Loan Registry**

```clarity
(map loans
  { loan-id: uint }
  {
    borrower: principal,
    collateral-amount: uint,
    loan-amount: uint,
    interest-rate: uint,
    start-height: uint,
    last-interest-calc: uint,
    status: (string-ascii 20)
  }
)
```

#### 3. **User Loans Index**

```clarity
(map user-loans
  { user: principal }
  { active-loans: (list 10 uint) }
)
```

#### 4. **Price Oracle**

```clarity
(map collateral-prices
  { asset: (string-ascii 3) }
  { price: uint }
)
```

---

## Core Features

### ✅ Platform Initialization

```clarity
(initialize-platform)
```

One-time setup by the contract owner to enable the protocol.

---

### 💰 Collateral Deposit

```clarity
(deposit-collateral amount)
```

Locks BTC into the system, tracked globally. Actual BTC transfer should be handled off-chain and verified via auxiliary mechanisms (e.g., BTC -> sBTC bridging protocols).

---

### 🧾 Loan Request

```clarity
(request-loan collateral loan-amount)
```

* Verifies price feed for BTC
* Enforces minimum collateral ratio
* Creates a loan record and indexes it under the user

---

### 💸 Loan Repayment

```clarity
(repay-loan loan-id amount)
```

* Calculates accrued interest since last payment
* Requires full repayment (principal + interest)
* Updates loan status and unlocks user collateral

---

### ⚠️ Liquidation Logic

```clarity
(check-liquidation loan-id)
```

* Fetches current price of BTC
* Recomputes collateral ratio
* Triggers `liquidate-position` if ratio is below threshold

```clarity
(liquidate-position loan-id)
```

* Updates loan status to `"liquidated"`
* Removes borrower’s loan from their index
* (Note: Actual collateral seizure is off-chain / future implementation)

---

### 📈 Oracle Management

```clarity
(update-price-feed asset new-price)
```

* Admin-only
* Feeds trusted asset prices (e.g., BTC in USD)

---

## Error Handling

All errors are managed via named constants. Examples include:

| Error Name                    | Code   | Condition                              |
| ----------------------------- | ------ | -------------------------------------- |
| `ERR-NOT-AUTHORIZED`          | `u100` | Non-admin attempting admin-only action |
| `ERR-INSUFFICIENT-COLLATERAL` | `u101` | LTV too low on loan request            |
| `ERR-LOAN-NOT-FOUND`          | `u107` | Invalid loan ID                        |
| `ERR-INVALID-PRICE`           | `u110` | Oracle feed contains invalid data      |
| `ERR-NOT-INITIALIZED`         | `u105` | Protocol not initialized yet           |

---

## Security Considerations

* **No Native BTC Custody**: Actual BTC locking must be enforced externally (e.g., via sBTC, BTC<>Stacks bridge, or multisig custodians).
* **Oracle Trust Assumptions**: The contract assumes accurate and timely price feeds provided by an authorized entity.
* **Immutable Loan Rules**: Once loans are issued, terms are immutable — reducing attack surface and enforcing predictability.
* **Rate Control**: Interest rates and collateral ratios are upgradable by the admin but require on-chain transactions and full transparency.

---

## Future Improvements

* **Integration with BTC Pegging Mechanism** (e.g., sBTC or BTC Light Clients)
* **Automated Liquidators / Bounty-based Liquidation Agents**
* **Multi-Asset Collateral Support**
* **Stablecoin Mint/Burn Mechanics**
* **Cross-Chain BTC Proof Verification**

---

## Summary

BitLocked is a foundational DeFi primitive for unlocking BTC capital without sacrificing price exposure or sovereignty. By combining Bitcoin's security model with Stacks' smart contract capabilities, the protocol offers a bridge between store-of-value and on-chain utility.
