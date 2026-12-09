# TavernTab — local verification results (2026-12-09)

Toolchain: gnolang/gno **v1.8.1** (official release binaries),
Go 1.25.9 toolchain. Checkout: `~/workspace/tools/gno-1.8.1/`.

## `gno test` — 4/4 PASS

Run from a copy of `taverntab/` inside the checkout
(`examples/gno.land/r/taverntab`, the standard `gno test` layout —
running it in place tries to download `gno.land/p/...` from the
network instead of resolving them from GNOROOT):

```text
=== RUN   TestCreateJoinAndSplit
--- PASS: TestCreateJoinAndSplit (0.00s)   GAS:  3514623
=== RUN   TestCloseTab
--- PASS: TestCloseTab (0.00s)             GAS:   543931
=== RUN   TestRender
--- PASS: TestRender (0.00s)               GAS: 23072123
=== RUN   TestFormatAmount
--- PASS: TestFormatAmount (0.00s)         GAS:   587326
ok      . 	2.20s
```

What the tests cover: full happy path (create → join x2 → two
expenses, split math 900/3 and 1000/3 with remainder to payer,
balances +267 / +366 / -633 summing to zero), creator-only close,
Render home + detail pages (incl. unknown-tab / garbage-path handling),
ugnot → GNOT formatting.

One fix during verification: the test first expected `0.300000 GNOT`
for a 300-ugnot net; the correct value is `0.000300 GNOT`
(1 GNOT = 1,000,000 ugnot). The realm was right, the test was wrong.

## `gno lint` — 0 issues; `gno fmt -diff` — clean

## `gnodev` smoke test — PASS

`gnodev .` booted a local devnet; gnoweb served the realm at
`http://127.0.0.1:8888/r/taverntab` with the Render() title
"TavernTab — shared tabs, settled on-chain" and the correct
description. Node ready in ~14.6s on this VM.

## NOT done (blocked, see SUBMISSION.md)

- Onyx testnet deployment — faucet needs a human-solved hCaptcha.
- Public GitHub repo push — needs the user's GitHub account.
- Demo video — needs a live deployment to record.
- DoraHacks submission — needs deployment link + repo + video.
