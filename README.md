# Quest Ledger

**An on-chain quest board with escrowed rewards, built as a single Gno realm.**

Post a quest, attach the reward, and the realm holds it in escrow. A hunter
claims the quest, submits proof of work, and gets paid the moment the poster
approves. No platform in the middle, no "trust me, I'll pay you later", no
spreadsheet of who owes whom.

> **Deployment status: LIVE on the Onyx testnet.**
> `https://onyx.testnets.gno.land/r/g1lr2e4eh6sausezzwj6u5py27rfpsre2w2ncuet/questledger`
>
> The `addpkg` transaction landed at height 1806008 (tx
> `b82c528f49b349ea342e8b57cdd234805432cf65d10723e5f61cb3221ac4a5fb`); the
> package was then parked under Onyx's *inert* code-submission policy until
> the chain's package approver enabled it (`MsgEnablePackage`). It is now
> enabled and answering `Render`. On 14 Dec 2026 the board was seeded and a
> full escrow loop was run end-to-end on-chain:
>
> | Step | Height | Tx |
> |---|---|---|
> | Post quest #1 (2 GNOT escrow) | 1838621 | `6c6e8f48f7f57263d2e776478df9929d3a1e4cfd7f3f225c50ca81669e141934` |
> | Post quest #2 (1.5 GNOT escrow) | 1838623 | `39d6142f6284a1b91b64b06252110b0ec11fb5bbba4c926dae4965259f3e212b` |
> | Post quest #3 (1 GNOT escrow) | 1838624 | `d53979206b8062f3e4766af9fc4be9dfa95de5d4cbfd69a6f8a1a369bece7d79` |
> | Hunter claims #1 | 1838627 | `bd3db7d250b9211ccc0d26f600122c4d24e7a849d0b4277a3cee47c74048842a` |
> | Hunter submits proof | 1838629 | `a6ebb8b8ed332ca97a6611fc3198c8f8bc33a6775534c3ac6fb8c2ab4aa5a694` |
> | Poster approves, escrow pays hunter | 1838630 | `707ba36c2a31bc202b3fe5c63e08fdc38d59ac5f383c808cc7732534c32543a6` |
>
> Verified live state after the loop: quest #1 `completed`, quests #2–#3
> `open`, 2.5 GNOT still in escrow, leaderboard shows the hunter with
> 1 completion / 2 GNOT earned and the poster with 3 posted / 2 GNOT paid
> out. Locally the realm is fully tested (`gno test`, 8/8 passing).

## The problem

Small bounties are everywhere — "fix this bug", "design a logo", "write the
docs", "test my app" — but paying for them is broken:

- **Posters** don't want to pay upfront for work that may never arrive.
- **Hunters** don't want to do work for a stranger who may never pay.
- Existing bounty platforms take a cut, need accounts and KYC, and keep the
  money and the reputation locked inside their own database.

Quest Ledger removes the middleman: the reward is escrowed by the realm
itself, the rules are enforced by code, and reputation (the leaderboards) is
public chain state anyone can read.

## How it works

```
Poster ──PostQuest + reward (-send)──▶  ┌─────────────┐
                                        │  ESCROW     │  reward locked
Hunter ──ClaimQuest──────────────────▶  │  in realm   │
Hunter ──SubmitProof(link)───────────▶  └──────┬──────┘
Poster ──ApproveQuest────────────────▶  reward pays hunter ✔
Poster ──RejectProof─────────────────▶  back to hunter to improve
Poster ──CancelQuest (while open)────▶  full refund
Poster ──ReclaimExpired (deadline)───▶  refund if no proof submitted
Hunter ──AbandonQuest────────────────▶  quest reopens for someone else
```

Fairness rules enforced by the realm:

- **No rugging the hunter.** Once a quest is claimed, the poster can no
  longer cancel it. Once proof is submitted, the poster cannot use the
  deadline to reclaim the escrow either.
- **No double-claims, no self-claims.** First hunter to claim owns the quest;
  the poster cannot claim their own quest.
