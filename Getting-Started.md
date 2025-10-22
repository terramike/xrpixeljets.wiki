# Getting Started

## Prerequisites
- **XRPL Address** with XRPixel Jets NFTs (Taxon 200) — optional for first try
- Stable connection; the game is static-hosted on WordPress; server API on Render.

## Load Your Jets
1. Click **Connect Wallet (Read-only)**.
2. Enter your XRPL **classic address** (starts with `r...`).
3. The game pulls your NFTs and filters by **Taxon 200**.
4. Your Jets appear with rolled stats (Attack/Speed/Defense) and **top_gun / bottom_gun**.

> If you don’t have Jets yet, use **Mock Wallet** to try the loop.

## Form Your Squad
- Choose **Main** Jet (required).
- Choose **Wingman** (optional). Synergy applies:
  - `top_gun` and `bottom_gun` pairings can influence **Hit%**, **Crit%**, and damage flow.

## Start Farming
- Pick **Mission 1–5** (hand-tuned) or **Wave 6+** (auto-scaling).
- Press **Start** → each **Next Turn** consumes **Energy** and processes initiative, hit/miss, crits, and defense.
- Victory grants **JetFuel** + small **Energy** rewards.

## Upgrade Mothership
Open **Mothership Upgrades**:
- **Base/Level/Current** stats tracked server-side.
- Spend **JetFuel** on:
  - **HP**, **Energy Cap**, **Regen/min**
  - **Hit%**, **Crit%**, **Dodge%**

> Upgrades are applied only if you can afford them; server returns `applied`, `spent`, and your updated `profile`.
