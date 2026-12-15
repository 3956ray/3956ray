# Hi, I'm Ray (睿)

I'm a smart contract engineer working on Ethereum credentials and zero-knowledge proofs. Previously at **Orderly Network**, I worked on EVM contracts and cross-chain integrations with Solana and Sui.

## Open source · Evolving SBT

I co-authored [**ERC-8498 — Namespaced State Transitions for SBTs**](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8498.md) (Draft). The proposal lets multiple issuers update independent parts of a soulbound token. For example, a project can correct a contribution record without changing a university's record on the same credential.

I'm building a [**private admission prototype**](https://github.com/3956ray/evolving-sbt/tree/feat/v0.3-local-presentation) on top of that interface. Can someone prove they qualify for an event without telling the gate which contributions they used?

The holder generates a Groth16 proof locally. The Solidity verifier checks eligibility without taking the holder's address, token ID, or selected contributions as public inputs. The original issuance history remains public.

The [local Anvil demo](https://github.com/3956ray/evolving-sbt/blob/feat/v0.3-local-presentation/demo/v03/private-admission.md) tests two cases I care about:

- **Two gates, one pass.** Both gates submit valid proofs in the same block. Only one admission succeeds.
- **Revocation after proof generation.** An issuer withdraws a required contribution before check-in. The contract rejects the stale proof.

[Reference implementation](https://github.com/XiaoHai67890/evolving-sbt) · [ERC discussion](https://ethereum-magicians.org/t/erc-8498-namespaced-state-transitions-for-sbts/30361)

## Other selected work

- [**MealForward · 留膳**](https://github.com/3956ray/MealForward) — Prepaid meal vouchers, escrow and merchant settlement on Monad testnet. In development.
- [**VC-DVN**](https://github.com/3956ray/VC-DVN) — My MSc research prototype for compressing LayerZero V2 verification state on Solana.
- [**Solana AMM**](https://github.com/3956ray/solana-amm) — A constant-product market maker with liquidity management and a time-weighted price oracle.
- [**ButtonPost**](https://github.com/3956ray/ButtonPost) — A [publishing tool](https://buttonpost.app) that lets you retry failed posts independently across platforms.

## Background

MSc in Computer Science, South China University of Technology (2026). My research focused on cryptography and blockchain.

I also build tools for [research](https://github.com/3956ray/Leader), [product planning](https://github.com/3956ray/ProductManager) and [implementation](https://github.com/3956ray/Developer) with AI agents. For contract work, I use executable tests and transaction receipts to check their output.

## Toolkit

<p align="left">  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/solidity/solidity-original.svg" alt="solidity" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original.svg" alt="go" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/rust/rust-plain.svg" alt="rust" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="nodejs" width="40" height="40"/>  
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="postgresql" width="40" height="40"/>  
</p>

Solidity · Foundry · Circom · snarkjs · Rust · Anchor · Go · Python · TypeScript

**Open to remote, async-friendly engineering roles** in smart contracts, protocol design and cross-chain infrastructure.
