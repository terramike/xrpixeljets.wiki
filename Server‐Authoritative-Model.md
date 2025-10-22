# Server-Authoritative Model

## Why
Prevents client spoofing of balances, upgrades, and rewards.

## Key Endpoints (Render)
- `POST /session/start` → `{ address }` → returns `{ nonce }`
- `GET /profile` → authoritative:
  ```json
  { "ms": { "base","level","current" }, "pct": { "hit","crit","dodge" }, "jetFuel", "energy", "energyCap", "unlockedLevel" }
  ```
- `GET /ms/costs` → next upgrade costs + current levels
- `POST /ms/upgrade` → queue desired deltas; server applies what you can afford; returns `{ applied, spent, profile }`
- `POST /battle/start` → deducts energy (−10), returns `{ ok, energy }`
- `POST /battle/turn` → −1 energy, `{ ok, energy }`
- `POST /battle/finish` → `{ victory, wave, jf, energyReward }` and updated `{ ok, profile }`

> Client never writes balances directly—only requests; the server decides truth.
