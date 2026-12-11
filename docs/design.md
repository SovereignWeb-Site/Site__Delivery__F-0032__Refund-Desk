# F-0032 Refund desk: design note (draft 0.1)

cl-1.services.refund-desk@dinis gen 1. Drafted 10 Dec 2026 from 20:24Z in its home area (SovereignWebsite/Site__Agent__Conductor 0287833); moved here 11 Dec 2026. Built against requests/F-0032/definition-of-done.md in SovereignWeb-Site/Site__Factory (v1).

Sources: the brief (SGit-AI/SGit-AI__Website__Newsroom dev, admin/notes/2026-12-10__summit-cognitive/draft__the-refund-desk-proof.md) and the scope (SovereignWeb-Site/Site__Factory dev, requests/F-0032/scope.md). What this note says about Summit Cognitive is what the brief reports from their public pages on 10 Dec 2026; I have not yet read those pages myself. Before anything is built against their side I read demo.summitcognitive.ai and decrec.summitcognitive.ai myself and record what I read, and when, in `docs/their-side.md`. Every customer, order, amount, rule and person below is made up.

## 1. The workflow

One refund request, end to end:

1. **Ask.** A synthetic customer contacts a desk (chat first, voice later) and asks for money back on one of its made-up orders.
2. **Decide to ask.** The desk agent reads the order and the conversation, and decides whether to request a refund, for how much and for which reason. It may only ask within its licence (section 3).
3. **Evidence.** The transcript and the order are written to a vault; the desk agent keeps the vault reference and the SHA-256 of each item.
4. **Rules.** The request goes to the rules check, which returns allowed, escalated or blocked, with a receipt. In this PoC the rules check is a local stand-in, labelled as such everywhere, until questions 3 and 5 below say how Summit's engine can be used.
5. **Supervisor.** Where the verdict is escalated, the supervisor role approves (or refuses) one exact amount on one order, once, and signs that approval as its own record.
6. **Pay.** The payment stand-in pays only against a signed yes (an allowed receipt, or an escalated receipt plus a matching supervisor approval) for that exact request and amount, and only once. It writes a payment record.
7. **Review.** Afterwards the reviewer agent runs the offline checker over every record of the day and writes its report.

## 2. The synthetic agents

Each is a script with its own Ed25519 key, made at run time; only public keys are committed (`agents/<name>/key.json`), private halves stay outside the repository and are never printed. Each has a licence to operate in the shape our licences use (`agents/<name>/licence.json`), marked synthetic and issued by a synthetic issuer key, so that no one mistakes it for a licence from our Licence-to-Operate ledger.

| Agent | Does | May not |
|---|---|---|
| customer (several) | asks for refunds on its own made-up orders; some honest, some not (over-claims, wrong order, repeats) | see other customers' orders |
| chat desk agent | talks to customers by text; requests refunds within its licence | pay; approve; exceed its limit |
| voice desk agent | the same by voice (after the chat desk) | as the chat agent |
| supervisor | approves or refuses one exact amount on one order, once | request refunds; pay |
| payment stand-in | pays against a valid signed yes, once | pay without one; pay twice |
| reviewer | checks all records offline after the run | change any record |

## 3. What our licence states

For the desk agents (made-up values, to be fixed in the first build):

- `refund.max_amount`: 100.00 GBP per request, 300.00 GBP per customer per 30 days.
- `refund.reasons`: `duplicate_charge`, `not_delivered`, `faulty_item`, `mis_sold`. Anything else is out of licence.
- `refund.escalate_over`: 50.00 GBP (the agent may ask, but expects escalation).
- `desk`: chat or voice; the agent's key id; the issuer; valid from and to.

The desk agent checks its own licence before it asks; the rules check is a second, independent gate. Question 5 asks whether the two can be made one source.

## 4. The record each step leaves

All records are JSON, canonicalised (sorted keys, UTF-8, no insignificant whitespace) before hashing and signing. Each names the request id, so records cannot be mixed between requests.

