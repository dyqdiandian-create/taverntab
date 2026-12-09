# TavernTab — a shared tab ledger on Gno.land

Entry for the **Gnome Tavern Hackathon** (Gno.land x DoraHacks,
23 Nov – 18 Dec 2026).

## What it is

TavernTab is a shared tab / expense ledger for a group of friends
drinking (or eating) together — the kind of thing a tavern table
actually needs.

- **Create a tab** — the creator becomes the first member.
- **Join a tab** — friends join under a display name.
- **Record an expense** — any member records who paid, what for, and
  how much. The realm splits it equally across the current members
  and tracks every member's net balance (paid minus share).
- **Close a tab** — only the creator can close it; history is kept.
- **Read the board** — `Render()` serves a Markdown board on gnoweb:
  members, balances and expenses per tab.

Positive net balance means the tab owes that member; negative means
the member owes the tab. The books always balance exactly: any
remainder from the integer split is charged to the payer.

## What it is not

**No coins ever move through this realm and nothing is held in
escrow.** Amounts are accounting records in ugnot
(1 GNOT = 1,000,000 ugnot); settlement happens off-chain. That keeps
the realm small, auditable, and free of custody risk.

## Realm API

All state-changing functions are crossing functions (`cur realm`);
the caller is identified with `cur.Previous().Address()`.

| Function | Description |
|---|---|
| `CreateTab(cur realm, name string, memberName string) int` | Open a tab; returns the tab id |
| `JoinTab(cur realm, tabID int, name string)` | Join an open tab |
| `AddExpense(cur realm, tabID int, desc string, amount int64) int` | Record an expense in ugnot; returns the expense id |
| `CloseTab(cur realm, tabID int)` | Close a tab (creator only) |
| `NumTabs() int` | Number of tabs |
| `TabInfo(tabID int) (name, creator, open, members, expenses)` | Tab summary |
| `Balance(tabID int, member address) (int64, bool)` | Net balance in ugnot |
| `MemberName(tabID int, member address) (string, bool)` | Member display name |
| `NumExpenses(tabID int) int` | Number of expenses on a tab |
| `Render(path string) string` | Markdown board (`""` = list, `"/<id>"` = tab detail) |

Rules enforced on-chain (violations panic and abort the transaction):
names 1–64 / 1–32 / 1–120 chars, expense 1–1,000,000,000,000 ugnot,
only members can add expenses, only the creator can close a tab,
no joins/expenses on a closed tab, no double-joining.

## Project layout

```text
taverntab/
  taverntab.gno       # the realm: tabs, members, expenses, balances
  render.gno          # gnoweb Markdown board (user input sanitized)
  taverntab_test.gno  # 4 tests: split math, close, render, formatting
  gnomod.toml         # module gno.land/r/taverntab (see Deploy below)
```

## Run the tests

Toolchain: Gno **v1.8.1** (`gno`, `gnokey`, `gnodev`).

```sh
# from this repo root, with GNOROOT pointing at a v1.8.1 checkout:
export GNOROOT=$HOME/workspace/tools/gno-1.8.1
export PATH=$GNOROOT/bin:$PATH
cd taverntab
gno fmt .        # check formatting
gno lint .       # 0 issues expected
gno test -v .    # tests must all pass
```

Test results on 2026-12-09 (this machine, Gno v1.8.1):
`gno test` — **4/4 PASS** (see `TEST-RESULTS.md`).
`gno lint` — **0 issues**. `gno fmt` — clean.

## Try it locally

```sh
cd taverntab
gnodev .   # local devnet with hot reload + pre-funded keys
# open http://127.0.0.1:8888/r/taverntab (verified 2026-12-09)
```

## Deploy to the Onyx testnet (not done yet — see Status)

Chain id `onyx-1`, RPC `https://rpc.latest.testnets.gno.land:443`,
faucet `https://faucet.gno.land` (hCaptcha — must be solved by a human
in a browser; see `SUBMISSION.md`).

