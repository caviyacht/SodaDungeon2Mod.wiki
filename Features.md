Caviar has many features that will improve your quality of life while playing Soda Dungeon 2.

Just ask yourself these questions:

- Do you live and breathe gold?
- Do you drink from the Stein?
- Do you hate clicking?
- Do you love stats?
- If a tree falls in a forest and no one is around to hear it, does it make a sound?

If you answered **YES** to any of these questions, then Caviar is the mod for you!

## Adventure HUD UI

The following features update the Adventure HUD in the top-right of the screen while in the dungeon.

The Adventure HUD has two types of features: `Always-on` and `Toggleable`. The `Always-on` features are always displayed, while the `Toggleable` features can show/hide based on which view you want, but will always show something.

### Always-on

#### Warp Bonus Counter (from Sword of Space and Time)

  - Displays the current warp bonus next to the dungeon floor number
    - Example: `123,456 (+123)`
  - Only displays if there are currently pending bonus warps

#### Elapsed Dungeon Time

  - Displays the current elapsed adventure time next to the dungeon floor number
    - Example: `123,456 | 01:23:45`

#### Floors per Hour (FPH)

  - Displays both FPH and FPH-warps at the same time
    - Example: `1234/567 FPH`

> ℹ️ Requires the Floors per Hour Oddity.

### Toggleable

#### Castle Equivalent Floor (CEF) / Primal Lands Equivalent Floor (PEF)

  - Displays the current Castle/Primal Lands equivalent floor for the current dungeon floor
    - Example: `CEF 123,456` or `PEF 123,456`
  - Only displays in the dungeon
  - Click the dungeon floor number to toggle

> ℹ️ Due to the nature of the exponential scaling in the Primal Lands, the Castle Equivalent Floor might not update all the time, or it might look slightly off.

#### Gold per Hour (GPH)

  - Displays the current earned gold per hour
    - Example: `123.4 k GPH`
  - Only displays in the dungeon
  - Displayed by default

> ℹ️ The gold per hour is calculated by taking the current earned gold and dividing it by the current adventure elapsed time. This ends up just being an average and is ok for the Castle.
> 
> However, because of the exponential scaling in the Primal Lands, the gold per hour will be slightly off over a longer run.

#### Battle Credits per Hour (CPH)

  - Displays the current earned battle credits per hour
    - Example: `123 CPH` or `123.4 k GPH | 123 CPH`
  - Only displays when you have earned battle credits
  - Displayed by default

#### Relics per Hour (RPH)

  - Displays the current leveled relics per hour from Stein
    - Example: `123 RPH` or `123 HPH | 123 RPH`
  - Only displays when Stein has leved a relic
  - Click the `GPH` or `CPH` line to toggle

#### Heals/Cleanses per Hour (HPH)

  - Displays the current group heals and cleanses per hour
  - Format: `{group_heals}/{cleanses}`
    - Example: `123 HPH` or `123/4 HPH` or `0/123 HPH`
  - Only displays when you have group healed or cleansed
  - Click the `GPH` or `CPH` line to toggle

## Adventure Character UI

The following features update the character display while in the dungeon.

### Character HP/MP Stats

- Displays the abbreviated number for HP and MP
  - Example: `123.4 q`
- Characters on the right have had their stats moved slightly to the left

## Adventure Results UI

The following features update the adventure results screen.

### Enemies Killed

- Displays the breakdown of enemies killed by type
  - Format: `{norm}/{mini}/{boss}`
    - `{norm}` are the normal everyday mobs
    - `{mini}` are the mini-bosses
    - `{boss}` are the bosses
  - Example: `123/45/6`

### Floors Completed

- Displays the breakdown of floors by type
  - Format: `{completed}/{warps}/{bonus}`
    - `completed` are the floors completed (previous behavior)
    - `warps` are the floors that were warped (does not include bonus)
    - `bonus` are the floors that were warped from the Sword of Space and Time
  - Example: `123/45/6`
- Only displays warps when warping
- Only displays bonus when warping and using the Sword of Space and Time

## Currency HUD

The following features update the currency hud (bottom of screen).

### Battle Credits

- Displays the current battle credits alongside gold/keys/caps/essence

## Relic UI

The following features update the relic screen.

### Level-up Buttons

- +10k button
- +100k button
- +1M button
- MAX button

> ℹ️ The +1M and MAX buttons use an estimation equation to quickly determine the cost. This will cost _slightly_ more than normal, but is totally worth it.
> 
> See the [remarks](#remarks) section.

## Scripts UI

The following features update the scripts screen.

- Scripts sorted alphabetically by name

## Book Character UI

The following features update the book character screen.

- Scripts sorted alphabetically by name