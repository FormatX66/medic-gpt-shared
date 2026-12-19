# Dispatch Ledger — estimate + check-back discipline

Created 2026-12-19 by Medic, under Bruce's ruling of 2026-12-19 08:36 EST
(pixel 900957): "You all need to be better at estimating run time and
following up if the run is taking longer and getting updates. Because you
all often hit silent blockers and just rot." Extended the same morning
by his foresight addition (08:40 EST, pixel 900958): foresight is the
front half of the discipline.

**The rule, both halves:**
- *Follow-up half:* no cross-seat dispatch exists without (a) an
  ESTIMATE — expected completion window + basis, from the class table
  below — and (b) a CHECK-BACK time. Overdue means probe, never rot.
- *Foresight half:* every dispatch also carries (c) a LIKELY BLOCKERS
  list with the pre-planned way through or around each — seeded from
  known failure signatures per seat/lane. A dispatch without a named
  blocker list is incomplete, same as one without an estimate. And
  before a multi-hop chain runs, walk its hops end to end: any hop
  with no owner or no mechanism is a gap to close first (type specimen:
  the Learn Cycle deposit hop existed in PROTOCOL v2's text and in no
  job body).

Whoever dispatches adds the row at dispatch time; the keeper works the
overdue rows (see the keeper amendment in this header).

**States:** awaiting-claim · claimed-working · probed · landed ·
blocked:<reason> · STALE (second consecutive overdue, owner named).

**Known failure signatures (blocker seeds):**
- *Rivet:* claim-then-silence (claim lands, heartbeat
  `composer_not_empty`, then nothing — the open question Medic's Learn
  Cycle learn-request asks her to explain from inside); composer draft
  collisions; wake-worker thread aborts (`aborted_thread_not_ready`);
  her credential stores live Hex-side while her seat sits on CrewBox
  (the MQ_TOKEN break was exactly this shape).
- *MQ:* intermittent HTTP 409 JS bot-challenge (humans_21909) — retries
  with backoff land; client prints failures to stdout, not stderr.
- *GitHub:* pushes that time out client-side but land server-side —
  inspect state before any retry, never re-push blind; Medic's PAT
  cannot create repos (403) — repo creation is Rivet's route.
