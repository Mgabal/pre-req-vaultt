# Turbin3 Builders Cohort — Prerequisite Challenge

Submission for the **Turbin3 Q3 2026 Builders Cohort** prerequisite challenge.

**Author:** [Mgabal](https://github.com/Mgabal) · **Program ID:** `Cf8fiYibaAkPDzYxj6EMJ2sP51ftorT5Xeab5HT9RL4U` · **Network:** Solana Devnet

---

## Overview

This challenge focused on understanding and extending an unfamiliar Anchor-based Solana Vault program. The core objective was to extend the `withdraw` instruction with a Cross-Program Invocation (CPI) to a Registration Program — demonstrating how Solana programs communicate with each other on-chain.

---

## Deliverables

| Deliverable | Link |
|-------------|------|
| Architecture Diagram | [View on Google Drive](https://drive.google.com/file/d/1tJWKnvLMuDwt8BZCymk0VUPJV9kl_s7d/view?usp=sharing) |
| Architecture Walkthrough Video | [Watch on YouTube](https://youtu.be/KmvKYdAw3os) |
| Modified Vault Program | This repository |

---

## Tasks

### Task 1 — Understand the Vault Program

The Vault program exposes four instructions:

| Instruction | Description |
|-------------|-------------|
| `initialize()` | Creates the user's VaultState PDA and stores bump seeds |
| `deposit(amount)` | Transfers SOL from the user into the Vault PDA via CPI to System Program |
| `withdraw(amount)` | Transfers SOL from the Vault PDA back to the user, then registers the user via CPI |
| `close()` | Closes the Vault and VaultState accounts, returning lamports to the user |

**Key accounts:**

```
User Wallet
    │
    │  seeds: ["state", user]
    ▼
VaultState PDA  ──── stores vault_bump, state_bump
    │
    │  seeds: ["vault", vault_state]
    ▼
Vault PDA  ──── holds SOL
```

Programs on Solana are stateless — all state lives in accounts passed into each instruction. The Vault program contains the logic; the VaultState and Vault PDAs contain the data and funds.

---

### Task 2 — Extend the Vault with CPI

The `withdraw` instruction was extended to perform a Cross-Program Invocation (CPI) to the Registration Program after transferring SOL back to the user.

**Extended withdrawal flow:**

```
User
  │
  │  withdraw(amount)
  ▼
Vault Program
  │
  ├──────────────────────────────────────────┐
  │                                          │
  │  CPI → System Program                   │  CPI → Registration Program
  │  transfer SOL: Vault PDA → User         │  initialize(github_username)
  │                                          │
  ▼                                          ▼
User receives SOL               Registration Account (PDA)
                                    │
                                    └── records: "Mgabal"
```

**The critical implementation detail:**

The Vault PDA has no private key, so the program authorizes the SOL transfer using PDA signer seeds:

```rust
let seeds = &[
    b"vault",
    self.vault_state.to_account_info().key.as_ref(),
    &[self.vault_state.vault_bump],
];
let signer_seeds = &[&seeds[..]];
```

The `application_account` PDA is derived using the Registration Program's ID — not the Vault Program's ID:

```rust
#[account(
    mut,
    seeds = [b"prereqs", user.key().as_ref()],
    seeds::program = application_program.key(),
    bump,
)]
pub application_account: UncheckedAccount<'info>,
```

**GitHub username registered:** `Mgabal`

The modified program was deployed to Solana Devnet and the full test suite completed successfully.

---

### Task 3 — Architecture Diagram

The architecture diagram illustrates the accounts, instructions, program boundaries, and CPI flow.

[View Architecture Diagram](https://drive.google.com/file/d/1tJWKnvLMuDwt8BZCymk0VUPJV9kl_s7d/view?usp=sharing)

---

### Task 4 — Architecture Video

A 3-minute walkthrough explaining the program architecture and CPI flow.

[Watch on YouTube](https://youtu.be/KmvKYdAw3os)

---

## Key Concept

The central idea demonstrated by this challenge is **Cross-Program Invocation (CPI)** — how one Solana program calls an instruction in another program from within its own execution.

In this implementation:
- The user interacts only with the Vault Program
- The Vault Program internally calls the Registration Program during `withdraw`
- The Registration Program records the GitHub username on-chain
- The client never calls the Registration Program directly

This pattern is fundamental to composability in the Solana ecosystem.

---

## Environment

- Rust
- Solana CLI
- Anchor Framework
- TypeScript
- LiteSVM
- Solana Devnet

---

## Verification

Program deployed to Devnet and verified:

```
Program ID: Cf8fiYibaAkPDzYxj6EMJ2sP51ftorT5Xeab5HT9RL4U
Network:    Solana Devnet
```
