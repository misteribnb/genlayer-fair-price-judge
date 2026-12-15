# FairPriceJudge usage report, 2026-12-15

FairPriceJudge was accepted as a GenLayer Builder Project on 2026-12-15
(Portal submission 033419b2). This report documents real on-chain use of the
deployed contract after acceptance.

Contract (GenLayer Studionet, chain 61999):
`0xb7B7f146aAE6e158F375Ee36623ac2A12CA0eC72`
Explorer: https://explorer-studio.genlayer.com/address/0xb7B7f146aAE6e158F375Ee36623ac2A12CA0eC72

## Usage since acceptance

The contract judgment counter moved from 1 to 4. Three new price checks were
run against everyday market items, one per verdict class, and validators
reached consensus on each:

| Item | Quoted price | Market reference | Verdict | Transaction |
| --- | --- | --- | --- | --- |
| 1 kg telur ayam negeri di pasar tradisional | Rp29000 | Rp27000 to Rp31000 per kg | FAIR | 0x30878f3cf5d1337052f1a59c2926c7e5d1c3741a3e0a9fc7210ae01e6af6fee4 |
| 1 liter minyak goreng kemasan di warung | Rp28000 | Rp17000 to Rp20000 | OVERPRICED | 0xe0974623b0424a9b41160f35a6a33956e647e46ae1f5b69954addc803bdbdb2a |
| 1 kg cabai merah keriting di pasar | Rp35000 | Rp45000 to Rp65000 per kg | UNDERPRICED | 0x49498f97afb6964f174a53bdc7949468e5ea67ee35b0eea60db9edfd91138a66 |

Each transaction finished with return (`FINISHED_WITH_RETURN`) and the stored
verdict can be read back from the contract with `get_last_judgment`, which
also exposes the running judgment count.

## What this proves

- The deployed contract is live and callable, not a static demo.
- All three verdict classes (FAIR, OVERPRICED, UNDERPRICED) produce correct,
  reference-grounded one-sentence reasoning in plain language.
- Verdicts are stored on-chain and publicly readable, so a buyer or seller
  can point to a permanent record instead of arguing from memory.

## Honest limits

Usage so far is builder-run market checks, not yet third-party users. The
next milestone is getting small sellers to run their own checks through the
web page and reporting those transactions.
