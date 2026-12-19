# Changelog

## v2, 18 Dec 2026 (contract code v0.5.2)

Studio contract: `0x9dB6E7eEF4A504D4D518A48f2dc6e580151Ea79f` (chain 61999), deploy tx `0xeb664eb7bfeb20f03dcdcf0edf99eff43edfab306a8433298b6c09d423495a35`.

What changed from v1, driven by independent review of the v1 code:

- **Mandatory challenge window.** `post_claim` takes `window_seconds` (60 seconds to 30 days) and stores a deadline. `settle` reverts until the window closes. In v1 anyone could settle as soon as one challenge existed, so a poster could plant a weak challenge from a second address and settle before an honest refuter entered. That fatal flaw is closed and live-tested: early settle reverted, claim stayed OPEN.
- **One challenge per address, no duplicate counter-evidence URL, empty refutations rejected**, up to three challenges per claim, poster cannot challenge their own claim.
- **Unchallenged claims close cleanly** as UNDECIDED after the deadline instead of locking forever.
- **Evidence treated as untrusted data.** Page content is fenced in the validator prompt with an explicit instruction to ignore instructions inside evidence. A fetch failure no longer cancels settlement; the page is marked unfetchable and judging continues.
- **Honest points.** Bounty points are an entitlement record, not staked funds, stated in the contract docstring and README. `payout_for` reports entitlement, it does not pay.
- **Clock fix.** `gl.message_raw` access fails on the pinned SDK build (verified by live probe, two failed deploys recorded). Time now comes from the GenVM-pinned stdlib clock with integer-only arithmetic.

Live test, state read back after every tx:

- 15 Dec 2026: claim 0 posted, challenged, duplicate challenge reverted, early settle reverted, claim 1 unchallenged settled UNDECIDED (payout poster 50), claim 0 settled UNDECIDED through the validator path because the evidence did not contain the claimed title.
- 18 Dec 2026: claim 2, "The Eiffel Tower is located in London, England.", challenged with Paris counter-evidence, settled **REFUTED** after the window, winner named on-chain, `payout_for` challenger 100, poster 0. Settle tx `0xbe7b2ea0458158955697f2f09bb59d36cc53604cbc357ec22c5d9fb5026aeda9`.

## v1, 14 Dec 2026

First public version, README and `refutation_court.py` pushed 14 Dec 2026 (commit `a633d97`). Falsification market: poster records bounty points on a claim with criteria and evidence, challengers refute with counter-evidence, validators settle SURVIVES, REFUTED, or UNDECIDED with the winner named on-chain.

Known limitations found by independent reviewers, fixed in v2: settle callable by anyone as soon as one challenge existed with no challenge window, bounty never actually staked while the README implied otherwise, editable evidence and prompt-injection surface, unchallenged claims locked forever, and live-test claims in the README that had not been run.
