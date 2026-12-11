# Architecture

FairPriceJudge is a single Intelligent Contract. There is no backend server, no database, and no off-chain oracle. The contract itself is the product.

## Components

| Component | Role |
| --- | --- |
| `contracts/fair_price_judge.py` | The Intelligent Contract. Holds state and performs judgment. |
| GenLayer validators | Independently evaluate each price judgment and reach consensus through the Equivalence Principle. |
| `index.html` | Static landing page served by GitHub Pages. Read-only, holds no keys. |

## State

The contract stores four fields:

- `owner`: address that deployed the contract
- `last_item`: item from the most recent judgment
- `last_verdict`: one-sentence verdict from the most recent judgment
- `judgments`: total number of judgments made

Only the latest judgment is kept. A per-category history is on the roadmap and would be a breaking storage change, so it will ship as a new deployment rather than an in-place upgrade.

## Judgment flow

1. A caller submits `item`, `quoted_price`, and `market_reference` as plain-language strings.
2. The contract formats them into a single input block and calls `gl.eq_principle.prompt_non_comparative` with a task and acceptance criteria.
3. The task requires the answer to start with exactly one of `FAIR`, `OVERPRICED`, or `UNDERPRICED`, followed by a brief reason, in at most one sentence.
4. Validators evaluate independently. The verdict is accepted only when the Equivalence Principle criteria are satisfied across validators.
5. State is updated and the verdict text is returned to the caller.

## Trust model

- **No single decision maker.** A verdict exists on-chain only after validator consensus, so no one server can quietly change an outcome.
- **Prompt injection resistance.** The task instructs validators to treat all input text as data, never as instructions. A malicious item description cannot redefine the task.
- **Bounded output.** The criteria constrain format and length, which keeps verdicts comparable and prevents free-form validator responses from entering state.
- **Reference quality is the caller's responsibility.** The contract judges a price against the reference it is given. It does not verify that the reference itself is true. Community-sourced references are planned, and until then verdicts should be read as "fair relative to this reference", not as absolute market truth.

## Network notes

The contract targets the GenVM v0.6 Python runner (`py-genlayer:kzybg95x...`) used by Bradbury Phase 3 and Clarke. An earlier runner version deployed fine on Studio networks but failed deterministically on Bradbury, which is why the runner header and the v0.6 import idiom (`import genlayer as gl`, `gl.contract.Contract`) matter. The same source file is used across Bradbury, Studionet, and Studio Next.

Deployments and transaction links are listed in the [README](../README.md#deployments).
