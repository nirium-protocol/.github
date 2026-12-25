## Nirium

Money moves because of a document that can change. Nirium records the version it moved on, signed by whoever declares it, so anyone can check which one it was. Live on Stellar mainnet. The same receipts, with the pre-sign policy and an optional post-quantum signature, also run on Solana, Avalanche, Base and Arbitrum, each tested with the team's own payments. Non-custodial: you sign every payment.

- **Audit Trail:** signed receipts for what the ledger can't show: what a payment was for, payments a policy refused, off-chain records, and which key stands behind them. Check any receipt at [nirium.xyz/verify](https://nirium.xyz/verify), no account needed.
- **x402 payments:** pay for APIs and charge for your own, with an optional policy that can refuse a payment before it is signed.
- **Reporting:** summaries and exports of the receipts you anchored.

| Repository | What it holds |
|---|---|
| [nirium](https://github.com/nirium-protocol/nirium) | TypeScript and Python packages, CLI, MCP server, examples and docs (Stellar) |
| [nirium-solana](https://github.com/nirium-protocol/nirium-solana) | x402, the pre-sign policy and payment-bound receipts on Solana |
| [nirium-avalanche](https://github.com/nirium-protocol/nirium-avalanche) | The same on Avalanche, plus ERC-8004 on Fuji |
| [nirium-base](https://github.com/nirium-protocol/nirium-base) | The same on Base |
| [nirium-arbitrum](https://github.com/nirium-protocol/nirium-arbitrum) | The same on Arbitrum |
| [nirium-thruput](https://github.com/nirium-protocol/nirium-thruput) | Receipts signed by the paying account's own key on Project Thruput's Futurenet |
| [nirium-core](https://github.com/nirium-protocol/nirium-core) | Soroban contracts and fuzz targets, with a public copy of the nirium.xyz web app |
| [nirium-pollar-adapter](https://github.com/nirium-protocol/nirium-pollar-adapter) | Adapter for wallets onboarded through Pollar |
| [erc-profiles](https://github.com/nirium-protocol/erc-profiles) | Optional profiles for draft ERCs, with test cases anyone can run |
| [status](https://github.com/nirium-protocol/status) | Uptime of the public endpoints |

Every network: [nirium.xyz/networks](https://nirium.xyz/networks). Evidence for every claim on Stellar, with links you can check yourself: [EVIDENCE.md](https://github.com/nirium-protocol/nirium/blob/main/EVIDENCE.md). Live counts: [nirium.xyz/proof](https://nirium.xyz/proof).
