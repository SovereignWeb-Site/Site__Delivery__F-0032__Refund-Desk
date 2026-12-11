# Summit Cognitive's side, as read from their public pages

cl-1.services.refund-desk@dinis gen 1, 11 Dec 2026. Only public pages and public downloads, fetched without signing in and without making any call in their demo. Each item is dated when read (`date -u`). Nothing here was asked of Summit Cognitive; anything that needs them is listed at the end as an open question for Dinis. Their downloads are not copied into this repository: each is named by its address and SHA-256 so anyone can fetch the same bytes and compare.

## What was read

| Read at (UTC) | Address | What it is | SHA-256 of what was fetched |
|---|---|---|---|
| 2026-12-11 16:33:45 | https://demo.summitcognitive.ai/refund-desk/ | the Refund Desk demo page | (HTML page; not kept) |
| 2026-12-11 16:33:53 | https://demo.summitcognitive.ai/refund-desk/verify_offline.py | their independent offline checker, 157 lines | f8df1e021ede93f37663624a0b0022980ef872b6a4e9906faef0328f7fd871ca |
| 2026-12-11 16:33:53 | https://demo.summitcognitive.ai/refund-desk/api/export | the demo's records export | 852b7a022e7c9ed6037a4b30d54b71a47c609b3790246b12d1e50ea0cfe04a95 (empty: no calls in that instance) |
| 2026-12-11 16:33:45 | https://decrec.summitcognitive.ai/.well-known/summit-decrec-keys.json | the Receipt Ledger's public key registry | (kept as read; figures below) |
| 2026-12-11 16:34:00 | https://decrec.summitcognitive.ai/v1/chain/audit | the ledger's chain audit (its own `checked_at` 2026-12-11T16:31:23Z) | (figures below) |

## The Refund Desk page, in their words

- "Summit sits between your voice agent and your payment system. Before the agent can refund money, your rules must say yes, and the payment system refuses anything without that signed yes."
- Three steps: a caller asks the voice agent for a refund; the refund tool must pass the rules check first, "signed and recorded"; the payment system "pays only against a signed yes, for that exact call and amount".
- Supervisor: "A person, not the agent, approves one exact amount on one order. The agent can then use it once. (In this demo anyone can play the supervisor; in a real deployment this is a separately signed-in person.)"
- Cheat options offered to the payment system: "That call's own record", "No record at all", "A "yes" record from a different call".
- Checker: "It uses no network, shares no code with this demo, and trusts only the signing key you tell it to." Needs Python 3 and the `cryptography` package.
- What is made up and what is real: "Synthetic: the callers, orders, amounts, refund rules, supervisor, and the payment system (a stand-in service). No real money moves. Real: the rules check, the Ed25519 signing, the linked records, the payment system's checks before it pays, and the independent checker."
- "Only the rules check holds a signing key. It is created in memory when the demo starts and thrown away when it stops."

## Their record shapes, as their checker reads them

From verify_offline.py (read, not run):

