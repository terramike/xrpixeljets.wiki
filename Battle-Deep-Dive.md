# Battle Deep Dive — How Stats Drive the RPG

Welcome to the crunchy bits! This page explains how combat resolves, what every combat log line means, and which stats to stack for different strategies.

## The Combat Round (What happens each turn)

1. **Initiative (who swings first):**
   Your **Speed** vs the enemy’s Speed + a small random roll decides who acts first each turn. Higher Speed means you more often open the round.

2. **To-Hit check:**
   Your chance to land a strike is influenced by your **Hit** (upgrade) and **Speed**, versus the enemy’s **Dodge** (upgrade) and Speed. This rolls every time you attack. Misses do 0 damage and end your swing.

3. **Critical check:**
   If your hit lands, we roll for **Crit**. Higher **Crit** (upgrade) increases the chance that the hit becomes a critical.

4. **Damage calculation:**
   Base damage scales with your **Attack** (from your chosen Jets) versus the enemy’s **Defense**, plus a little variance. If Crit fires, damage is multiplied.

5. **Apply damage and update bars:**
   HP bars update and the round continues with the other side’s swing (unless someone hit 0 HP).

6. **Status line:**
   The log prints a summary line of both HP totals after the exchanges.

> Notes: Chances are kept within sensible bounds (you’ll never have truly 0%/100% in practice). Variance adds a little unpredictability so fights don’t feel identical.

## What each stat does

**From your Jets (metadata driven):**

* **Attack (a1–a9):** Raises your damage per hit. Bigger ‘aN’ = bigger base damage.
* **Speed (s1–s9):** Improves initiative odds and helps accuracy; also counters enemy dodge.
* **Defense (d1–d9):** Reduces incoming damage taken.

**From Mothership Upgrades (spend JetFuel in-game):**

* **Health:** Raises your max HP (survivability).
* **Energy Cap / Regen:** More actions over time (outside the single turn math, but crucial for staying in the loop).
* **Hit:** Raises your chance to land each strike.
* **Crit:** Raises your chance to score a critical hit.
* **Dodge:** Lowers enemy accuracy (they miss you more often).

## Reading the Combat Log (Line-by-line)

Below are the common lines you’ll see and what they mean for the math.

* **💥 You hit for N.**
  Your to-hit check succeeded and the crit check did **not** trigger.

  * Influenced by: your **Hit** vs enemy **Dodge** (accuracy), **Attack** vs enemy **Defense** (damage), plus variance.
  * If this number looks low repeatedly, stack **Attack** or reduce their damage with **Defense** (for your jets). If you’re missing a lot, invest in **Hit**/**Speed**.

* **✨ CRIT! N dmg**
  Your hit landed **and** the crit roll triggered. Damage is multiplied.

  * Influenced by: all of the above + **Crit**.
  * If you want big spikes, stack **Attack** on your Jets + **Crit** upgrade. Speed still helps you swing first and land those hits.

* **💢 Enemy hits for N.**
  Enemy’s swing landed. Your **Defense** (from your jets) tones this down.

  * If these keep chunking you: consider **Health** upgrades and choosing Jets with higher **Defense**. **Dodge** also helps them miss more often.

* **❌ You miss.** *(or equivalent “you missed” text)*
  Your to-hit check failed.

  * Counterplay: raise **Hit** and/or **Speed**; pick Jets with higher **Speed**. Enemy **Dodge** raises your miss chance, so bring more accuracy.

* **❌ Enemy misses.**
  Their to-hit failed.

  * Your **Dodge** upgrade (and Speed advantage) did work here.

* **❤️ You X/Y  |  👾 Enemy A/B**
  Status line after the exchange (you/enemy current HP over max HP).

  * If you’re making contact but the enemy HP barely moves, you need more **Attack** (and/or more Crit to spike through).
  * If your HP keeps falling faster than theirs, add **Health/Defense/Dodge**.

> You might also see text about who “goes first” implicitly: if your message shows your hit line before the enemy’s, your **Speed** likely won initiative that round.

## Stack-Path Cheat Sheet (When in doubt)

* **Early survival (learning missions):**

  * Boost **Health** (for cushion) and **Hit** (to see consistent connects).
  * Choose Jets with **Defense** if enemies feel spiky.

* **Consistent DPS (safe farm):**

  * **Hit** → consistent connects.
  * **Attack** → bigger non-crit damage.
  * Keep some **Speed** to open more often.

* **Burst DPS (finish fast):**

  * **Attack** + **Crit** (and enough **Hit** so crits actually land).
  * Speed helps you open first for lethal. Great vs low-HP targets.

* **Evasive tank (attrition wins):**

  * **Dodge** + **Defense** + **Health**.
  * Add **Regen/Energy Cap** to keep the turns flowing during longer fights.

* **Speed racer (tempo control):**

  * Stack **Speed** on your Jets.
  * Add **Hit** to convert that tempo into actual connects.
  * Sprinkle **Crit** if you want first-strike kills.

## Example Turn (Annotated)

```
💥 You hit for 7.
💢 Enemy hits for 5.
❤️ You 38/45  |  👾 Enemy 12/20
```

* Your **to-hit** passed, **crit** did not, damage = Attack vs Defense + variance → 7.
* Enemy returned fire for 5 after their own checks.
* Status shows you at 38/45 HP, enemy at 12/20 HP.

A Crit example:

```
✨ CRIT! 13 dmg
❌ Enemy misses.
❤️ You 45/45  |  👾 Enemy 7/20
```

* Your hit crit’d for a big spike (Crit chance fired).
* Enemy missed (your Dodge/Speed advantage).
* You’re untouched; enemy is hurting.

## Main vs Wing (Why selection matters)

* Your **Main** and **Wing** Jets both contribute to your squad profile.
* Swapping Jets changes your **Attack / Speed / Defense** mix immediately.
* If you’re missing often, try a **Speed-heavy** Jet in either Main or Wing and add **Hit** upgrades.
* If you’re taking too much damage, favor **Defense-heavy** Jets and stack **Health/Dodge** on the mothership.

## Troubleshooting What You See

* **“I keep missing.”**
  Raise **Hit**, consider a faster Jet (**Speed**), or fight lower-dodge enemies first.

* **“Crits never happen.”**
  Add **Crit** upgrade. Crit only rolls after a hit connects—if accuracy is low, fix **Hit** first.

* **“My damage feels tiny.”**
  Pick Jets with higher **Attack** (aN), and/or invest in **Crit** to punch through defense.

* **“Enemy always goes first.”**
  You’re losing initiative rolls—stack **Speed**.

* **“I die in 2–3 hits.”**
  Build **Health** and consider Jets with better **Defense**. Add **Dodge** to make enemies miss.

## TL;DR Build Recipes

* **Starter balanced:** Hit 2–3 → Health 2 → Attack 2 → Speed 2.
* **Glass cannon:** Hit 3 → Attack 4+ → Crit 2+ (maintain some Speed).
* **Bruiser:** Health 4+ → Defense-leaning Jets → Dodge 2.
* **Evasion:** Dodge 3–4 → Speed 3 → Hit 2 (for reliable pokes).

> Keep experimenting! Because initiative, hit, crit, and damage all roll each turn, small stat changes can meaningfully swing outcomes—especially in boss or wave-end fights.

---

If you notice a mismatch between your Jet’s metadata and in-game stats, refresh with the latest cache-buster and re-select Main/Wing. The game reads your NFT metadata directly (a1–a9, s1–s9, d1–d9) and clamps to 1–9 for fair tuning.
