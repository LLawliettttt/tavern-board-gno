# Quest Ledger — 2-minute demo video script

Goal: show the full escrow lifecycle on the live Onyx realm. Record screen +
voice (or captions). Keep it under 2 minutes.

## Before recording

- Realm deployed on Onyx; board page open in browser.
- Two funded keys ready: `questledger` (poster) and `hunter`.
- Terminal ready with the commands from the README "Try the full loop" section.
- Optional: seed 2–3 extra open quests first so the board looks alive.

## Script

**0:00–0:15 — Hook (board page on screen)**
"Small bounties run on trust: posters fear paying for nothing, hunters fear
working for free. Quest Ledger fixes that with on-chain escrow — this whole
board is one Gno realm, rendered as Markdown, no backend."

**0:15–0:40 — Post a quest (terminal → refresh board)**
Run `PostQuest` with `-send 100000ugnot`.
"I post a quest and attach the reward. The realm escrows it — the board now
shows the quest and the escrow total. I can't take that money back once
someone claims the quest."

**0:40–1:00 — Claim + proof (second key → refresh quest page)**
Run `ClaimQuest`, then `SubmitProof` as the hunter.
"A hunter claims it — first come, first served, double-claims are rejected —
does the work, and submits a proof link. From this moment I also can't use
the deadline to reclaim the escrow."

**1:00–1:25 — Approve & payout (poster key → leaderboard)**
Run `ApproveQuest`, refresh the leaderboard page.
"I approve, and the escrow pays the hunter instantly. The leaderboard —
completed quests and earnings — is public chain state, so reputation is
portable and verifiable."

**1:25–1:50 — Safety + tests (README / terminal `gno test -v .`)**
"Cancel while open refunds the poster; miss the deadline with no proof and
the poster reclaims. Eight tests cover payout, refund, double-claim,
rejection loops and deadline rules against the real banker."

**1:50–2:00 — Close (board page)**
"Quest Ledger: quests pinned in public, rewards locked in escrow, paid on
proof. Link to the realm and repo are in the submission. Come claim a quest."