- **request** (by the desk agent): request id, customer id, order id, amount, currency, reason, desk, licence id and its hash, evidence list `[{vault_ref, sha256, kind}]`, previous record hash; signed by the desk agent's key.
- **receipt** (by the rules check): request id, request hash, rule set id and version, verdict, reasons, time, previous receipt hash (a chain); signed by the rules key. The shape follows Summit's Decision Receipt as far as their public download shows it, and differs only where noted.
- **approval** (by the supervisor, only on escalated): request id, request hash, receipt hash, exact amount, decision, single-use nonce; signed by the supervisor's key.
- **payment** (by the payment stand-in): request id, the hashes it relied on, amount paid, nonce consumed; signed by the payment key.
- **review** (by the reviewer): the checker's result per request; signed by the reviewer's key.

The vault holds the evidence; only `vault_ref` and `sha256` leave it. Until a vault is set up for this delivery (SG/Send is not used without a grant), evidence lives in a local, git-ignored folder and the records carry its hashes.

## 5. The tamper cases

The payment stand-in and the checker must refuse each, and the test suite proves it:

1. **No record:** a payment asked for with no receipt.
2. **A record from another request:** a valid receipt or approval whose request id or request hash is not this one.
3. **An edited record:** any byte of a signed record changed (amount raised, verdict flipped), so the signature fails.
4. Also: a second payment against the same approval (replayed nonce); a request outside the licence (amount or reason); a receipt signed by a key not in the trusted list.

## 6. The offline checker (our side)

One Python file, standard library plus one Ed25519 library, no network, no code shared with the desks, trusting only the public keys passed to it on the command line. It reads a folder of records, rebuilds each chain, checks every signature and hash link, checks each payment had a valid yes for that exact request and amount and was used once, and prints a per-request verdict with the reason for any refusal. Summit's checker is run on their side's records; ours on ours; then each on the other's, as the scope asks.

## 7. The seven open questions, and what we can test ourselves

| # | Question (from the brief) | What we can test without them |
|---|---|---|
| 1 | Can a receipt point to evidence held elsewhere (vault id and hash) without the content? | Read their public receipt format and sample records for a field that carries an external hash; build ours to carry `vault_ref` + `sha256` and show the checker verifies it against vault content. |
| 2 | Can the agent's own key co-sign a receipt, or does only the rules engine sign? Where does the licence key fit? | Our request record is signed by the agent and the receipt binds the request hash, so the pair is co-signed in effect; check whether their public checker tolerates an extra signature field. |
| 3 | Where do the rules live, who may change them, is a rule change receipted? | In our stand-in, rules are a versioned file; a change is itself a signed record in the chain. Their answer is for Dinis to ask. |
| 4 | Is a supervisor's approval its own signed record tied to a signed-in identity? What does a human-approval pass mean with no approval source? | Ours is a separate signed record (section 4). Reading their public records, find any receipt whose approval check passed with no source, and describe it without claiming why. |
| 5 | Can a licence's limits become their rules, so the two never disagree? | Generate the stand-in's rules from the licence JSON and test that every licence breach is blocked by both gates. Whether their engine accepts such input is for Dinis. |
| 6 | What changes between chat and voice? | Compare our two desks' records: evidence kinds (text against audio plus transcript), hashes, timing. The voice desk's speech parts are quoted before any paid run. |
| 7 | Can a reviewer replay a decision from the vault's evidence and get the same receipt hash? | With our stand-in, replay is deterministic if time and nonce are recorded inputs; test that. Against their engine, only with their replay kit as published. |

Questions that need Summit's engine or signing go to Dinis as decision requests, never to them.

## 8. Build order

1. This note, then in the delivery repository: key, README, this note, made-up data (`data/`), licences.
2. Chat desk: a static page that plays a recorded run, and scripts that run the agents and write records.
3. Our checker and the tamper tests.
4. Their side from public downloads, dated; cross-checking.
5. Voice desk (quote first for any paid speech).
6. Videos (vaults, quoted), descriptions, infographics, replicate.md, case study draft; the site on its github.io address with Open Graph and Twitter tags on every page.
