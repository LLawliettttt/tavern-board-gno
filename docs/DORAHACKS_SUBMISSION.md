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
- Live realm: https://onyx.testnets.gno.land/r/g1lr2e4eh6sausezzwj6u5py27rfpsre2w2ncuet/questledger (namespace worker address; deploy pending faucet funding - see status below)
- Demo video file: docs/media/quest-ledger-demo.mp4 (113s, in repo; upload link to fill in)

## Tech

Gno realm (single package, stdlib only: chain, chain/banker,
chain/runtime/unsafe, strconv, strings, time), Markdown Render UI, static
HTML landing/demo page. Tests: `gno test` 8/8 PASS, `gno fmt` + `gno lint` clean.

## Status 12 Des 2026 (dikerjakan agent)

- Worker keys dibuat agent: poster `g1lr2e4eh6sausezzwj6u5py27rfpsre2w2ncuet`, hunter `g19pge9fypa4ld265u32fqgu78w37qr34t608cj4` (keystore lokal agent, bukan akun Ilham).
- Namespace realm sudah diset ke alamat worker di gnomod.toml + test, retest 8/8 PASS, ter-push.
- Video demo 113 detik jadi: docs/media/quest-ledger-demo.mp4.
- MENTOK: faucet Onyx (faucet.gno.land) wajib hCaptcha/GitHub OAuth; agent tidak bisa melewatinya. Saldo worker masih 0, deploy+seed menunggu funding.
- Sisa langkah manusia seminimal mungkin: selesaikan hCaptcha faucet untuk alamat poster di atas (pilih Onyx, amount terbesar), lalu agent deploy+seed; upload video; submit DoraHacks.

## Checklist langkah Ilham (urut)

1. **Faucet** — buat key kalau belum ada (`gnokey add questledger`, catat alamat
   `g1...`), lalu minta testnet ugnot di https://faucet.gno.land (pilih Onyx,
   selesaikan hCaptcha). Minta cukup untuk storage deposit deploy + gas.
2. **Namespace** — pakai namespace alamat sendiri (zero-setup): edit
   `realm/gnomod.toml` dan `realm/questledger_test.gno` `realmPath` menjadi
   `gno.land/r/<g1-addr>/questledger`. Perintah persis ada di README bagian
   "Deploy to the Onyx testnet".
3. **Deploy** — jalankan `gnokey maketx addpkg` dari README, tunggu package
   enabled, buka `https://onyx.testnets.gno.land/r/<g1-addr>/questledger`.
4. **Seed quest** — post 2–3 quest contoh dengan reward kecil (perintah
   PostQuest di README), claim + proof + approve satu quest memakai key kedua
   (`hunter`) supaya board dan leaderboard tidak kosong saat dinilai.
5. **Video** — rekam demo ≤2 menit mengikuti docs/VIDEO_SCRIPT.md, upload
   (YouTube unlisted/public), salin linknya.
6. **Submit DoraHacks** sebelum **18 Des 08:00 WIB**: project name, one-liner,
   description, repo link, live realm link, video link dari dokumen ini.
   Jangan tunggu hari terakhir — sisakan buffer untuk faucet/deploy yang macet.

## Catatan jujur untuk juri (sudah ada di README)

Approval adalah keputusan poster; poster yang menolak approve bisa menahan
pembayaran (escrow tetap terkunci, tidak bisa diambil balik setelah proof).
Roadmap retention: dispute window auto-release, kategori/search, hunter
profiles, milestone payouts, GRC20 rewards, notifikasi indexer.