```sh
gnokey add taverntab-deploy          # save the 24-word mnemonic safely
gnokey list                          # copy the g1... address
# fund it at https://faucet.gno.land, then check:
gnokey query bank/balances/<g1-address> -remote https://rpc.latest.testnets.gno.land:443

# point the module at the deployer address, then deploy:
#   gnomod.toml: module = "gno.land/r/<g1-address>/taverntab"
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<g1-address>/taverntab" -pkgdir ./taverntab \
  -gas-fee 20000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  taverntab-deploy
# view at https://latest.testnets.gno.land/r/<g1-address>/taverntab
```

## Hackathon facts (verified 2026-12-09)

- **Prize pool: US$40,000, paid in GNOT** at market price on delivery
  (USDC equivalent if legally required). Originally $20,000; DoraHacks
  added $20,000 on 2026-12-04, bringing the total to $40,000.
  Upfront $10,000 across 16 projects (1st $2,000, 2nd $1,000,
  14 Builder Awards $500 each; one project wins one upfront prize).
  Retention up to $30,000 more is **conditional, not guaranteed**:
  up to 1x the upfront prize at month 3 and up to 2x at month 6,
  for winners who keep shipping (live on mainnet, monthly releases,
  user/tx/community thresholds, public updates).
- **Submissions close 18 Dec 2026, 01:00 UTC** (09:00 Beijing).
  Judging 18–21 Dec; winners + KYC 21 Dec (KYC deadline 22 Dec);
  payout 23–24 Dec. Winners must complete KYC before payout.
- **Requirements:** live deployment on the Gno.land testnet with link,
  public code repo with a genuine Gno realm/package, README, demo video,
  project name without the "Gno" prefix.
- **Judging:** technical quality 40%, user appeal 20%, creativity 20%,
  documentation & demo 20%.
- **Eligibility:** 18+ (or age of majority), worldwide except sanctioned /
  restricted jurisdictions. No equity, IP assignment or exclusivity.
  Builders may stay pseudonymous; identity checks apply only to
  winners, before payout.
- **Submit at:** https://dorahacks.io/hackathon/gnome-tavern/detail
  (the page returns HTTP 405 to plain text fetchers; open it in a
  browser to submit. The prize/deadline facts above were cross-checked
  against DevGrants Daily, CompeteHub, Hack123 and the DoraHacks
  2026-12-04 announcement of the +$20,000 pool increase.)

## AI disclosure

This entry was built with AI assistance (Muse, an AI agent) under the
direction of the submitter. The code, tests and docs are original work
for this hackathon. Patterns follow the public Gno examples
(`counter`, `profile`, `atomicswap`) in the gnolang/gno repository,
cited in `SUBMISSION.md`. No AI ban was found in the published
Gnome Tavern rules; this disclosure is included for transparency.

## Status (2026-12-09)

- [x] Realm written, tested locally (`gno test` 4/4 PASS, `gno lint` 0 issues)
- [x] Testnet deployment — done 2026-12-09 19:59 CST: https://latest.testnets.gno.land/r/g1fg8pj5hejkpjufv5s0fh9tsgwh428ezwuwzfq4/taverntab (tx +4ZbbiaLECFuGGnmwnjt8+Ces1utbLtqTLgg986qPiM=, height 1734126; gas-wanted 22,000,000, gas-fee 30,000ugnot; balance left 99.97 GNOT). Deploy notes: stock gnokey ignores proxy env (custom DialContext dials direct) — used patched binary ~/workspace/tools/gnokey-patched (proxy-aware transport); faucet 100 GNOT verified on-chain before deploy.
- [x] Public GitHub repo push — done 2026-12-09 19:32 CST: https://github.com/dyqdiandian-create/taverntab (public, commit 9352e27)
- [ ] Demo video — needs a live deployment to record
- [ ] DoraHacks submission — needs the deployment link + repo + video

## License

MIT.
