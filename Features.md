## Adventure HUD UI

The following features update the Adventure HUD in the top-right of the screen while in the dungeon.

The Adventure HUD has two types of features: `Always-on` and `Toggleable`. The `Always-on` features are always displayed, while the `Toggleable` features can show/hide based on which view you want, but will always show something.

### Always-on

#### Warp Bonus Counter (from [Sword of Space and Time](https://soda-dungeon-2.fandom.com/wiki/Sword_of_Space_and_Time))

- Displays the current warp bonus next to the dungeon floor number
- Format: `{floor} (+{bonus_warps})`
  - Example: `69,420,420 (+123)`
- Only displays if there are currently pending bonus warps

#### Elapsed Dungeon Time

- Displays the current elapsed adventure time next to the dungeon floor number
- Format: `{floor} | {hour}:{minute}:{second}`
  - Example: `69,420,420 | 69:42:00`

> ℹ️ Only updates once per floor.

#### Floors per Hour (FPH)

- Displays both FPH and FPH-warps at the same time
- Format: `{floors_per_hour}/{floors_per_hour_minus_warps} FPH`
  - Example: `10,100/2,800 FPH`
- Only displays `{floors_per_hour_minus_warps}` when a warp has been taken at least once

> ℹ️ Requires the [Floors per Hour Oddity](https://soda-dungeon-2.fandom.com/wiki/Wizard%27s_Hut#fph_counter).

### Toggleable

#### Average Warp Bonus (AWB)

- Displays the current average warp bonus (from [Sword of Space and Time](https://soda-dungeon-2.fandom.com/wiki/Sword_of_Space_and_Time))
- Format: `{floor} | {average_warp_bonus} AWB`
  - Example: `69,420,420 | 5 AWB`
- Only displays if there is a current average warp bonus
- Click the dungeon floor number to toggle

#### Natural Warps + Foretelled Warps + Missed Warps per Hour (WPH)

- Displays the current natural/foretelled/non-warps per hour
- Format: `{natural_warps}/{foretelled_warps}/{non_warps}` WPH
  - Example: `2/330/8 WPH`
- Only displays when at least one [Portal](https://soda-dungeon-2.fandom.com/wiki/The_Castle#Portals) has appeared
- Displays a `-` for values that haven't been set yet
- Click the floors per hour to toggle

#### Natural Warps + Foretelled Warps + Missed Warps Total (WT)

- Displays the current natural/foretelled/non-warps total
- Format: `{natural_warps}/{foretelled_warps}/{non_warps}` WT
  - Example: `69/42/1 WT`
- Only displays when at least one [Portal](https://soda-dungeon-2.fandom.com/wiki/The_Castle#Portals) has appeared
- Displays a `-` for values that haven't been set yet
- Click the warps per hour to toggle

#### Gold per Hour (GPH)

- Displays the current earned gold per hour
- Format: `{gold_per_hour} GPH`
  - Example: `2.60 s GPH`
- Only displays in the dungeon

> ℹ️ The gold per hour is calculated by taking the current earned gold and dividing it by the current adventure elapsed time. This ends up just being an average and is ok for the Castle.
> 
> However, because of the exponential scaling in the Primal Lands, the gold per hour will be slightly off over a longer run.

#### Battle Credits per Hour (CPH)

- Displays the current earned battle credits per hour
- Format: `{credits_per_hour} CPH`
  - Example: `15,300 CPH`
- Only displays when you have earned [Battle Credits](https://soda-dungeon-2.fandom.com/wiki/Currencies#Battle_Credits)
- Displays after: `GPH`

#### Relics per Hour (RPH)

- Displays the current leveled relics per hour from [Stein](https://soda-dungeon-2.fandom.com/wiki/Soda_Stein)
- Format: `{relics_per_hour} RPH`
  - Example: `69 RPH`
- Only displays when [Stein](https://soda-dungeon-2.fandom.com/wiki/Soda_Stein) has leveled a relic
- Displays after: `CPH`
- Click the gold per hour/credits per line line to toggle

#### Relics Total (RT)

- Displays the current leveled relics total from [Stein](https://soda-dungeon-2.fandom.com/wiki/Soda_Stein)
- Format: `{relics_total} RT`
  - Example: `123 RT`
- Only displays when [Stein](https://soda-dungeon-2.fandom.com/wiki/Soda_Stein) has leveled a relic
- Displays after: `CPH`
- Click the relics per hour line to toggle

#### Group Heals/Cleanses/Healing Fairies per Hour (HPH)

- Displays the current group heals, cleanses, and healing fairies per hour
- Format: `{group_heals}/{cleanses}/{healing_fairies} HPH`
  - Example: `15 HPH` or `15/8 HPH` or `-/8 HPH` or `0/8 HPH` or `-/-/1 HPH` or `<insert-variation-here>`
- Only displays when you have [Group Healed](https://soda-dungeon-2.fandom.com/wiki/Skills#GroupHeal), [Cleansed](https://soda-dungeon-2.fandom.com/wiki/Skills#Cleanse), or [Healing Fairy](https://soda-dungeon-2.fandom.com/wiki/Soda_Fairy)
- Displays a `-` for values that haven't been set yet
- Click the gold per hour/credits per hour line to toggle

#### Group Heals/Cleanses/Healing Fairies Total (HT)

- Displays the current group heals, cleanses, and healing fairies total
- Format: `{group_heals}/{cleanses}/{healing_fairies} HT`
  - Example: `15 HT` or `15/8 HT` or `-/8 HT` or `0/8 HT` or `-/-/1 HT` or `<insert-variation-here>`
- Only displays when you have [Group Healed](https://soda-dungeon-2.fandom.com/wiki/Skills#GroupHeal), [Cleansed](https://soda-dungeon-2.fandom.com/wiki/Skills#Cleanse), or [Healing Fairy](https://soda-dungeon-2.fandom.com/wiki/Soda_Fairy)
- Displays a `-` for values that haven't been set yet
- Click the heals per hour line to toggle

#### Ambushes per Hour (APH)

- Displays the current ambushes per hour
- Format: `{ambushes_per_hour} APH`
  - Example: `156 APH`
- Only displays when an [Ambush](https://soda-dungeon-2.fandom.com/wiki/Combat#Ambushes) has occurred
- Displays after: `HPH`
- Click the `GPH` or `CPH` line to toggle

#### Ambushes Total (AT)

- Displays the current ambushes total
- Format: `{ambushes} AT`
  - Example: `156 AT`
- Only displays when an [Ambush](https://soda-dungeon-2.fandom.com/wiki/Combat#Ambushes) has occurred
- Displays after: `HT`
- Click the ambushes per hour line to toggle

## Adventure Results UI

The following features update the adventure results screen.

### Enemies Killed

- Displays the breakdown of enemies killed by type
  - Format: `{norm}/{mbos}/{boss}/{dbos}`
    - `{norm}` are the normal everyday mobs
    - `{mbos}` are the mini-bosses
    - `{boss}` are the bosses
    - `{dbos}` are the [Dimension Bosses](https://soda-dungeon-2.fandom.com/wiki/Dimensions#Dimension_Bosses)
  - Example: `123/45/6` or `-/-/-/1`

### Floors Completed

- Displays the breakdown of floors by type
  - Format: `{completed}/{warps}/{bonus}`
    - `completed` are the floors completed (previous behavior)
    - `warps` are the floors that were warped (does not include bonus)
    - `bonus` are the floors that were warped from the [Sword of Space and Time](https://soda-dungeon-2.fandom.com/wiki/Sword_of_Space_and_Time)
  - Example: `123/45/6`
- Only displays `{warps}` when warping
- Only displays `{bonus}` when warping and using the [Sword of Space and Time](https://soda-dungeon-2.fandom.com/wiki/Sword_of_Space_and_Time)

## Currency HUD

The following features update the currency HUD (bottom of screen).

### Battle Credits

- Displays the current battle credits alongside gold, keys, caps/essence.

## Relic UI

The following features update the relic screen.

### Level-up Buttons

- +10k button
- +100k button
- +1M button

## Scripts UI

The following features update the scripts screen.

- Scripts sorted alphabetically by name

## Book Character UI

The following features update the book character screen.

- Scripts sorted alphabetically by name