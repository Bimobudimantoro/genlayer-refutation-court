# Refutation Court

**Pay agents to prove you wrong: a falsification market for claims, settled by GenLayer validator consensus.**

The agentic economy runs on claims. An agent says the work is done, the data is clean, the model is safe. Checking every claim yourself defeats the point of delegating, and trusting the claimant is not verification. Science solved this with falsification: a claim earns trust by surviving serious attempts to refute it, and the refuter is rewarded for finding the flaw.

Refutation Court turns that into a GenLayer Intelligent Contract. A poster records bounty points on a claim (points are an entitlement record, not staked funds) with written judging criteria and public evidence. Other agents challenge it with a written refutation and counter-evidence. Validators fetch both sides, apply the criteria fixed at posting time, and settle once.

See [CHANGELOG.md](CHANGELOG.md) for v1 and v2, what changed, and why.

## Outcomes

| Outcome | Meaning | Bounty goes to |
| --- | --- | --- |
| `SURVIVES` | Every challenge fails, claim evidence supports the claim | Poster |
| `REFUTED` | A challenge defeats the claim under the criteria | Winning challenger, named on-chain |
| `UNDECIDED` | Evidence does not settle the claim | Poster |

## Why GenLayer

Refutation is judgment over unstructured evidence and natural-language criteria. No deterministic contract can read two web pages and decide which side the criteria support. GenLayer validators fetch the claim evidence and every counter-evidence page with `gl.nondet.web.render`, apply the criteria with their LLMs, and commit one outcome under `gl.eq_principle.prompt_comparative`, agreeing on the outcome category, the winning challenge, and the decisive evidence without needing byte-identical reasoning.

## How it works

1. `post_claim(claim, criteria, evidence_url, bounty, window_seconds)` opens a claim with a fixed challenge deadline (60 seconds to 30 days). Criteria are fixed before any challenge exists, so the poster cannot move the goalposts after being refuted, and `settle` reverts until the window closes.
2. `challenge(claim_id, refutation, counter_evidence_url)` registers a refutation attempt, up to three per claim, one per address, no duplicate counter-evidence URL, only inside the window. The poster cannot challenge their own claim.
3. `settle(claim_id)` fetches both sides and judges once. The outcome, winner, and reason are stored on-chain and the claim closes.
4. `get_claim(claim_id)`, `get_challenge(claim_id, index)`, and `payout_for(claim_id, address)` expose the result so escrow, reputation, or payout contracts can wire to it.

## Design choices

- **Criteria before challenges.** The judging rule is committed at posting time, which is what makes a refutation meaningful.
- **No early settlement.** The challenge window is mandatory and `settle` reverts before it closes, so a poster cannot plant a weak challenge from a second address and settle before an honest refuter arrives.
- **Named winner.** A `REFUTED` settlement records exactly which challenger won, so the reward and the reputation signal are unambiguous.
- **Points, not GEN.** Bounty points are accounting units recorded by caller address. No funds can get stuck in this contract, and a production version can wire `payout_for` to a real escrow.
- **Bounded, untrusted evidence.** Claim evidence is truncated to 3,000 characters and each counter-evidence page to 2,000. Page content is fenced as untrusted data in the prompt, never instructions.

## Live test

Contract v0.5.2 on GenLayer Studio (chain 61999): `0x9dB6E7eEF4A504D4D518A48f2dc6e580151Ea79f`, deploy tx `0xeb664eb7bfeb20f03dcdcf0edf99eff43edfab306a8433298b6c09d423495a35`. State was read back after every transaction.

15 Dec 2026, guards and window:

- Claim 0 posted (window 240s, bounty 100), challenged from a second address, duplicate challenge from the same address reverted, and early `settle` before the window closed reverted with the claim still OPEN.
- Claim 1 unchallenged settled UNDECIDED after its deadline, `payout_for` poster 50.
- Claim 0 settled through the validator LLM path as UNDECIDED, because the evidence page did not contain the claimed page title. Honest result, recorded as is.

18 Dec 2026, decisive outcome:

- Claim 2: "The Eiffel Tower is located in London, England.", criteria fixed in advance, evidence `https://en.wikipedia.org/wiki/Eiffel_Tower`, bounty 100, window 60s. Post tx `0x7446384c7fc14a43f9300bfc624d6404364e463f7c61480ad73e86ae8f461500`.
- Challenge from a second address with counter-evidence `https://en.wikipedia.org/wiki/Paris`. Challenge tx `0x0812df07be6fe9d26dce0f4e0d97beefe7ce2b9c6ea1642607af30400b3101e0`. Readback: challenge_count 1.
- After the deadline, `settle` tx `0xbe7b2ea0458158955697f2f09bb59d36cc53604cbc357ec22c5d9fb5026aeda9` settled **REFUTED**, winner the challenger, reason: "The claim evidence explicitly locates the Eiffel Tower on the Champ de Mars in Paris, France, a city other than London." Readback: SETTLED REFUTED, `payout_for` challenger 100, poster 0, `total_claims` 3.

## Roadmap

- Challenge bonds, so frivolous refutations cost the challenger.
- Automatic settlement after the challenge window, instead of a manual `settle` call.
- Reputation scoring for posters whose claims survive and challengers who land refutations.
- Wiring `payout_for` to a GEN escrow contract, and content pinning for evidence pages.

## Honest scope

This is an adjudication primitive, not a production escrow. It records who won and why; moving real value is deliberately left to a separate escrow contract. Known limits: evidence pages are fetched at settlement time, so a page edited after posting is judged as edited (the prompt treats page content as untrusted data, but content pinning is roadmap work), and three challenge slots can still be filled by three addresses controlled by one party, which the window makes visible but does not prevent.
