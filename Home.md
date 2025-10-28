# XRPixel Jets Wiki – Home

Welcome to the XRPixel Jets wiki! This page is your launchpad for playing, earning, and collecting.

## TL;DR (Quick Start)

1. Install the **[Crossmark wallet](https://crossmark.io)** (Chrome extension).
2. Go to **[mykeygo.io/jets](https://mykeygo.io/jets)** and click **Connect**.
3. Click [**Set Trustline**](https://xmagnetic.org/dex/JETS%2BrHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e_XRP%2BXRP?network=mainnet&currency=JETS&issuer=rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e) to add the **JETS** token (issuer + hex enforced in UI).
4. **[Mint](https://xrp.cafe/collection/jets) or bring an XRPixel Jet NFT**, then pick **Main** and **Wing** jets.
5. Play missions → earn **JetFuel** (in-game).
6. When you’re ready, **Claim** to receive **on-ledger JETS** to your wallet.

> Distribution: **No presale. No airdrop. No staking.** At launch, the **only way to get JETS is to play the game and claim.**


## What is the JETS token?

* **Code (human):** JETS
* **Currency hex (canonical ID):** `4A45545300000000000000000000000000000000`
* **Issuer (cold):** `rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e`
* **Hot payer (payout signer):** `rJz7ooSyXQKEiS5dSucEyjxz5t6Ewded6n`
* **Transfer fee:** 0% (subject to change later via AccountSet)
* **Issuer DefaultRipple:** ON
* **XRPL network:** Mainnet (`wss://xrplcluster.com`)
* **Identity rule:** Always treat the **currency hex** + **issuer** as the token’s identity.

At launch, JETS is **earned via gameplay** and **claimed** to your XRPL wallet from the game. Claims are sent on-ledger as a standard IOU Payment from the hot wallet to your address.


## Wallets & Login (Crossmark)

* We support **Crossmark** for browser-based connect, sign-in, and transaction signing.
* **Auth keys policy:** **secp256k1 only** for login signatures. Ed25519 keys are not accepted for `/session/verify`.
* Never share your seed or secret. The **issuer keys stay offline**; the server only holds the **hot wallet seed** for payouts.

**Basic login flow:**

* Client → `POST /session/start` to receive a one-time nonce.
* Wallet signs `nonce||scope||ts||address` with **secp256k1**.
* Client → `POST /session/verify` returns a short-lived **JWT** (scope: `play,upgrade,claim`).


## Trustline (required to receive JETS)

Before you claim:

* **Issuer must be:** `rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e`
* **Currency hex must be:** `4A45545300000000000000000000000000000000`
* **Suggested limit:** `10,000,000` JETS

Use the in-game **Set Trustline** button. The UI hard-guards issuer + hex so you can’t set the wrong token. If you try to claim without a trustline, the server responds with `trustline_required`.


## Mint an XRPixel Jet (NFTs)

Own at least one XRPixel Jet (XLS-20 NFT) to unlock the full experience.
👉 **Mint page:** [Mint your JET](https://xrp.cafe/collection/jets)

You can play with defaults, but **owning Jets matters**: your NFT **metadata drives your in-game stats** and strategy.


## How metadata works in-game (why your Jet matters)

Each XRPixel Jet NFT carries gameplay traits in its JSON metadata:

* **Attack:** `a1…a9` (or “Attack” with value `aN`)
* **Speed:** `s1…s9` (or “Speed” with value `sN`)
* **Defense:** `d1…d9` (or “Defense” with value `dN`)
* **Optional:** `top_gun` / `bottom_gun` descriptors

![alt](https://cdn.xrp.cafe/cd9cd7f7f332-4c8b-b5fc-449140293160.webp)

**In the game:**

* You pick a **Main** jet and a **Wing** jet from your wallet NFTs.
* The game reads NFT metadata directly (IPFS-backed with resilient gateways).
* Stats are clamped to **1..9** and applied to your squad.
* If metadata is missing, a safe 1..9 fallback is derived—owning real, traited Jets is the best way to maximize performance.

> If you ever see all stats “stuck”, hard refresh with the latest cache-buster (we increment `?v=` on releases).


## Gameplay Loop (Missions → Rewards)

* **Turn-based combat** with retro SNES vibes.
* **Energy** and **regeneration** govern how often you can act.
* **Mothership Upgrades** (Health, Energy Cap, Regen, Hit, Crit, Dodge) increase survivability and output.
* **Main/Wing selection** changes your squad’s effective stats—mix and match Jets for different encounters.
* Finishing missions yields **JetFuel (in-game)**, shown in the HUD.


## Claiming JETS (on-ledger payout)

When you **Claim**, the server:

1. Verifies you’re within **cooldown** (`CLAIM_COOLDOWN_SEC`, currently **300s**).
2. Atomically **debits** your in-game JetFuel by the requested claim amount.
3. Sends an XRPL **IOU Payment** of JETS from `rJz7oo…` (hot) to your address (issuer/hex enforced).
4. On any failure, **refunds** the in-game debit and returns an error code.

**Common errors:**

* `trustline_required` → click [**Set Trustline**, then try again. ](https://xmagnetic.org/dex/JETS%2BrHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e_XRP%2BXRP?network=mainnet&currency=JETS&issuer=rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e)
* `insufficient_funds` → not enough JetFuel in your in-game balance.
* `cooldown` → wait until the timer elapses.
* `claim_failed` or `server_*` → transient; try again later.

**Note:** The game never recalculates prices/costs client-side; the **server is authoritative** and returns updated profile + balances after each action.


## Where to play & APIs

* **Game:** [https://mykeygo.io/jets](https://mykeygo.io/jets)
* **API base:** [https://xrpixeljets.onrender.com/](https://xrpixeljets.onrender.com)
* **Stable endpoints:**

  * `POST /session/start`
  * `POST /session/verify`
  * `GET /config` (issuer, currency hex, network)
  * `GET /ms/costs?econScale=0.10`
  * `POST /ms/upgrade`
  * `POST /claim/start` (errors: `trustline_required`, `insufficient_funds`, `cooldown`, `claim_failed`, `server_*`)

**Cache-busters** (bump each deploy):
`/jets/js/auth-claim.js?v=2025-10-26rel1`
`/jets/js/main.js?v=2025-10-26rel1`
`/jets/js/serverApi.js?v=2025-10-26rel1`
`/jets/js/wallet-xrpl.js?v=2025-10-26rel1`


## Safety & Best Practices

* Always verify **issuer** and **currency hex** before trusting any token named “JETS”.
* Never share your seed, secret, or family seed. Use **Crossmark** to sign.
* Our issuer uses **DefaultRipple ON**; do not blackhole issuer until production is fully stable.
* The gameplay loop is never blocked by payout errors; failures are logged to the HUD with clear codes.


## Roadmap Notes

* Outside the game, we plan to let you **spend on-ledger JETS** to purchase NFTs or redemptions via a simple “JETS Pay” flow (optional, separate from the game economy).
* For now, remember: **earn by playing → claim to wallet**. That’s the core loop.


## Need help?

If something looks off:

* Ensure **Crossmark** is connected and the **trustline** is set.
* Verify your jet metadata displays (Main/Wing selection should change squad stats).
* Hard refresh with the latest `?v=` cache-buster.
* If claims fail, note the error code and try again after cooldown.