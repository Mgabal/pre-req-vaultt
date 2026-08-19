# Turbin3 Builders Cohort — Prerequisite Challenge

My submission for the Turbin3 Builders Cohort prerequisite challenge.

**GitHub:** [Mgabal](https://github.com/Mgabal)

## Overview

This challenge focused on understanding and extending an unfamiliar Anchor-based Solana Vault program.

The main objective was to:

- Understand the existing Vault program and its instructions.
- Understand the accounts and state involved.
- Extend the `withdraw` instruction with a Cross-Program Invocation (CPI).
- Call the Registration Program from the Vault Program during withdrawal.
- Deploy the modified Vault program to Solana Devnet.
- Verify the program through tests.
- Create an architecture diagram explaining the system.
- Explain the architecture and flow in a short video.

## Tasks Completed

### Task 1 — Understand the Vault Program

The Vault program provides four main instructions:

- `initialize()` — initializes the Vault state.
- `deposit(amount)` — deposits funds into the Vault.
- `withdraw(amount)` — withdraws funds from the Vault.
- `close()` — closes the Vault account.

The Vault state is stored in Solana accounts, while the program contains the logic that operates on those accounts.

### Task 2 — Extend the Vault with CPI

The `withdraw` instruction was extended to perform a Cross-Program Invocation (CPI) to the Registration Program.

The flow is:

```text
User
  |
  | withdraw()
  v
Vault Program
  |
  | CPI: initialize()
  v
Registration Program
  |
  | records GitHub username
  v
Registration Account

The important part is that the Vault Program performs the CPI itself rather than the client directly calling the Registration Program.

The GitHub username registered for this submission is:

Mgabal

The modified program was deployed to Solana Devnet and the tests were successfully run.

Task 3 — Architecture Diagram

The architecture diagram shows:

User / Wallet
Vault Program
Vault State
Registration Program
Registration Account
System Program
The withdrawal and CPI flow

View the Architecture Diagram

Task 4 — Architecture Video

A short video explaining the architecture and the overall program flow:

Watch the Architecture Walkthrough on YouTube

Key Takeaway

The main concept demonstrated by this challenge is how one Solana program can interact with another program through a Cross-Program Invocation.

In this implementation, the user interacts with the Vault Program. During withdraw, the Vault performs a CPI to the Registration Program, which then records the user's GitHub username.

User
  |
  v
Vault Program
  |
  | withdraw()
  |    |
  |    └── CPI
  |          |
  |          v
  |    Registration Program
  |          |
  |          v
  |    Registration Account
  |
  v
Vault State
Environment
Rust
Solana CLI
Anchor
TypeScript
LiteSVM
Solana Devnet
Program

Program ID:

Cf8fiYibaAkPDzYxj6EMJ2sP51ftorT5Xeab5HT9RL4U
Verification

The modified program was deployed to Devnet and the test suite completed successfully.# pre-req-vaultt
