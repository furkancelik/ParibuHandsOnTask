# Paribu Hub Solidity Practicum — Hands-on Tasks

**English** · [Türkçe](README.tr.md)

Solidity files for the hands-on tasks of the Patika.dev × Paribu Hub Smart Contract & Solidity Practicum: Counter, EtherStore, ToDoList, CrowdFund.

> **Status:** Archived. Bootcamp assignment from 2023, kept for reference; no longer maintained.

I committed these on 14 January 2023 for the Patika.dev × Paribu Hub practicum. Only `Counter` is new here: `ToDoList` and `CrowdFund` are the same files I had written a few months earlier for the [Akbank Web3 Practicum](https://github.com/furkancelik/AkbankWeb3PracticumHandsOnTask), and `EtherStore/EtherStore.sol` actually contains a `FeeCollector` contract, not an EtherStore. There is no build setup, deployment or test in the repo.

## Contracts

- `Counter/Counter.sol` — `inc`, `dec` and `get` on a public counter.
- `EtherStore/EtherStore.sol` — contract `FeeCollector`: receives ETH and keeps a balance counter; only the owner can withdraw.
- `ToDoList/TodoList.sol` — one list shared by everyone: `create`, `updateText`, `get`, `toggleCompleted`.
- `CrowdFund/CrowdFund.sol` + `IERC20.sol` — ERC-20 crowdfunding with a minimal test token; the same as the Akbank version, including its broken `claim` (it pays the creator only their own pledge; there is no `refund`).

## Running locally

Open a file in [Remix](https://remix.ethereum.org), pick a 0.8.x compiler and compile. `CrowdFund.sol`, `IERC20.sol` and `EtherStore.sol` have lines broken in the middle (a string literal or a comment continues on the next line), so they won't compile until those lines are joined.

## Related projects

- [AkbankWeb3PracticumHandsOnTask](https://github.com/furkancelik/AkbankWeb3PracticumHandsOnTask) — Akbank Web3 Practicum tasks (2022), where TodoList and CrowdFund come from
