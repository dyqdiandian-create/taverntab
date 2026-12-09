# Gnome Tavern Hackathon — submission checklist (TavernTab)

Hackathon: Gnome Tavern Hackathon by Gno.land, on DoraHacks.
Submission page: https://dorahacks.io/hackathon/gnome-tavern/detail
Deadline: **18 Dec 2026, 01:00 UTC (09:00 Beijing)**.
Prize pool: **US$40,000 in GNOT** ($10,000 upfront + up to $30,000
conditional retention). See README.md for the verified breakdown.

## 1. Human steps still required (in order)

1. **Faucet (user, in a browser):** open https://faucet.gno.land,
   solve the hCaptcha, and fund the deployer address below.
   The faucet is rate-limited per address; one request is enough for
   this small realm (storage deposit is ~100 ugnot/byte + gas).
   The subagent cannot solve captchas and must not create wallet keys
   for the user without instruction.
2. **Deploy (anyone with the funded key):** follow the deploy commands
   in README.md, then paste the live gnoweb link here.
3. **Public repo (user's GitHub):** push `~/workspace/wool/gnome-tavern/`
   to a new public repo (e.g. `taverntab`), paste the URL here.
4. **Demo video:** record a short screen capture of the live realm
   (gnoweb board + one `CreateTab` / `AddExpense` call), upload it
   (YouTube / Loom unlisted is fine), paste the link here.
5. **DoraHacks submit (user, in a browser):** open the submission page
   above, sign in, create the BUIDL with: project name `TavernTab`,
   short description, public repo URL, testnet deployment link,
   README, demo video link. Confirm the exact fields on the page at
   submit time — the page returns HTTP 405 to plain text fetchers,
   so its form fields could not be read in advance.
6. **If we win:** KYC before **22 Dec 2026** (deadline; late KYC delays
   payout). Payout 23–24 Dec, in GNOT. KYC is a user step.

## 2. Fill in as steps complete

- Deployer g1 address: _TBD (create with `gnokey add taverntab-deploy`)_
- Testnet deployment link: _TBD_
- Public repo URL: _TBD_
- Demo video URL: _TBD_
- DoraHacks BUIDL URL: _TBD_
- Submitted at (UTC): _TBD_

## 3. References (patterns borrowed, not copied)

- `counter` realm — gnolang/gno `examples/gno.land/r/demo/counter/`
- `profile` realm — crossing-function caller idiom
  (`cur.Previous().Address()`), avl state, `gno test` patterns
- `atomicswap` — `cur.Previous().IsUserCall()` guard idiom
  (not needed here: no coins move through this realm)
- Gno security guidance — `docs/resources/gno-security-guide.md`
  and `gno-interrealm.md` in gnolang/gno v1.8.1; user input in
  `Render()` is sanitized with `sanitize.InlineText`
  (`gno.land/p/nt/markdown/sanitize/v0`).
- Toolchain: gnolang/gno **v1.8.1**, Go 1.25.9.
  Local toolchain checkout: `~/workspace/tools/gno-1.8.1/`
  (Go at `~/workspace/tools/go/`).
- No "Gno" prefix in the project name, per the rules.
