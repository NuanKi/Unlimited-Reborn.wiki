# Welcome to the Unlimited-Reborn Wiki!

**Un-Limited Reborn** removes RimWorld’s built-in caps on certain **stats** and **Pawn Capacity-based stat scaling**, letting bionics, genes, hediffs, and other bonuses keep scaling beyond vanilla ceilings.

This Wiki documents **all mod settings**, split into:
- **Normal settings** (safe defaults): **RemoveMaxValue** + **RemoveLimit**
- **Advanced settings** (optional / can get extreme): **Unlimited PostProcessCurves** + **Change Skill Need Factors** + **Pruning Connection Strength**

---

## Quick navigation
- [Settings overview](#settings-overview)
- [Normal settings: what gets uncapped?](#normal-settings-what-gets-uncapped)
- [Patched stats (normal settings)](#patched-stats-normal-settings)
- [Advanced settings](#advanced-settings)
- [Technical notes](#technical-notes-how-the-mod-works)

---

## Settings overview

| Setting | What it changes | Patch type |
|---|---|---|
| **RemoveMaxValue** | Removes a stat’s defined **maximum value** (`maxValue`) so it can exceed its vanilla ceiling. | `Reborn_RemoveMaxValue` |
| **RemoveLimit** | Removes the **Max caps on Pawn Capacities used by stats** (CapacityFactors / CapacityOffsets), so enhanced Pawn Capacities can keep improving the stat. | `Reborn_RemoveLimit` |
| **Unlimited PostProcessCurves** | Extends a stat’s **PostProcessCurve** (a curve applied after all other calculations). | `Reborn_UnlimitedPostProcess` |
| **Change Skill Need Factors** | Switches selected stats from vanilla “0–20 list scaling” to **linear scaling** (base + bonus per level), enabling scaling past 20. | `Reborn_SkillNeedFactors` |
| **Pruning Connection Strength** | Changes the **base connection gain per hour** while pruning Gauranlen trees (adjustable mid-save). | `Reborn_DoublePruning` |

> Normal settings are the recommended defaults.  
> Advanced settings are optional and can create extreme values if pushed too far.

---

## Normal Settings: What gets uncapped?

### 1) `maxValue` (Stat Maximum)
Some stats define a **maximum allowed value** (`maxValue`). In vanilla, once you hit that ceiling, stacking more bonuses won’t increase the final stat any further.

**RemoveMaxValue** removes or raises that ceiling so the stat can continue scaling beyond the vanilla maximum.

Helpful reference:
- Stat system overview — https://rimworldwiki.com/wiki/Stat
- “Stat Maximum” values list — https://rimworldwiki.com/wiki/Property:Stat_Maximum

---

### 2) `limit` (Pawn Capacity “Max” inside stats)
Many pawn stats are influenced by **Pawn Capacities** (Manipulation, Sight, Hearing, etc.). In the stat definition, the CapacityFactors / CapacityOffsets can have a **Max** value — meaning *even if a Pawn Capacity becomes superhuman*, its effect on that stat stops improving past that Max.

**RemoveLimit** removes those Pawn Capacity **Max** caps (where present), so enhanced Pawn Capacities can keep improving the stat.

Example of the kind of cap being removed: some stats list capacity factors like “Sight … Max: 100%”.

---

## Patched Stats (Normal Settings)

Legend:
- **🧱 MaxValue** = `maxValue` (Stat Maximum) uncapped
- **🔓 Limit** = Pawn Capacity “Max” inside stats removed
- **🧱🔓 Both** = both behaviors apply

> Tip: the sections below are collapsible so the Home page stays readable.

---

<details>
<summary><strong>Apparel</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **ArmorRatingBase** | 🧱 | Base armor rating scaling used in armor calculations; removing the max allows armor-related values to exceed vanilla ceilings. |

Armor reference: https://rimworldwiki.com/wiki/Armor_-_Sharp

</details>

---

<details>
<summary><strong>Combat</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **MeleeHitChance** | 🔓 | Base chance to hit a target in melee (before the target’s dodge resolves the outcome). |
| **MeleeDodgeChance** | 🧱🔓 | Chance to dodge an incoming melee attack; vanilla includes a maximum allowed value for the stat. |
| **ShootingAccuracyPawn** | 🔓 | Pawn ranged accuracy stat used in pawn combat calculations (uncapping allows further scaling from Pawn Capacities where limited). |
| **MortarMissRadiusFactor** | 🔓 | Multiplier on a pawn’s mortar miss radius; lower = more accurate shells. |

Refs:
- https://rimworldwiki.com/wiki/Melee_Hit_Chance
- https://rimworldwiki.com/wiki/Melee_Dodge_Chance
- https://rimworldwiki.com/wiki/Mortar_Miss_Radius_Multiplier

</details>

---

<details>
<summary><strong>General</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **ForagedNutritionPerDay** | 🔓 | How much nutrition the pawn forages per day while traveling in a caravan (the “Foraged Food Amount” stat). |
| **PainShockThreshold** | 🧱 | Pain level at which the pawn is downed from pain shock (higher = harder to down via pain). |

Refs:
- https://rimworldwiki.com/wiki/Foraged_Food_Amount
- https://rimworldwiki.com/wiki/Pain_Shock_Threshold

</details>

---

<details>
<summary><strong>Social</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **NegotiationAbility** | 🔓 | How effective the pawn is in negotiations (trade/prisoner interactions depending on context). |
| **ArrestSuccessChance** | 🧱🔓 | Chance an arrest attempt succeeds; removing max/limits allows higher scaling from bonuses and Pawn Capacities. |
| **TradePriceImprovement** | 🧱🔓 | Improves buy/sell prices during trade; uncapping allows extreme trade specialists. |
| **SocialImpact** | 🔓 | How strongly the pawn influences others socially (recruitment, social roles, etc.). |
| **TameAnimalChance** | 🔓 | Base chance the pawn successfully tames an animal per attempt (wildness still matters). |
| **TrainAnimalChance** | 🔓 | Base chance the pawn successfully trains an animal per attempt. |

Refs:
- https://rimworldwiki.com/wiki/Negotiation_Ability
- https://rimworldwiki.com/wiki/Arrest_Success_Chance
- https://rimworldwiki.com/wiki/Trade_Price_Improvement
- https://rimworldwiki.com/wiki/Social_Impact
- https://rimworldwiki.com/wiki/Tame_Animal_Chance
- https://rimworldwiki.com/wiki/Train_Animal_Chance

</details>

---

<details>
<summary><strong>Work: General</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **MiningSpeed** | 🔓 | Speed at which the pawn mines walls/rocks. |
| **DeepDrillingSpeed** | 🔓 | Speed at which the pawn uses a deep drill to extract resources. |
| **MiningYield** | 🧱🔓 | Amount of resources produced by mining (beyond vanilla yield caps). |
| **SmoothingSpeed** | 🔓 | Speed multiplier for smoothing stone floors/walls. |
| **IntellectualSkillBase** | 🔓 | A helper/base component used in certain work/stat calculations tied to Intellectual-based work stats (mostly internal/hidden). |
| **AnimalGatherSpeed** | 🔓 | Speed at which animal products are gathered (e.g., shearing/milking jobs). |
| **AnimalGatherYield** | 🧱🔓 | Amount of product gathered from animals (where yield is affected). |
| **PlantWorkSpeed** | 🔓 | Speed at which the pawn performs plant work (sow/cut/harvest actions). |
| **PlantHarvestYield** | 🧱🔓 | Amount of product harvested from plants (beyond vanilla caps). |
| **DrugHarvestYield** | 🧱 | Amount of product harvested from drug crops (beyond vanilla caps). |
| **ConstructionSpeed** | 🔓 | Speed at which the pawn builds and repairs structures. |
| **ConstructSuccessChance** | 🧱🔓 | Chance construction attempts succeed (reduces “botches”); uncapping allows higher than vanilla. |
| **FixBrokenDownBuildingSuccessChance** | 🧱🔓 | Repair success chance for broken-down buildings (beyond vanilla caps). |
| **ReadingSpeed** | 🔓 | Multiplier for how fast the pawn reads (books/reading actions). |

Refs:
- https://rimworldwiki.com/wiki/Mining_Speed
- https://rimworldwiki.com/wiki/Deep_Drilling_Speed
- https://rimworldwiki.com/wiki/Mining_Yield
- https://rimworldwiki.com/wiki/Smoothing_Speed
- https://rimworldwiki.com/wiki/Animal_Gather_Yield
- https://rimworldwiki.com/wiki/Plant_Harvest_Yield
- https://rimworldwiki.com/wiki/Drug_Crop_Harvest_Yield
- https://rimworldwiki.com/wiki/Construction_Speed
- https://rimworldwiki.com/wiki/Construct_Success_Chance
- https://rimworldwiki.com/wiki/Repair_Success_Chance
- https://rimworldwiki.com/wiki/Reading_Speed

</details>

---

<details>
<summary><strong>Work: Medical</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **MedicalTendSpeed** | 🔓 | Speed at which the pawn tends wounds/illnesses. |
| **MedicalTendQuality** | 🔓 | Base quality of tending produced when treating wounds/illnesses. |
| **MedicalOperationSpeed** | 🔓 | Speed at which the pawn performs medical operations/surgeries. |
| **MedicalSurgerySuccessChance** | 🔓 | Base chance a surgery succeeds (other factors still apply). |

Refs:
- https://rimworldwiki.com/wiki/Medical_Tend_Speed
- https://rimworldwiki.com/wiki/Medical_Tend_Quality
- https://rimworldwiki.com/wiki/Medical_Operation_Speed
- https://rimworldwiki.com/wiki/Medical_Surgery_Success_Chance

</details>

---

<details>
<summary><strong>Work: Recipes / Production</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **SmeltingSpeed** | 🔓 | Speed at which the pawn smelts items (e.g., slag, recycling). |
| **GeneralLaborSpeed** | 🔓 | Speed for general labor tasks (stonecutting, smelting, some crafting-like work, etc.). |
| **DrugSynthesisSpeed** | 🔓 | Speed to synthesize complex drugs at the drug lab. |
| **CookSpeed** | 🔓 | Speed to cook meals. |
| **DrugCookingSpeed** | 🔓 | Speed to brew tea/beer and make simple drug products (e.g., smokeleaf joints). |
| **ButcherySpeedBase** | 🔓 | Work speed for the **butcher** job and **mechanoid dismantling** (faster processing for both). |
| **ButcheryEfficiencyBase** | 🧱🔓 | Yield/efficiency for **butchering** (meat/leather) and **mechanoid dismantling** (recovered materials). Uncapped so extreme bonuses keep scaling. |

Refs:
- https://rimworldwiki.com/wiki/Smelting_Speed
- https://rimworldwiki.com/wiki/General_Labor_Speed
- https://rimworldwiki.com/wiki/Drug_Synthesis_Speed
- https://rimworldwiki.com/wiki/Cooking_Speed
- https://rimworldwiki.com/wiki/Drug_Cooking_Speed
- https://rimworldwiki.com/wiki/Butchery_Speed
- https://rimworldwiki.com/wiki/Butchery_Efficiency

</details>

---

<details>
<summary><strong>Ideology (only if the Ideology DLC is active)</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **ConversionPower** | 🔓 | Strength of conversion attempts (how effectively the pawn converts others). |
| **SuppressionPower** | 🧱 | Power used for suppression mechanics (uncapping lets it exceed vanilla maximums). |
| **HackingSpeed** | 🔓 | Speed at which the pawn hacks terminals (where applicable). |

Refs:
- https://rimworldwiki.com/wiki/Conversion_Power
- https://rimworldwiki.com/wiki/Suppression_Power
- https://rimworldwiki.com/wiki/Hacking_Speed

</details>

---

<details>
<summary><strong>Odyssey (only if the Odyssey DLC is active)</strong></summary>

| Stat | Patch | What it affects |
|---|---|---|
| **VacuumResistance** | 🧱 | Resistance to vacuum exposure; uncapping allows extreme space survival scaling. |
| **PilotingAbility** | 🔓 | How well the pawn pilots vehicles; uncapping lets Pawn Capacities/bonuses scale past limits. |

Refs:
- https://rimworldwiki.com/wiki/Vacuum_Resistance
- https://rimworldwiki.com/wiki/Piloting_Ability

</details>

---

## Advanced Settings

> These can break balance hard and create extreme numbers. If something goes wrong:
> 1) disable the advanced option,
> 2) restart RimWorld,
> 3) retest with smaller values.

---

<details>
<summary><strong>Unlimited PostProcessCurves</strong></summary>

### What a PostProcessCurve is (vanilla)
A **PostProcessCurve** is a curve (a list of points) applied to a stat **after all other calculations** are finished. It’s commonly used for diminishing returns / soft caps, so stats flatten out at high values.

Important detail: RimWorld uses a **SimpleCurve**, meaning it connects points with **straight line segments**. So between any two points, the value is interpolated along that straight segment.

Reference:
- https://rimworldwiki.com/wiki/Property:Post_Process_Curve

---

### Vanilla curve endpoints (the point you must surpass)
Your added point only matters **after the pawn’s pre-curve stat exceeds the last vanilla X value**.

These are the *last vanilla points* (X → Y) for the stats this mod extends:

| Stat | Vanilla last curve point (X, Y) | What the Y value means |
|---|---:|---|
| **Melee Hit Chance** | (60, 0.98) | Caps at **98%** hit chance after curve |
| **Melee Dodge Chance** | (60, 0.50) | Caps at **50%** dodge chance after curve |
| **Shooting Accuracy (Pawn)** | (60, 0.999) | Caps near **99.9%** after curve |
| **Hunting Stealth** | (1.0, 0.90) | Caps at **90%** hunting stealth |
| **Medical Tend Quality** | (4.0, 2.0) | Caps at **200%** (since 1.0 = 100%) |
| **Cooking Speed** | (20, 1.6) | Caps at **160%** from the curve stage |

(These points are visible on RimWorld Wiki’s stat pages / stat definition pages.)

---

### How the settings work in Un-Limited Reborn (important)
Each PostProcess setting is **two numbers**:

**(Point 1, Point 2)**

Un-Limited Reborn extends the vanilla curve by **adding ONE extra point after the last vanilla point**.

- **Point 1 (X)** = the stat’s **pre-curve** value (input into the curve)
- **Point 2 (Y)** = the curve’s **output** at that value

So you can think of it like:
- Vanilla curve has its last point (example: Shooting Accuracy ends at **(60, 0.999)**).
- Your setting adds a new end point, like **(100, 1.0)**.
- Between the last vanilla point and your added point, RimWorld interpolates between the two points (straight-line interpolation).

It’s not “auto-fitted” into a new equation — it behaves like adding a normal final curve point.

---

### Concrete example (why defaults can feel weak)
If vanilla effectively flattens at **(60, 0.999)** and you set:
- **(100, 1.0)**

Then from 60 → 100 you’re only increasing from ~99.9% → 100%, so it may feel like “nothing changed” unless you check the numbers carefully.

If instead you set:
- **(100, 5)**

Then:
- At pre-curve 60 → output is ~0.999 (~99.9%)
- At pre-curve 100 → output is 5 (500%)
- Between 60 and 100, it ramps up sharply toward 500%

**TL;DR tuning:**
- Want a **higher ceiling**? Raise **Point 2 (Y)**.
- Want the “unlimited” part to kick in **later**? Raise **Point 1 (X)**.
- You won’t notice changes unless you exceed the **last vanilla X value** for that stat’s curve.

---

### Default mod values (safe presets)
All values are (Point 1, Point 2):

| Stat | Default added point |
|---|---|
| **Melee Hit Chance** | **(100, 1.0)** |
| **Melee Dodge Chance** | **(100, 1.0)** |
| **Shooting Accuracy (Pawn)** | **(100, 1.0)** |
| **Hunting Stealth** | **(2.0, 1.0)** |
| **Medical Tend Quality** | **(10, 5)** |
| **Cooking Speed** | **(100, 3)** |

---

### “Why didn’t changing it do anything?”
Common reasons:
- You haven’t exceeded the last vanilla point yet (example: melee curves often “finish” around 60).
- PostProcessCurve edits may require a restart to fully re-apply (depends on load order / how patches get applied).
- Another mod may be overriding the same curve.

</details>

---

<details>
<summary><strong>Change Skill Need Factors (Linear skill scaling)</strong></summary>

### What Skill Need Factors are (vanilla)
Some stats scale by skill using a fixed list of values for skill levels 0–20:
- “This stat is multiplied by this skill depending on level.”

Reference:
- https://rimworldwiki.com/wiki/Property:Skill_Need_Factors

This tends to give bigger gains at low levels and smaller gains near 20.

---

### What this setting does
This setting converts selected stats to a **linear** model:

**Final factor = Base + (BonusPerLevel × SkillLevel)**

This matches the idea of RimWorld’s linear skill scaling properties:
- https://rimworldwiki.com/wiki/Property:Skill_Base_Factor
- https://rimworldwiki.com/wiki/Property:Skill_Bonus_Factor

---

### Why use it?
- Predictable scaling (every skill level matters equally)
- Can scale beyond skill 20 (especially if another mod/system allows higher skills)
- In this mod: Base and Bonus can be adjusted **mid-save** when enabled

---

### Default mod values (Base / Bonus per level)

| Stat | Skill | Base | Bonus/level |
|---|---|---:|---:|
| Mining Yield | Mining | 0.75 | 0.025 |
| Animal Gather Yield | Animals | 0.75 | 0.025 |
| Fishing Yield | Animals | 0.75 | 0.025 |
| Plant Harvest Yield | Plants | 0.75 | 0.025 |
| Pruning Speed | Plants | 0.92 | 0.01 |
| Construct Success Chance | Construction | 0.75 | 0.025 |
| Repair Success Chance | Construction | 0.75 | 0.025 |
| Medical Surgery Success Chance | Medicine | 0.10 | 0.075 |

Tip:
- If pawns feel too weak early, raise **Base**.
- If you want stronger late-game scaling, raise **Bonus/level**.

</details>

---

<details>
<summary><strong>Pruning Connection Strength (Real-time gain)</strong></summary>

This option changes the **connection strength gain per hour** while pruning Gauranlen trees.

### How pruning gain works (vanilla)
- There is a **4-hour cooldown** between pruning sessions.
- Base connection gain per hour is tied to **Pruning Speed** and a Plants-skill-based multiplier.

Reference:
- https://rimworldwiki.com/wiki/Pruning_Speed
- https://rimworldwiki.com/wiki/Gauranlen_tree

### What this mod changes
This setting modifies the **base gain constant** used by pruning.
- Vanilla constant is effectively **0.01** (1%)
- This mod’s default is **0.02** (2%) — “double pruning gain”

Because it modifies the base constant, it stacks with:
- higher **Pruning Speed**
- higher **Plants** scaling

Reminder:
- **Pruning Speed** affects pruning performance/scaling.
- **Pruning Connection Strength** changes how much connection you gain per hour while pruning.

</details>

---

## Technical Notes (How the mod works)

Un-Limited Reborn targets two common “stop points” in RimWorld’s stat math:

1) **Stat Maximum (`maxValue`)**  
Some stats have a defined maximum allowed value. RemoveMaxValue removes/raises that ceiling so the final value can go higher.

2) **Pawn Capacity caps (“Max”) used by stats**  
Some stats clamp how much a **Pawn Capacity** can affect them (e.g. Sight capped at 100%). RemoveLimit removes those caps so enhanced Pawn Capacities (bionics/genes/hediffs) continue improving the stat.

References:
- https://rimworldwiki.com/wiki/Stat
- https://rimworldwiki.com/wiki/Property:Stat_Maximum
