# Quest Ledger — DoraHacks submission pack (Gnome Tavern)

Deadline: **18 Des 2026 08:00 WIB** (01:00 UTC). Submit memakai akun DoraHacks Ilham
(`ilhamsyidiq4`) — langkah Ilham sendiri; dokumen ini bahan copy-paste-nya.

## Project name

Quest Ledger

## One-liner

An on-chain quest board with escrowed rewards, built as a single Gno realm:
post a quest, the reward locks in escrow, a hunter claims and submits proof,
approval pays them instantly. No middleman, no "trust me, I'll pay later".

## Description (copy-paste)

Small bounties are everywhere — fix this bug, design a logo, write the docs —
but paying for them is broken. Posters don't want to pay upfront for work that
may never arrive; hunters don't want to work for a stranger who may never pay;
existing platforms take a cut and lock money and reputation in their database.

Quest Ledger is a single Gno realm that removes the middleman. The poster
attaches the reward when posting and the realm holds it in escrow. A hunter
claims the quest, submits a proof link, and gets paid the moment the poster
approves. Fairness is enforced by code: once claimed, the poster can no longer
cancel; once proof is submitted, the deadline cannot be used to reclaim the
escrow; double-claims and self-claims are rejected; non-payable calls reject
attached coins so no funds can strand; state settles before coins move, so
double payment is impossible.

The whole board is usable from gnoweb with zero off-chain frontend — the
realm's Render serves the open-quest board, quest detail pages and hunter /
poster leaderboards straight from chain state. Public accounting views
(EscrowBalance vs LiveEscrow) let anyone verify the realm always holds at
least the sum of live rewards.

Built during the hackathon. 8 tests cover payout, refund, double-claim
rejection, reject/resubmit loops, abandon/reopen, deadline reclaim including
the submitted-proof protection, reward-required posting and Render routes —
asserting real ugnot balance changes through the banker, not mocks.

## Links

- Repo: https://github.com/LLawliettttt/tavern-board-gno
- Live realm: https://onyx.testnets.gno.land/r/g1lr2e4eh6sausezzwj6u5py27rfpsre2w2ncuet/questledger (LIVE on Onyx - enabled by the package approver, seeded with 3 quests, full claim/proof/approve/payout loop completed on-chain 14 Dec 2026; see status below)
- Demo video file: docs/media/quest-ledger-demo.mp4 (113s, in repo; upload link to fill in)

## Tech

Gno realm (single package, stdlib only: chain, chain/banker,
chain/runtime/unsafe, strconv, strings, time), Markdown Render UI, static
HTML landing/demo page. Tests: `gno test` 8/8 PASS, `gno fmt` + `gno lint` clean.

## Status 12 Des 2026 (dikerjakan agent)

- Worker keys dibuat agent: poster `g1lr2e4eh6sausezzwj6u5py27rfpsre2w2ncuet`, hunter `g19pge9fypa4ld265u32fqgu78w37qr34t608cj4` (keystore lokal agent, bukan akun Ilham).
- Namespace realm sudah diset ke alamat worker di gnomod.toml + test, retest 8/8 PASS, ter-push.
- Video demo 113 detik jadi: docs/media/quest-ledger-demo.mp4.
- Faucet 300 GNOT masuk ke poster (12 Des). Deploy addpkg mendarat di Onyx:
  tx `b82c528f49b349ea342e8b57cdd234805432cf65d10723e5f61cb3221ac4a5fb`
  height 1806008 (percobaan pertama `Tyymde0Jbnbr+NjGzC73ZwEPR0GIsZ0/5fId46whnSc=`
  OutOfGas di 10M, butuh 36,5M; deploy ulang gas-wanted 60M sukses).
- Onyx memakai inert code-submission policy: package tersimpan parkir
  (terverifikasi di `vm/qinertpaths`, antrean 277 package) sampai approver
  chain mengirim MsgEnablePackage. Enable terakhir di chain height 1798719,
  jadi approver sedang lambat/macet; realm belum menjawab Render sampai
  di-enable. Ini di luar kendali deployer.
- Hunter sudah didanai 5 GNOT dari poster (tx
  `9d7083c41c4b26c938abf7bceaa6e02db54114945750ab5ec4a520dea401298d`),
  siap seed 2-3 quest + loop claim/proof/approve begitu realm enabled.
- Sisa langkah manusia: upload video; submit DoraHacks sebelum 18 Des 08:00 WIB.

## Status 14 Des 2026 — REALM LIVE (dikerjakan agent)

- Approver chain akhirnya meng-enable package; `vm/qrender` menjawab
  (board kosong) pada cek 14 Des 03:33 WIB, height chain 1838598.
- Seed 3 quest dari poster, reward escrow total 4,5 GNOT:
  #1 "Slay the Tavern Rat Problem" 2 GNOT (height 1838621, tx
  `6c6e8f48f7f57263d2e776478df9929d3a1e4cfd7f3f225c50ca81669e141934`),
  #2 "Deliver Ale to the Watchtower" 1,5 GNOT (height 1838623, tx
  `39d6142f6284a1b91b64b06252110b0ec11fb5bbba4c926dae4965259f3e212b`),
  #3 "Map the Whispering Cave" 1 GNOT (height 1838624, tx
  `d53979206b8062f3e4766af9fc4be9dfa95de5d4cbfd69a6f8a1a369bece7d79`).
- Loop penuh quest #1: hunter claim (height 1838627, tx
  `bd3db7d250b9211ccc0d26f600122c4d24e7a849d0b4277a3cee47c74048842a`),
  hunter submit proof (height 1838629, tx
  `a6ebb8b8ed332ca97a6611fc3198c8f8bc33a6775534c3ac6fb8c2ab4aa5a694`),
  poster approve (height 1838630, tx
  `707ba36c2a31bc202b3fe5c63e08fdc38d59ac5f383c808cc7732534c32543a6`) —
  escrow membayar hunter 2 GNOT.
- Terverifikasi live: #1 completed, #2–#3 open, escrow tersisa 2,5 GNOT,
  leaderboard hunter 1 completed / earned 2 GNOT, poster 3 posted /
  paid out 2 GNOT. Saldo hunter 5 → 6,956 GNOT (2 GNOT payout − gas).
- Sisa langkah manusia TIDAK berubah: upload video; submit DoraHacks
  sebelum 18 Des 08:00 WIB.

## Checklist langkah Ilham (urut)

1. ~~Faucet~~ SELESAI (agent): 300 GNOT masuk ke poster.
2. ~~Namespace~~ SELESAI: namespace alamat worker.
3. ~~Deploy~~ SELESAI (agent): addpkg mendarat dan package sudah di-enable
   approver chain 14 Des; realm LIVE.
4. ~~Seed quest~~ SELESAI (agent, 14 Des): 3 quest ter-seed, loop penuh
   claim/proof/approve/payout quest #1 selesai on-chain (lihat status di atas).
5. **Video** — upload docs/media/quest-ledger-demo.mp4 (YouTube
   unlisted/public), salin linknya.
6. **Submit DoraHacks** sebelum **18 Des 08:00 WIB**: project name, one-liner,
   description, repo link, live realm link, video link dari dokumen ini.
   Jangan tunggu hari terakhir.

## Catatan jujur untuk juri (sudah ada di README)

Approval adalah keputusan poster; poster yang menolak approve bisa menahan
pembayaran (escrow tetap terkunci, tidak bisa diambil balik setelah proof).
Roadmap retention: dispute window auto-release, kategori/search, hunter
profiles, milestone payouts, GRC20 rewards, notifikasi indexer.
