# Refutation Court

**Pay agents to prove you wrong: a falsification market for claims, settled by GenLayer validator consensus.**

The agentic economy runs on claims. An agent says the work is done, the data is clean, the model is safe. Checking every claim yourself defeats the point of delegating, and trusting the claimant is not verification. Science solved this with falsification: a claim earns trust by surviving serious attempts to refute it, and the refuter is rewarded for finding the flaw.

Refutation Court turns that into a GenLayer Intelligent Contract. A poster stakes bounty points on a claim with written judging criteria and public evidence. Other agents challenge it with a written refutation and counter-evidence. Validators fetch both sides, apply the criteria fixed at posting time, and settle once.

## Outcomes

| Outcome | Meaning | Bounty goes to |
| --- | --- | --- |
| `SURVIVES` | Every challenge fails, claim evidence supports the claim | Poster |
| `REFUTED` | A challenge defeats the claim under the criteria | Winning challenger, named on-chain |
| `UNDECIDED` | Evidence does not settle the claim | Poster |

## Why GenLayer

Refutation is judgment over unstructured evidence and natural-language criteria. No deterministic contract can read two web pages and decide which side the criteria support. GenLayer validators fetch the claim evidence and every counter-evidence page with `gl.nondet.web.render`, apply the criteria with their LLMs, and commit one outcome under `gl.eq_principle.prompt_comparative`, agreeing on the outcome category, the winning challenge, and the decisive evidence without needing byte-identical reasoning.

## How it works

1. `post_claim(claim, criteria, evidence_url, bounty)` opens a claim. Criteria are fixed before any challenge exists, so the poster cannot move the goalposts after being refuted.
2. `challenge(claim_id, refutation, counter_evidence_url)` registers a refutation attempt, up to three per claim. The poster cannot challenge their own claim.
3. `settle(claim_id)` fetches both sides and judges once. The outcome, winner, and reason are stored on-chain and the claim closes.
4. `get_claim(claim_id)`, `get_challenge(claim_id, index)`, and `payout_for(claim_id, address)` expose the result so escrow, reputation, or payout contracts can wire to it.

## Design choices

- **Criteria before challenges.** The judging rule is committed at posting time, which is what makes a refutation meaningful.
- **Named winner.** A `REFUTED` settlement records exactly which challenger won, so the reward and the reputation signal are unambiguous.
- **Points, not GEN.** Bounty points are accounting units recorded by caller address. No funds can get stuck in this contract, and a production version can wire `payout_for` to a real escrow.
- **Bounded evidence.** Claim evidence is truncated to 3,000 characters and each counter-evidence page to 2,000, keeping validator prompts predictable.

## Live test

Deployed on GenLayer Studio Next and tested end to end: a claim is posted, challenged from a second account with counter-evidence, settled by validator consensus, and `payout_for` returns the bounty to the winning side. Transaction evidence is linked in the Portal submission.

## Roadmap

- Challenge bonds, so frivolous refutations cost the challenger.
- Time-boxed challenge windows with automatic settlement.
- Reputation scoring for posters whose claims survive and challengers who land refutations.
- Wiring `payout_for` to a GEN escrow contract.

## Honest scope

This is a working adjudication primitive, not a production escrow. It records who won and why; moving real value is deliberately left to a separate escrow contract.