- **No stranded coins.** Non-payable calls reject attached coins, and
  `PostQuest` requires a direct user call with exactly one positive ugnot
  reward before it reads the attached-coin envelope — so the escrowed amount
  is always real money that actually landed at the realm.
- **Effects before interaction.** State is settled before coins move, and
  every settled quest is terminal: double payment is impossible.

## Features

- 📌 **Post quests** with title, description, category, deadline (hours) and
  an escrowed ugnot reward
- ⚔️ **Claim / submit proof / approve / reject / abandon** full lifecycle
- ⏰ **Deadline reclaim** for posters when work never arrives
- 🏆 **Leaderboards** for top hunters (completed, earned) and top posters
  (posted, completed, paid out) — reputation that lives on-chain
- 🖥️ **Markdown board via `Render`** — fully usable from gnoweb with zero
  off-chain frontend: open quests, quest detail pages, leaderboards
- 🔍 **Public accounting** — `EscrowBalance()` vs `LiveEscrow()` lets anyone
  verify the realm always holds at least the sum of live rewards
- 🧪 **8 tests** covering payout, refund, double-claim rejection, rejection
  loops, abandon/reopen, deadline reclaim (including the submitted-proof
  protection) and Render routes

## Architecture

One realm, no external package dependencies — only the standard library
(`chain`, `chain/banker`, `chain/runtime/unsafe`, `strconv`, `strings`,
`time`). That keeps deployment a single `addpkg` with nothing to resolve.

```
tavern-board-gno/
├── realm/
│   ├── questledger.gno        # the realm: state, entry points, Render
│   ├── questledger_test.gno   # 8 tests, real banker/coin flows
│   └── gnomod.toml            # module path (edit namespace before deploy)
├── frontend/
│   └── index.html             # static landing page + interactive demo board
└── docs/
    └── VIDEO_SCRIPT.md        # 2-minute demo script
```

State is deliberately simple and deterministic: slices of quest/stat structs
with linear scans (boards are small; no map iteration, no surprises), and
insertion-sorted leaderboard copies. Input lengths and deadlines are capped
to bound spam and storage costs.

### Entry points

| Function | Who | What |
|---|---|---|
| `PostQuest(title, description, category, deadlineHours)` + `-send <reward>ugnot` | poster | pin a quest, escrow the reward, returns quest ID |
| `ClaimQuest(id)` | hunter | claim an open quest |
| `SubmitProof(id, proof)` | hunter | submit/resubmit proof link |
| `ApproveQuest(id)` | poster | pay the hunter from escrow |
| `RejectProof(id)` | poster | send proof back for improvement |
| `CancelQuest(id)` | poster | cancel an open quest, full refund |
| `AbandonQuest(id)` | hunter | give up, quest reopens |
| `ReclaimExpired(id)` | poster | refund after deadline if no proof submitted |
| `Render(path)` | anyone | `""` board · `all` · `quest/<id>` · `leaderboard` |
| `QuestCount()` / `OpenQuestCount()` / `EscrowBalance()` / `LiveEscrow()` / `GetQuest(id)` | anyone | read-only queries |

## Test it

Requires the Gno toolchain (v1.8.1 used for development):

```bash
# install gno + gnokey into ~/.gno/bin
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$PATH:$HOME/.gno/bin"

cd realm
gno fmt -w .
gno lint .
gno test -v .
```

Expected: **8/8 tests pass** (`TestPostClaimApprovePaysHunter`,
`TestCancelOpenQuestRefundsPoster`, `TestClaimGuards`,
`TestRejectThenResubmit`, `TestAbandonReopens`, `TestReclaimExpired`,
`TestPostRequiresReward`, `TestRenderRoutes`). The tests exercise the real
banker: escrow credits, hunter payout and poster refunds are asserted as
actual ugnot balance changes, and rejected calls are asserted as aborts.

> Note: the precompiled `gno` binary needs the source tree for stdlib
> resolution — if `gno test` complains about a missing `GNOROOT`, clone
> `github.com/gnolang/gno` at the matching tag and run with
> `GNOROOT=/path/to/gno gno test -v .`

