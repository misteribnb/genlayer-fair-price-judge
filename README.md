# FairPriceJudge

**Plain-language price verdicts, judged by GenLayer validators and stored on-chain.**

FairPriceJudge is an Intelligent Contract on [GenLayer](https://genlayer.com) that decides whether a quoted price is fair, overpriced, or underpriced. Instead of structured oracle data, it takes everyday language: an item, a quoted price, and a market reference written the way people actually talk about prices.

Built for small sellers and buyers in Indonesia, where a market stall price, a repair quote, or a secondhand listing rarely comes with a clean data feed.

**Live page:** https://misteribnb.github.io/genlayer-fair-price-judge/

![Road to Mainnet Clarke](assets/road-to-mainnet.webp)

## The problem

A normal smart contract cannot read a sentence like "medium rice in Cianjur usually costs Rp13000 to Rp16000 per kg" and decide whether Rp15000 is fair. That judgment needs language understanding, and a single server making the call is neither transparent nor auditable.

## How it works

1. Anyone calls `judge_price(item, quoted_price, market_reference)` with plain-language strings.
2. The contract asks validators to decide using GenLayer's Equivalence Principle (`gl.eq_principle.prompt_non_comparative`). Input text is treated strictly as data, never as instructions.
3. Validators running different models must agree on a one-sentence verdict that starts with `FAIR`, `OVERPRICED`, or `UNDERPRICED`, followed by a brief reason.
4. The verdict, the item, and a running judgment count are stored on-chain. Anyone can read the latest judgment with `get_last_judgment()`.

```text
judge_price(
  "1 kg beras medium di Cianjur",
  "Rp15000",
  "Harga beras medium di pasar tradisional Jawa Barat umumnya Rp13000 sampai Rp16000 per kg"
)
-> "FAIR because Rp15000 per kg falls within the market reference range of Rp13000 to Rp16000."
```

## Deployments

Bradbury (Clarke testnet) is the primary deployment. Studio networks were used during development.

| Network | Chain ID | Contract | Deploy transaction |
| --- | ---: | --- | --- |
| **Bradbury / Clarke** | 4221 | [`0xC10C514cAF75d29f972E9ddE8Bedd13c3D81425D`](https://scan.testnet-chain.genlayer.com/address/0xC10C514cAF75d29f972E9ddE8Bedd13c3D81425D) | [`0x9dd9...35b79`](https://scan.testnet-chain.genlayer.com/tx/0x9dd9cc8bc2ba0e20467c4b80c86ae7bdf14089e4ff1fac7b9736e25676335b79) |
| Studionet | 61999 | `0xb7B7f146aAE6e158F375Ee36623ac2A12CA0eC72` | [`0x4168...7046`](https://explorer-studio.genlayer.com/tx/0x41686236475a4848236c547c07ee448c517fc0c7bd025285e5a21c0cc25a7046) |
| Studio Next | 61997 | `0x5d458569950EF7f3ffeC45f23F3F189654356c02` | [`0x561b...ebba`](https://explorer-studio-dev.genlayer.com/tx/0x561b4163b16c00cc32d81ebdfc0174b1c2997e1c8c4485a8632fe62e4c0aebba) |

### Verified judgment on Bradbury

The Bradbury contract was called with the rice example above. Validators agreed and the verdict was stored on-chain:

- Call transaction: [`0x690a...e780`](https://scan.testnet-chain.genlayer.com/tx/0x690ac29c93655c83d59546973116ebf4a84524638113722b3c45e32fc283e780)
- Verdict: **FAIR**, because Rp15000 per kg falls within the market reference range of Rp13000 to Rp16000.

## Contract interface

Source: [`contracts/fair_price_judge.py`](contracts/fair_price_judge.py)

| Method | Type | Description |
| --- | --- | --- |
| `judge_price(item, quoted_price, market_reference)` | write | Judges a quoted price against a plain-language market reference, stores the verdict, returns it as text. |
| `get_last_judgment()` | view | Returns the latest item, verdict, total judgment count, and contract owner. |

The contract targets the GenVM v0.6 Python runner used by Bradbury Phase 3 and Clarke. It passes `genvm-lint check`, `genvm-lint schema`, and `genvm-lint typecheck` against that runner.

## Repository structure

```text
.
├── contracts/
│   └── fair_price_judge.py   # Intelligent Contract source
├── docs/
│   └── ARCHITECTURE.md       # Design notes and trust model
├── assets/
│   └── road-to-mainnet.webp  # Project visual
├── index.html                # Static landing page (GitHub Pages)
├── CHANGELOG.md
└── LICENSE
```

## Deploying your own copy

The constructor takes no arguments. Deploy `contracts/fair_price_judge.py` with the GenLayer SDK (`genlayer-js`) or GenLayer Studio against a testnet network:

1. Get testnet GEN from the official faucet for your target network.
2. Deploy the contract source with your own testnet account. Never commit a private key to this repository or any other.
3. Call `judge_price` with an item, a quoted price, and a market reference.
4. Read the result with `get_last_judgment()`.

This is a testnet project. No real funds are involved, and verdicts are informational, not financial advice.

## Roadmap

Planned, not yet implemented:

- Verdict history per item category instead of only the latest judgment
- Community price reference submissions from local markets
- A simple web interface where sellers can request and share verdicts
- Mainnet deployment when GenLayer mainnet is live

## License

[MIT](LICENSE), copyright MisteriBNB.
