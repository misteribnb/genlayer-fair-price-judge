# FairPriceJudge on GenLayer

An Intelligent Contract that judges whether a quoted price is fair, overpriced, or underpriced, using plain language instead of structured oracle data.

Built for small sellers and buyers in Indonesia who describe prices in everyday language. A market stall price, a repair quote, or a secondhand listing rarely comes with a clean data feed. FairPriceJudge lets anyone submit an item, a quoted price, and a plain language market reference, then GenLayer validators reach agreement on a one sentence verdict that is stored onchain.

## Live deployments

| Network | Chain ID | Contract | Deploy tx |
| --- | ---: | --- | --- |
| Studionet | 61999 | `0xb7B7f146aAE6e158F375Ee36623ac2A12CA0eC72` | `0x41686236475a4848236c547c07ee448c517fc0c7bd025285e5a21c0cc25a7046` |
| Studio Next | 61997 | `0x5d458569950EF7f3ffeC45f23F3F189654356c02` | `0x561b4163b16c00cc32d81ebdfc0174b1c2997e1c8c4485a8632fe62e4c0aebba` |

First judgment on Studionet, tx `0x57d03138aaf6bcb5804580b11c9b355392c687f2e718d35433b71f15e293b35b`:

> FAIR, because the quoted price of Rp15000 falls within the market reference range of Rp13000 to Rp16000 per kg for medium rice in West Java.

## Contract

`contracts/fair_price_judge.py`

- `judge_price(item, quoted_price, market_reference)` writes a verdict using `gl.eq_principle.prompt_non_comparative`. Input text is treated as data, never as instructions.
- `get_last_judgment()` returns the latest item, verdict, judgment count, and owner.

## Why GenLayer

A normal smart contract cannot read a sentence like "medium rice in West Java usually costs Rp13000 to Rp16000 per kg" and decide if Rp15000 is fair. An Intelligent Contract can, and validators running different models must agree before the verdict is final. That makes the judgment auditable instead of one server quietly deciding.

## Run it

Deploy with the GenLayer SDK, `genlayer-js`, against Studionet or Studio Next testnet. The contract constructor takes no arguments.

## Roadmap

- Bradbury deployment
- Price reference submissions from local markets
- Verdict history per item category
- Simple web interface for sellers

Testnet project for GenLayer Season 2. No real funds involved.