## Deploy to the Onyx testnet

1. **Create a key** (skip if you already have one):

   ```bash
   gnokey add questledger
   gnokey list   # note your g1... address
   ```

2. **Get testnet ugnot** from the faucet: <https://faucet.gno.land> — paste
   your `g1...` address, select the Onyx testnet, complete the check.
   Deploys lock a storage deposit (100 ugnot/byte) plus gas, so request
   enough to cover a few hundred KB of code+state.

3. **Pick your namespace.** The realm ships with
   `gno.land/r/ilhamsyidiq/questledger` in `realm/gnomod.toml`. A named
   namespace must be registered on-chain first; the zero-setup option is your
   address namespace. If you use it, edit **both** places to match:
   - `realm/gnomod.toml` → `module = "gno.land/r/<your-g1-addr>/questledger"`
   - `realm/questledger_test.gno` → `const realmPath = "gno.land/r/<your-g1-addr>/questledger"`

4. **Deploy** (from the repo root):

   ```bash
   gnokey maketx addpkg \
     -pkgpath "gno.land/r/<your-g1-addr>/questledger" \
     -pkgdir ./realm \
     -gas-fee 5000ugnot -gas-wanted 5000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     questledger
   ```

   Wait a few seconds for the package to be enabled, then open
   `https://onyx.testnets.gno.land/r/<your-g1-addr>/questledger`.

5. **Try the full loop** (poster posts, hunter claims… use a second key for
   the hunter):

   ```bash
   # Post a quest with a 100000ugnot reward escrowed
   gnokey maketx call -pkgpath "gno.land/r/<your-g1-addr>/questledger" \
     -func PostQuest \
     -args "Write a haiku about Quest Ledger" \
     -args "Three lines, posted as proof link" \
     -args "writing" -args 48 \
     -send 100000ugnot \
     -gas-fee 2000ugnot -gas-wanted 2000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     questledger

   # Hunter claims quest #1, submits proof
   gnokey maketx call -pkgpath "gno.land/r/<your-g1-addr>/questledger" \
     -func ClaimQuest -args 1 \
     -gas-fee 2000ugnot -gas-wanted 2000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     hunter

   gnokey maketx call -pkgpath "gno.land/r/<your-g1-addr>/questledger" \
     -func SubmitProof -args 1 -args "https://example.com/my-haiku" \
     -gas-fee 2000ugnot -gas-wanted 2000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     hunter

   # Poster approves — escrow pays the hunter
   gnokey maketx call -pkgpath "gno.land/r/<your-g1-addr>/questledger" \
     -func ApproveQuest -args 1 \
     -gas-fee 2000ugnot -gas-wanted 2000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     questledger
   ```

   Refresh the realm page after each step: the board, quest status and
   leaderboard update from chain state.

## Frontend

`frontend/index.html` is a dependency-free static page: product explainer,
an interactive in-browser demo of the quest lifecycle (post → claim → proof
→ approve, with a mock escrow ledger), and links to the realm explorer.
Open it directly in a browser or host it anywhere static. It clearly labels
the realm as *pending deployment* until the live link is filled in — the
real product is the realm itself, usable from gnoweb with no frontend at all.

## Roadmap (retention)

- **Categories & search** in Render (filter board by category, sort by reward)
- **Hunter profiles** — per-address page with completed quests and earnings
- **Partial/milestone payouts** for bigger quests
- **Dispute window** — poster silence after proof submission auto-releases
  after N days, so hunters are never hostage to an absent poster
- **GRC20 rewards** alongside native ugnot
- **Notifications** via an indexer watching quest events (email/Telegram)
- **Seasonal leaderboards** with poster-funded prize pools to keep hunters
  coming back

## Known limitations (honest list)

- Approval is the poster's call: a poster who refuses to approve delivered
  work can stall payment (the escrow stays locked, they cannot take it back
  after proof submission — the dispute-window roadmap item fixes this).
- Linear scans over quests/stats: fine for a quest board, would move to an
  AVL tree at thousands of quests.
- Native ugnot rewards only in v1.

## License

MIT
