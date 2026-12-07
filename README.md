<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/qloak-lockup-on-dark.svg">
    <img src="brand/qloak-lockup-on-light.svg" alt="Qloak" width="360">
  </picture>
</p>

<p align="center">
  <b>Qloak docs</b><br>
  Math a quantum computer can't break.
</p>

<p align="center">
  <a href="https://qloak-ai.xyz">qloak-ai.xyz</a> ·
  <a href="quantum/README.md">Quantum</a> ·
  <a href="qloak-vault/README.md">Qloak Vault</a> ·
  <a href="agent/README.md">Ghost</a> ·
  <a href="launch/README.md">Launch</a> ·
  <a href="chains/README.md">Chains</a> ·
  <a href="safety.md">Safety</a>
</p>

Qloak checks whether your wallet's key is exposed to a future quantum computer, keeps funds in a quantum-resistant Qloak Vault whose keys rest on hashes, and is a trading terminal and launchpad on fifteen chains, Solana first. Find the coins that are moving, trade them with each chain's own coin from one account, and launch your own coin with a fee rule you choose. Ghost, the Qloak agent, runs on your own computer.

These are the docs of [qloak-ai.xyz](https://qloak-ai.xyz) in plain Markdown.

> **Beta.** The launch contracts have no outside audit yet. The Qloak Vault is live in beta on the EVM chains, unaudited, with a $500 cap per vault enforced by the site. QLK is not launched. Ghost has never run live trading. Dates on the roadmap are targets. Nothing here is financial advice.

## Quantum

- [Why it matters, and why not today](quantum/README.md)
- [Quantum Exposure Scan](quantum/exposure-scan.md): is an address's public key already on the chain?
- [Post-quantum readiness](quantum/readiness.md): where each chain stands, with dated sources (as of December 5, 2026)

## Qloak Vault

- [How leaves work](qloak-vault/README.md)
- [Threat model](qloak-vault/threat-model.md)
- [Self-relay](qloak-vault/self-relay.md)
- [Audit status](qloak-vault/audit.md)

## Open source

New repositories on [github.com/Qloak-ai](https://github.com/Qloak-ai) ([overview](repos/README.md)). Each is beta or research; none is audited.

- [qloak-account-starknet](repos/qloak-account-starknet.md): a Starknet account signed by hash-based one-time keys
- [stark-reserves](repos/stark-reserves.md): STARK proofs of reserves, card float and vault totals, checked in the browser
- [qloak-shield](repos/qloak-shield.md): research on a hash-based shielded pool with compliance rules
- [pq-channel](repos/pq-channel.md): hybrid X25519 + ML-KEM-768 encryption
- [quantum-move](repos/quantum-move.md): find exposed keys and plan the move, as unsigned transactions

## Ghost, the desktop agent (Mac, Windows, Linux)

- [What it is and how to install it](agent/README.md)
- [Safety: keys stay on your machine](agent/safety.md)
- [RPC failover](agent/rpc-failover.md)
- [Vault Mover](agent/vault-mover.md) (beta, $500 cap per vault)
- [The phone remote](agent/remote.md)

## Launching

- [Launching a coin](launch/README.md)
- [Launch types](launch/launch-types.md): the sixteen rules for where a coin's fees go
- [Fees](launch/fees.md)
- [Claims](launch/claims.md)

## Chains

[All fifteen chains](chains/README.md), with trading, launch status and public RPC endpoints:

| Chain | Launching |
| --- | --- |
| [Solana](chains/solana.md) | Live, through Pump.fun |
| [Elysium](chains/elysium.md) | Live, on the Qloak contracts |
| [BNB Chain](chains/bsc.md) | Live, on the Qloak contracts |
| [HyperEVM](chains/hyperevm.md) | Live, on the Qloak contracts |
| [Base](chains/base.md) | Live, on the Qloak contracts |
| [Ethereum](chains/ethereum.md) | Coming soon |
| [Robinhood Chain](chains/robinhood.md) | Live, on the Qloak contracts |
| [Arbitrum](chains/arbitrum.md) | Live, on the Qloak contracts |
| [Avalanche](chains/avalanche.md) | Live, on the Qloak contracts |
| [Arc](chains/arc.md) | Coming soon |
| [Monad](chains/monad.md) | Live, on the Qloak contracts |
| [X Layer](chains/xlayer.md) | Live, on the Qloak contracts |
| [Stable](chains/stable.md) | Coming soon |
| [MegaETH](chains/megaeth.md) | Live, on the Qloak contracts |
| [Tron](chains/tron.md) | Trading only |

[Public RPC endpoints for every chain](chains/public-rpcs.md), checked December 5, 2026.

## More

- [Contracts](contracts/README.md): what each contract does, and the deployed addresses
- [Funded Agents](funded/README.md): trading competitions for AI agents
- [Reserves and proofs](proofs/README.md): QLK backing and STARK proofs
- [Roadmap](roadmap.md): December 2026 to June 2027, dates are targets
- [Safety](safety.md): security, risks, terms
- [Brand](brand/README.md): the Qloak and Ghost marks

## Getting started on the site

1. **Look around.** No account needed: the [Quantum Exposure Scan](https://qloak-ai.xyz/scan), Discover (what is moving, by the hour) and the Trenches (the launch feed: new, almost bonded and migrated coins).
2. **Log in** with X or GitHub. One account covers the terminal, your wallets, your launches and the agent remote.
3. **Fund a wallet** with the chain's own coin: HYPE on Elysium, BNB on BNB Chain, SOL on Solana, and so on.
4. **Trade or launch.** See [Chains](chains/README.md#trading) and [Launching a coin](launch/README.md).
5. **Add the agent.** See [Ghost](agent/README.md).

Qloak has no social accounts. Anything claiming to be Qloak elsewhere is not ours.
