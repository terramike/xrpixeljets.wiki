## What is the JETS token?

[JETS/XRP](https://xmagnetic.org/dex/JETS%2BrHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e_XRP%2BXRP?network=mainnet&currency=JETS&issuer=rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e)

* **Code (human):** JETS
* **Currency hex (canonical ID):** `4A45545300000000000000000000000000000000`
* **Issuer (cold):** `rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e`
* **Hot payer (payout signer):** `rJz7ooSyXQKEiS5dSucEyjxz5t6Ewded6n`
* **Transfer fee:** 0% (subject to change later via AccountSet)
* **Issuer DefaultRipple:** ON
* **XRPL network:** Mainnet (`wss://xrplcluster.com`)
* **Identity rule:** Always treat the **currency hex** + **issuer** as the token’s identity.

At launch, JETS is **earned via gameplay** and **claimed** to your XRPL wallet from the game. Claims are sent on-ledger as a standard IOU Payment from the hot wallet to your address.



## Trustline (required to receive JETS)

Before you claim:

* **Issuer must be:** `rHz5qqAo57UnEsrMtw5croE4WnK3Z3J52e`
* **Currency hex must be:** `4A45545300000000000000000000000000000000`
* **Suggested limit:** `10,000,000` JETS

Use the in-game **Set Trustline** button. The UI hard-guards issuer + hex so you can’t set the wrong token. If you try to claim without a trustline, the server responds with `trustline_required`.



## Claiming JETS (on-ledger payout)

When you **Claim**, the server:

1. Verifies you’re within **cooldown** (`CLAIM_COOLDOWN_SEC`, currently **300s**).
2. Atomically **debits** your in-game JetFuel by the requested claim amount.
3. Sends an XRPL **IOU Payment** of JETS from `rJz7oo…` (hot) to your address (issuer/hex enforced).
4. On any failure, **refunds** the in-game debit and returns an error code.

**Common errors:**

* `trustline_required` → click **Set Trustline**, then try again.
* `insufficient_funds` → not enough JetFuel in your in-game balance.
* `cooldown` → wait until the timer elapses.
* `claim_failed` or `server_*` → transient; try again later.

**Note:** The game never recalculates prices/costs client-side; the **server is authoritative** and returns updated profile + balances after each action.



If something looks off:

* Ensure **Crossmark** is connected and the **trustline** is set.
* Verify your jet metadata displays (Main/Wing selection should change squad stats).
* Hard refresh with the latest `?v=` cache-buster.
* If claims fail, note the error code and try again after cooldown.