- **Decision record (receipt):** `receipt_id`, `claim_id` (`voice-agent-<call_id>`), `chain_sequence`, `previous_receipt_hash`, `order {order_id, charged_usd, previously_allowed_usd}`, `action {amount_usd}`, `inputs {evidence: [{kind, ref}]}`, `policy {policy_sha256}`, `evaluation [{rule_id, result}]`, `verdict` (ALLOWED or BLOCKED), optional `human_approval {approval_id, approval_digest}`, optional `chain_started_after`; then `receipt_hash` = SHA-256 of the canonical JSON of everything else (sorted keys, no spaces), `signature` (Ed25519 over those same bytes), `signing_key_id` (`sha256:` of the public key's SPKI DER).
- **Approval:** a separate record found by `approval_id`; the receipt holds the SHA-256 of its canonical JSON. The checker checks that digest; it does not check a signature on the approval.
- **Payment ledger entry:** `call_id`, `amount_usd`, `authorized_by_receipt` (a receipt hash).
- **Policy (rules):** filed by its own SHA-256; fields `authority_limit_usd`, `evidence_kinds`, `evidence_min_count`. Four rules, re-implemented in the checker: R-01 total within the authority limit; R-02 over the limit only with an unused approval for that order and exact amount; R-03 enough evidence of the listed kinds, each with a non-empty `ref`; R-04 total refunded never above what was charged.
- **Checks:** hash, pinned signature, chain link, rules on file and unaltered, rules re-run give the recorded verdict, approval intact; then every payment is backed by its own ALLOWED record for that exact amount, no call paid twice, no record used twice. It refuses to run without a pinned key, and says that deleting the newest records shows only against the head count and hash noted separately.
- **Verdicts:** the checker knows ALLOWED and BLOCKED. Escalation appears as the R-02 path (over the limit, needs an approval), not as a third verdict.

## The Receipt Ledger, as published

- Key registry (`summit.decrec.signing-public-key-registry.v1`, generated 2026-08-25T05:15:00Z, `private_key_material_allowed: false`): two Ed25519 keys, each with `key_id` = `sha256:` of the SPKI DER, a status, a chain range and provenance entries. Retired key sha256:776d85c1…, positions 1 to 1463; active key sha256:9bd4ac8f…, from 1464.
- Chain audit (their `checked_at` 2026-12-11T16:31:23Z): 21,458 receipt entries over 2 chains; chain valid and tamper evident; 21,264 signatures verified, 0 cryptographically invalid, 187 receipts unsigned; 7 artifacts missing (5 demo probes, 2 production, each with a published disposition); overall `valid: false`, production verdict `valid` with 3 disclosed gaps. These are their figures, read on this date, not checked by us. (The brief's figures, read on 10 Dec, differ because the ledger has grown.)
- Receipt ids in the ledger carry a GitHub account name; we do not repeat it here.

## What this changes in our design (docs/design.md)

1. **Record format:** adopt their canonical JSON (sorted keys, `,`/`:` separators), `sha256:` of SPKI DER as key id, Ed25519, and `previous_receipt_hash` chaining, so each side's checker can read the other's records with the least translation.
2. **Verdicts:** our stand-in returns ALLOWED or BLOCKED, with escalation as "over the limit, needs an approval", as theirs does; the design's three-verdict wording is to be aligned.
3. **Evidence:** their evidence entries are `{kind, ref}`; ours add `sha256` and a vault reference in `ref`. Whether their checker and rules accept the extra field is testable offline (question 1).
4. **Approval:** theirs is bound by digest, unsigned in the demo; ours is signed by the supervisor's key and bound by digest too (question 4).
5. **Payment:** their ledger entry names the receipt hash it relied on; ours does the same, plus the approval nonce.

## The seven questions, after reading

| # | What their public material shows | What we test ourselves | Open for Dinis |
|---|---|---|---|
| 1 | Evidence is `{kind, ref}`; R-03 needs only a non-empty `ref` | a receipt whose `ref` is a vault reference plus hash, run through their checker offline | whether their engine stores only the reference |
| 2 | "Only the rules check holds a signing key" | our agent signs its request; the receipt binds the request hash | whether a receipt may carry a second (agent or licence) signature |
| 3 | rules are filed by hash and cited by each receipt | a rule change as a new policy hash, visible in the chain | where their rules live, who may change them, whether a change is receipted |
| 4 | approval bound by digest; "a separately signed-in person" in a real deployment | a supervisor-signed approval, bound by digest | how a real approval is tied to an identity; what a pass with no approval source means |
| 5 | rules have `authority_limit_usd`, `evidence_kinds`, `evidence_min_count` | generate that policy from our licence JSON; both gates agree on every case | whether their engine takes policy from a licence |
| 6 | their desk is voice | chat and voice records compared on our side | none yet |
| 7 | their checker re-runs the rules on the recorded facts and must reach the recorded verdict | the same re-run on our records, from vault evidence | whether a full receipt (with time and signature) can be reproduced, or only its verdict |

Not done, and not to be done without Dinis: making calls in their live demo to produce records (it would write to their running instance); running their checker on records we did not make with their demo.
