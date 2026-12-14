# Sign in with a wallet

Next to X and GitHub, you can sign in to [qloak-ai.xyz](https://qloak-ai.xyz) with a wallet you already use: from
any EVM chain Qloak runs, or from Solana. You sign one message; nothing moves.

## Connecting

1. Press **Log in**, then **Connect wallet**, and pick the chain your wallet is on.
2. Pick your wallet. Wallets in this browser come first, then the best-known ones for that chain; **All wallets**
   lists and searches every wallet that supports it.
3. A browser wallet asks to connect right away. Any other wallet connects over WalletConnect: on a computer, scan the
   QR code with the wallet app on your phone; on a phone, the wallet app opens.
4. Sign the message. You are in.

## What you sign

A short text message. Signing proves the address is yours. It is not a transaction: it costs nothing, approves
nothing and moves nothing. The message names the site, your address, a one-time code and a five-minute expiry, so it
cannot be reused anywhere else or later:

```text
qloak-ai.xyz wants you to sign in with your Ethereum account:
0x1234…abcd

Sign in to Qloak. This signature costs nothing and moves nothing.

URI: https://qloak-ai.xyz
Version: 1
Chain ID: 56
Nonce: a one-time code
Issued At: the time you pressed
Expiration Time: five minutes later
```

EVM wallets sign it in the standard Sign-In with Ethereum format; Solana wallets sign the same text for a Solana
account. Smart-contract wallets work too.

## Your account

- **One account per address.** An EVM address is the same account on every EVM chain. A Solana address is an
  account of its own.
- **Separate from X and GitHub.** Signing in with a wallet and signing in with X reach different accounts.
- **Everything else is the same.** Trading wallets on every chain, Portfolio, launches, Funded Agents and pairing
  the agent work as for any account.
- **Staying signed in.** A wallet sign-in lasts 7 days and renews while you use the site, for up to 30 days; then
  you sign a new message. Log out ends it on the server at once.

## Your wallet and your trading wallets

The wallet you sign in with stays yours: Qloak never asks it for a transaction and never holds its key. The trading
wallets your account gets on the site are a different thing: like every account's, they are custodial, and you can
export any of their keys.

> Only the signing address is checked. Losing access to that wallet means losing this way in, so export your trading
> wallets' keys if they hold anything you would miss.