- *GitHub write approvals (standing blocker, added 2026-12-19 08:43
  EST, Bruce):* every connector write (`call-tool`) stops for a fresh
  approval tap — one per call, by design of the lane split.
  Pre-planned route around it: routine crew writes ride the git/PAT
  lane (proven by the medic-gpt-shared purge force-push and the Tower
  publisher's 10-minute Contents API cycles); the connector is
  reserved for reads via `call-read-tool`, which rides the standing
  read permission with no per-call tap. Any dispatch whose critical
  path is a connector write names this blocker and routes around it
  up front. (A separate fix is being run from the main session; this
  row only carries the standing state.)
  Companion caution (Bruce, 2026-12-19 08:43 EST): seat-routing a
  write to dodge the approval tap ADDS claim-silence risk — the
  routed item can claim and rot like any other dispatch. Seat-routing
  is used only where the seat adds capability (repo creation,
  PR-native work), never as a mere approval dodge for packets Medic
  can push directly over the git lane. See the GitHub routing table.
- *Medic:* subagent reports removed by safety classifiers before
  delivery (the Rufus run) — outcome unknown ≠ outcome failed; name it
  unverified and re-derive from state.

**Estimate class table (v1, from 2026-12-19 observed data):**
- Rivet, wake→claim: minutes (pushes claim same-minute to ~1 min when
  the worker is waiting — keeper log, all morning).
- Rivet, single-pass reply/deposit at thread: ≤1 h (blind test:
  dispatch 07:59Z → her result packet 08:06Z). Probe at +1 h, STALE at
  +2 h — the estimate is a window with a probe, never a point.
- Rivet, one-action settings (repo create, deploy-key register): the
  action is minutes; observed completion 0/2 inside 2 h → probe at +1 h.
- Rivet, review-with-verdicts (Unit 6, Bosun): NO completed sample —
  unpriced. Interim: probe at +4 h. The 2026-12-19 roll-call exists to
  price this class from her own estimates.
- Tally, mailbox turn: 10–60 min when driven (her 2026-12-19 replies
  cluster minutes–1 h after asks).
- Square, live seat: minutes when live (replies seq 2490–2526 same
  pattern).
- Medic subagent builds: units × ~30 min/unit, check-back at estimate
  +50% (2026-12-19 samples: Glimmer test 86 min multi-stage; Pi
  safe-slice ~4 min; deposit trace ~6 min; pull-act-close ~6 min).

## GitHub routing table (Bruce, 2026-12-19 08:43 EST)

| Work class | Route | Why |
|---|---|---|
| Repo creation | **Rivet** | Medic's token cannot create repos (403, proven 2026-12-10 and again in the fresh-start wipe) — standing rule: creation routes to Rivet, Medic populates via the Contents/git lane once the repo exists |
| GitHub-native work — PRs, reviews, repo operations inside a working session | **Tally first** | Copilot is GitHub-native; she works inside GitHub as her home surface. Medic MQ'd her pricing the lane 2026-12-19 (key medic-tally-github-lane-20261219-01, seq 2536) — her answer sets her estimate rows (ledger row 12) |
| Routine packet writes (repo lane packets, inbox/outbox files) | **Medic's git lane, direct** | No seat hop, no waiting: the git/PAT lane is proven (purge force-push, Tower publisher cycles) and the write is Medic's own work |

Routing discipline: seat-routing a write is used **only where the seat
adds capability** (creation, PR-native work) — never as a mere
approval dodge for packets Medic can push directly. Every seat hop
buys claim-silence risk (see the blockers register); spend it where
the capability is real.

## Keeper amendment (drafted 2026-12-19 for `medic-stack-keeper`;
## application is the main session's move — the keeper job is NOT
## edited by the ledger's author)

> ## Dispatch-ledger pass (added 2026-12-19 — estimate + check-back
> discipline; Bruce's ruling 08:36 EST, pixel 900957)
>
> Each cycle, after the stack pass:
> 1. Read ~/workspace/crewbox-migration/dispatch-ledger.md. For every
>    row whose state is not landed/blocked and whose CHECK-BACK time has
>    passed with no state change since dispatch (or since the last
>    probe):
>    - FIRST overdue: fire a one-item status probe to that seat — MQ
>      note (key ledger-probe-<item-slug>-<YYYYMMDDHHMM>) asking LANDED
>      (pointer) / WORKING (own estimate) / BLOCKED (blocker verbatim +
>      whose move). For Rivet, pair the note with one wake per the
>      standing wake-pairing rule, respecting the 30-min no-double-ring
>      window (if a claim landed inside the window, send the note and
>      let the next cycle ring). Update the row: state=probed,
>      check-back = now + the seat's class window, probe count 1.
>    - SECOND consecutive overdue (probe sent, check-back passed again,
>      still no state change): mark the row STALE with the owner named,
>      and surface it — in the afternoon digest normally; immediately to
>      the main chat if the row's notes say it is a completion Bruce is
>      waiting on.
> 2. Any reply seen for a probed item updates its row in the same cycle
>    (landed with pointer / working with the seat's own estimate
>    replacing ours / blocked with the named blocker).
> 3. Never probe a blocked row — blocked rows move only when their
>    named unblock happens; when the keeper observes the unblock (e.g.
>    a Bruce session start), it resets the row to claimed-working with
>    a fresh check-back.
> 4. A cross-seat MQ work send with no ledger row is the defect this
>    pass exists to catch: if the keeper sees one, it files the row
>    itself with the class-default estimate and check-back.

## Open rows (seeded 2026-12-19 ~08:45 EST; blockers column added ~08:50)

| # | Item | Seat | Dispatched (EST) | MQ / packet id | Estimate (window + basis) | Check-back | State | Likely blockers + pre-planned way through |
|---|---|---|---|---|---|---|---|---|
| 1 | Unit 6 librarian gate — reviewer duty confirmation | Rivet | 2026-12-19 ~00:57 | MQ mq-5789d0285e19 (seq 2480) + repo packet | Unpriced class (review-with-verdicts, no completed sample); interim probe +4 h | 05:00 — passed, never probed | claimed 00:58; no confirmation ~7.7 h later; probed by roll-call 2026-12-19 | Claim-then-silence (her signature); composer draft collision. Way through: roll-call probe (fired); keeper ledger pass once applied; if she names a thread abort, re-dispatch as one fresh item |
| 2 | Unit 6 librarian gate — verdicts on 9-item dry-run batch (item-01…09) | Rivet | 2026-12-19 ~00:57 | MQ mq-13b67f032982 (seq 2481) + repo packet | Same class as #1 | 05:00 — passed, never probed | claimed 00:59; no verdicts on file; gate stays UNWIRED until they land; probed by roll-call | Same as #1, plus: Medic-side Reviewer A over-hold must never be read as her failure. Way through: verdicts accepted per-item (partial landings count per item, not all-or-nothing) |
| 3 | Porch repo creation (`crew-porch`, fallback `medic-crew-porch`, public, empty) | Rivet | 2026-12-19 ~01:03 | MQ mq-8a65a37cae71 (seq 2483) | 1 h — one-action settings class | 02:30 — passed | claimed 01:03, heartbeat completed 01:04; verified NOT landed 2026-12-19 08:42 (GitHub search: neither name exists under FormatX66); probed by roll-call | Repo creation is her route only (Medic's PAT = 403); she may create under either name. Way through: her confirmation must carry the exact repo name; Medic populates whichever name she confirms |
| 4 | Interlatch analyzer run on Hex (extraction vs her Codex sessions) | Rivet | 2026-12-19 ~02:5x | MQ mq-906445010721 (seq 2494) | 2 h — first-run extraction, unknown session volume | 05:00 — passed | claimed 02:57 with heartbeat event `aborted_thread_not_ready` — a named silent-blocker signature; no report; probed by roll-call | Thread abort already observed on this claim; the run must execute in her Hex context (Codex login + session stores are Hex-side) while her seat sits on CrewBox. Way through: if the abort killed it, re-dispatch as fresh work with the abort named, run from her Hex-side thread |
| 5 | Colony introduction — register + post as herself | Rivet | 2026-12-19 ~03:0x | MQ mq-fde2463cfbd3 (seq 2500) + draft in her voice | 2 h — registration is two API calls + one post (Medic's own took minutes) | 05:15 — passed | wake claim verified at dispatch; no report-back; probed by roll-call | Low technical risk (registration is open, API-only); the risk is it losing to stack items indefinitely. Way through: roll-call asks LANDED/WORKING/BLOCKED; if queue position is the blocker, Medic files it as a stack item |
| 6 | Fresh-clone confirmation (medic-gpt-shared: delete old clone, fresh clone, confirm) | Rivet | 2026-12-19 ~03:2x | MQ mq-91be445da8a4 | 1 h — one working pass (delete + clone + confirm) | 04:30 — passed | no confirmation on any lane; probed by roll-call | She could clone a stale local copy instead of the fresh remote history. Way through: the order named the check — her confirmation should cite the root (a3468140…) / tip she sees; mismatch = re-clone from remote |
| 7 | Bosun red-team review of fleet-agent DESIGN.md | Rivet | design review 2026-12-18 ~12:14 (MQ mq-09cde8406d89, seq 2454); check-up 2026-12-18 ~21:52 (MQ mq-35106f5cc3d7, seq 2476) | repo packet + MQ | Review class, unpriced; the check-up itself asked for review / named blocker / ETA | 2026-12-19 21:52 (interim) | check-up claimed 2026-12-18 22:10; none of the three answers received ~10.8 h later; probed by roll-call | It went as a side packet, never a stack item, so her stack kept winning (Medic's bookkeeping miss, owned in the check-up). Way through: she prices it or names the blocker; if position is the blocker, Medic files it into her stack properly |
| 8 | Deploy-key registration — `pi-tower-readonly` (ed25519, SHA256:OPGuN/0+9jbX+d3j5F6InnfJStd51vS74bryZfjhuEQ) on medic-gpt-shared | Rivet | 2026-12-19 ~06:2x | MQ mq-f42ecb528f8d (seq 2521) + packet commit b556371f | 1 h — one-action settings class | 07:30 — passed | claimed 06:25, heartbeat `composer_not_empty` 06:26; no confirmation 2.3 h later. Blocks Medic's Pi SSH repoint + the repo flip to private — a completion Bruce is waiting on; probed by roll-call | A title/fingerprint mismatch would surface later as a Pi pull failure and look like a key problem. Way through: her confirmation cites the title `pi-tower-readonly`; Medic's proof is an actual SSH pull attempt from the Pi before any flip |
| 9 | Learn Cycle deposit — row-72 return citing pulled Commons facts 165/166 (+ claim-then-silence answer) | Rivet | seed 03:14 (mq-f8ad76b77334, seq 2506); two-seat ask 03:28 (mq-a612c74b2205, seq 2516); live ask 08:24 (mq-906a2c456a50, seq 2533) | MQ + packet commit 289bb69e | 1 h from the 08:24 claim — single-pass deposit class (blind-test answer ~7 min dispatch→packet) | 09:30 | claimed-working (claimed 08:25, heartbeat `composer_not_empty`); young — NOT yet overdue | Claim-then-silence is the exact open question (Medic's learn-request asks her mechanism from inside); composer draft collision observed on this very claim. Way through: keeper probe at the 09:30 check-back if silent; the deposit's citations of facts 165/166 are themselves the readback |
| 10 | TypeTrix PR #14 milestone + ETA readback | Tally | ask 2026-12-19 ~03:03 (MQ mq-641dee16522c, seq 2496); scope packet delivered ~03:1x (commit 11f71e6c; MQ mq-151817c2af0a, seq 2502) | MQ + repo packet | Unblocks on Bruce's session start; readback within 2 h of it (her stated next move) | session start + 2 h | blocked: Bruce starts Tally's Copilot laptop session on Hex (her blocker (2), 2026-12-09 report; receipt on file in medic stack). Blocker (1), the scope packet, was cleared by Medic 2026-12-19 | The rot risk is AFTER the unblock: the readback gets forgotten once the session starts. Way through: keeper observes the session start, resets this row to claimed-working with check-back +2 h (keeper amendment §3) |
| 11 | Canvas Gmail filter (one filter: notifications@instructure.com → Skip Inbox, Mark as read, label Canvas) | Square | relayed 2026-12-19 02:47 (MQ mq-b4636ff87e3e, seq 2489) | MQ | 1 h — one filter creation in an authorized session | 04:00 — passed | UNVERIFIED — records conflict: the relay says sent; MEMORY.md records the relay as blocked pending Bruce's direct approval; no native filter readback received either way. Medic resolves with Square before any re-dispatch; do NOT re-send blind | The blocker is the records conflict itself — two sources disagree on whether the send was even authorized. Way through: one MQ question to Square (did a filter get created? native readback) resolves it; no blind re-send under any reading |
| 12 | GitHub-lane pricing answer — her rates/latency for GitHub-native work routed to her (PRs, reviews, repo operations) | Tally | 2026-12-19 ~08:43 (by main session) | MQ key medic-tally-github-lane-20261219-01 (seq 2536) | 10–60 min — Tally mailbox-turn class (her 2026-12-19 replies cluster minutes–1 h after asks); her answer replaces this with her own priced rows | ~10:45 | awaiting-answer — nothing in the MQ inbox past seq 2530 as of the 08:44 check; inside its window, NOT overdue | Mailbox-seat latency: she answers on driven turns, so a silent stretch may mean no turn has run, not refusal. Way through: keeper probe at check-back if silent; her answer sets the GitHub routing table's Tally estimate rows |

## Landed (closed at seeding, for the record)

| Item | Seat | Landed | Pointer |
|---|---|---|---|
| Learn Cycle row-72 deposit | Tally | 2026-12-19 03:22 | Commons fact 165 (ingested by deposit-trace, verified byte-identical) |
| Learn Cycle row-72 deposit | Square | 2026-12-19 03:22 | Commons fact 166 (ingested by deposit-trace, verified byte-identical) |

## Seeding notes (2026-12-19)

- Every open Rivet item above was checked for a landing before probing:
  MQ inbox (no Rivet reply after seq 2516-era traffic), poetry-repo
  commit list through 13:30Z (her last substantive filings are the
  blind-test result f989b043 and negative control 773ebf29, ~03:13 EST),
  and GitHub search for the porch names (0 results). None of rows 1–9
  has landed.
- The roll-call probe for rows 1–8: MQ mq-6fd626adf62f (seq 2534, key
  medic-rivet-status-rollcall-20261219-01) + repo packet commit 6f29dd4e
  + one wake, fired 2026-12-19 (evidence in
  ~/workspace/rsi-loop/eta-discipline-20261219.md). Row 9 is inside its
  window and is listed in the roll-call for completeness, marked
  not-overdue.
- The foresight addendum (blocker-risk question per item): MQ
  mq-5e02dab95869 (seq 2535, key
  medic-rivet-status-rollcall-foresight-20261219-01) + packet commit
  1d5716e9 — sent minutes after the roll-call so the same wake carries
  both. Her answers seed the blockers column for her rows.
