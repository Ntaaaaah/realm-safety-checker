# Realm Safety Checker — Tavern Notice Board

Check a Gno.land realm before you interact with it. Paste a realm path, read a
heuristic risk score with plain-language reasons, then pin the check on-chain
so the next traveller sees it on the public notice board.

Built for the **Gnome Tavern** hackathon (DoraHacks × Gno.land).
Deadline: 18 Dec 2026, 08:00 WIB.

> A score is a signal from reading public source. It is **not an audit** and
> **not a guarantee**. Always read the code before sending funds.

## How it works

1. **Fetch** — the web checker reads public realm source from the Onyx testnet
   RPC (`vm/qfile` via `abci_query`). Paste-source and built-in samples work
   offline with identical scoring.
2. **Score** — transparent heuristics, every deduction listed:
   coin-moving code, `unsafe` imports, unguarded owner/admin powers, loops
   over stored state, panic-heavy entry points, missing `Render`.
   Caller-identity checks (`cur.Previous().Address()`) add points back.
   Verdict stamp: **SAFE** (75+), **CAUTION** (45–74), **DANGER** (<45).
3. **Pin** — anyone can record a check in the registry realm
   (`RecordCheck`), append-only, with reporter address. The registry proves
   a check was pinned; it does not prove the score is correct.

## Layout

- `realm/` — Gnolang registry realm (`registry.gno`, tests in `registry_test.gno`)
- `web/index.html` — tavern notice-board checker (single file, no build step)
- `screenshots/` — checker screenshots (SAFE / CAUTION / DANGER samples)

## Run locally

```bash
# Realm tests (Gno toolchain v1.8.x)
cd realm && gno test -v .

# Web checker: open web/index.html in a browser, or serve it
python3 -m http.server -d web 8080
```

## Deploy to Onyx testnet

Network: chain `onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`,
faucet https://faucet.gno.land (hCaptcha), explorer https://onyx.testnets.gno.land

Deploy key address: `g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz`
Registry path: `gno.land/r/g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz/realmsafetychecker`

```bash
# 1. Fund the deploy address from the faucet (select Onyx testnet)
# 2. Verify balance
gnokey query bank/balances/g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz \
  -remote https://rpc.onyx.testnets.gno.land:443
# 3. Deploy
gnokey maketx addpkg \
  -pkgpath "gno.land/r/g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz/realmsafetychecker" \
  -pkgdir realm \
  -gas-fee 20000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 gnome-deploy
# 4. Pin the first check + view the board
#    https://onyx.testnets.gno.land/r/g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz/realmsafetychecker
```

Status: **live on Onyx — deployed 13 Dec 2026 (tx V5XQQLMfjrLZzdwuMGeo0Hs09XUAiSiKa3xUpZJSwXs=, height 1825081), GPAS-enabled and verified 14 Dec 2026. First check pinned 14 Dec 2026 (tx QqBWIOlr2qDothBOa+0OE6fopM/sxxCbATlfTN7gIIo=, height 1839438): the registry checked itself, SAFE 76/100. Render board: https://onyx.testnets.gno.land/r/g1e060q546vzktz4vjgk0augkh79kfh5pce6azgz/realmsafetychecker** Note: package name must match path element, so path is `realmsafetychecker` (no hyphens).

## Demo video plan (75s)

Hook → scan a red-flag sample (DANGER stamp + reasons) → scan a harmless
realm (SAFE) → pin the check on-chain → registry board → "not an audit" close.
