The [**Druid**](https://warcraft.wiki.gg/wiki/Druid) class exists since the very beginning of the game.

For more information about issues and pull requests related to Druids, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Adruid

## Forever

### Spell Alerts

- Omen of Clarity, displayed Left/Right
- Eclipse (Balance), displayed Left/Right
- Nature's Grace (Balance), displayed Top
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right
- Holy Strength (enchantment), displayed Left/Right
- Edward the Odd (item), displayed Left/Right
- Darkmoon Card: Blue Dragon (item), displayed Left/Right

### Glowing Buttons

_None_

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Nature's Grace.

| Left/Right                  | Omen    | Eclipse | Revelation | Insight   | Holy Strength | Edward    | Blue Dragon |
| ----------------------------|:-------:|:-------:|:----------:|:---------:|:-------------:|:---------:|:-----------:|
| Omen of Clarity             |         | Shifted | Shifted    | Shifted   | Shifted       | Shifted   | Shifted     |
| Eclipse (Balance)           | Shifted |         | Shifted    | Shifted   | Shifted       | Shifted   | Shifted     |
| Revelation (enchantment)    | Shifted | Shifted |            | Exclusive | Exclusive     | Shifted   | Shifted     |
| Insight (enchantment)       | Shifted | Shifted | Exclusive  |           | Exclusive     | Shifted   | Shifted     |
| Holy Strength (enchantment) | Shifted | Shifted | Exclusive  | Exclusive |               | Shifted   | Shifted     |
| Edward the Odd (item)       | Shifted | Shifted | Shifted    | Shifted   | Shifted       |           | Shifted     |
| Blue Dragon (item)          | Shifted | Shifted | Shifted    | Shifted   | Shifted       | Shifted   |             |

## Classic Era

The addon fully supports Druid effects for Classic Era. Runes are only available on Season of Discovery.

### Spell Alerts

- Omen of Clarity (Balance), displayed Left/Right
- Nature's Grace (Balance), displayed Top
- Fury of Stormrage (rune), displayed Top
- Lunar Eclipse (rune), displayed Left\*
- Solar Eclipse (rune), displayed Right\*
- Swiftbloom (Scarlet Enclave 2pc), displayed Top

\* each Eclipse is displayed on one side only

### Glowing Buttons

| Ability       | Triggered by             |
|:------------- |:------------------------ |
| Healing Touch | Fury of Stormrage (rune) |
| Nourish       | Fury of Stormrage (rune) |
| Starfire      | Lunar Eclipse (rune)     |
| Wrath         | Solar Eclipse (rune)     |
| Healing Touch | Swiftbloom (item)        |
| Nourish       | Swiftbloom (item)        |
| Regrowth      | Swiftbloom (item)        |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                      | Nature's Grace | Fury of Stormrage | Swiftbloom |
| ------------------------ |:--------------:|:-----------------:|:----------:|
| Nature's Grace (Balance) |                | Scaled            | Uncommon   |
| Fury of Stormrage (rune) | Scaled         |                   | Scaled     |
| Swiftbloom (item)        | Uncommon       | Scaled            |            |

| Left/Right                   | Omen     | Lunar       | Solar       |
| ---------------------------- |:--------:|:-----------:|:-----------:|
| Omen of Clarity (Balance)    |          | Priority    | Priority    |
| Lunar Eclipse (rune)         | Priority |             | Exclusive\* |
| Solar Eclipse (rune)         | Priority | Exclusive\* |             |

\* Lunar Eclipse and Solar Eclipse are not really exclusive, but their unique position on either side makes them impossible to overlap.

## Wrath of the Lich King

The addon fully supports Druid effects for Wrath of the Lich King.

### Spell Alerts

- Omen of Clarity (Balance), displayed Left/Right
- Nature's Grace (Balance), displayed Top
- Lunar Eclipse (Balance), displayed Left\*
- Solar Eclipse (Balance), displayed Right\*
- Predatory Strikes (Feral), displayed Top
- Wrath of Elune (item), displayed Top
- Elune's Wrath (item), displayed Top
- Healing Trance / Soul Preserver (item), displayed Left/Right

\* each Eclipse is displayed on one side only

### Glowing Buttons

| Ability          | Triggered by              |
|:---------------- |:------------------------- |
| Starfire         | Lunar Eclipse (Balance)   |
| Wrath            | Solar Eclipse (Balance)   |
| Starfire         | Wrath of Elune (item)     |
| Starfire         | Elune's Wrath (item)      |
| Regrowth         | Predatory Strikes (Feral) |
| Healing Touch    | Predatory Strikes (Feral) |
| Nourish          | Predatory Strikes (Feral) |
| Rebirth          | Predatory Strikes (Feral) |
| Wrath            | Predatory Strikes (Feral) |
| Entangling Roots | Predatory Strikes (Feral) |
| Cyclone          | Predatory Strikes (Feral) |
| Hibernate        | Predatory Strikes (Feral) |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                       | Nature's Grace | Predator | Wrath of Elune | Elune's Wrath |
| ------------------------- |:--------------:|:--------:|:--------------:|:-------------:|
| Nature's Grace (Balance)  |                | Scaled   | Scaled         | Scaled        |
| Predatory Strikes (Feral) | Scaled         |          | Uncommon       | Uncommon      |
| Wrath of Elune (item)     | Scaled         | Uncommon |                | Too deep\*    |
| Elune's Wrath (item)      | Scaled         | Uncommon | Too deep\*     |               |

\* Wrath of Elune and Elune's Wrath are not really too deep in terms of talent tree, but rather in terms of itemization: a Druid cannot have the 4-piece set bonus of both sets at the same time, because 4-piece is 'too deep' (vs. 2-piece, where a conflict would have been possible).

| Left/Right                   | Omen     | Lunar     | Solar     | Soul Preserver |
| ---------------------------- |:--------:|:---------:|:---------:|:--------------:|
| Omen of Clarity (Balance)    |          | Priority  | Priority  | Scaled         |
| Lunar Eclipse (Balance)      | Priority |           | Exclusive | Scaled         |
| Solar Eclipse (Balance)      | Priority | Exclusive |           | Scaled         |
| Soul Preserver (item)        | Scaled   | Scaled    | Scaled    |                |

## Cataclysm

The addon fully supports Druid effects for Cataclysm, as detailed in [#246](../issues/246).

### Spell Alerts

- Omen of Clarity, displayed Left/Right
- Lunar Eclipse (Balance), displayed Left
- Solar Eclipse (Balance), displayed Right
- Shooting Stars (Balance), displayed Top
- Predatory Strikes (Feral), displayed Top
- Fury of Stormrage (Restoration), displayed Top

Omen of Clarity is no longer a talent in Cataclysm, and can now be learned at level 20.

Original Eclipses in Cataclysm were displayed top-left and top-right. The addon does not reflect its original visuals, because:
- the Left/Right visuals match effects for Wrath Druids (suggested by addon) and for Modern WoW Druids (suggested by Blizzard)
- Blizzard changed it for a reason: because the original design was clunky
- the addon may struggle with corner locations, especially with advanced features such as timer effect

### Glowing Buttons

| Ability             | Triggered by                    |
|:------------------- |:------------------------------- |
| Starfire            | Lunar Eclipse (Balance)         |
| Wrath               | Solar Eclipse (Balance)         |
| Starsurge (Balance) | Shooting Stars (Balance)        |
| Regrowth            | Predatory Strikes (Feral)       |
| Healing Touch       | Predatory Strikes (Feral)       |
| Nourish             | Predatory Strikes (Feral)       |
| Rebirth             | Predatory Strikes (Feral)       |
| Wrath               | Predatory Strikes (Feral)       |
| Entangling Roots    | Predatory Strikes (Feral)       |
| Cyclone             | Predatory Strikes (Feral)       |
| Hibernate           | Predatory Strikes (Feral)       |
| Starfire            | Fury of Stormrage (Restoration) |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                             | Shooting Stars | Predatory Strikes | Fury of Stormrage |
| ------------------------------- |:--------------:|:-----------------:|:-----------------:|
| Shooting Stars (Balance)        |                | Uncommon          | Too deep          |
| Predatory Strikes (Feral)       | Uncommon       |                   | Uncommon          |
| Fury of Stormrage (Restoration) | Too deep       | Uncommon          |                   |

| Left/Right                   | Omen     | Lunar     | Solar     |
| ---------------------------- |:--------:|:---------:|:---------:|
| Omen of Clarity (Balance)    |          | Priority  | Priority  |
| Lunar Eclipse                | Priority |           | Exclusive |
| Solar Eclipse                | Priority | Exclusive |           |

## Mists of Pandaria

The addon fully supports Druid effects for Mists of Pandaria.

### Spell Alerts

- Omen of Clarity (Feral), displayed Left/Right
- Omen of Clarity (Restoration), displayed Left/Right
- Lunar Eclipse (Balance), displayed Left
- Solar Eclipse (Balance), displayed Right
- Shooting Stars (Balance), displayed Top
- Predatory Strikes (Feral), displayed Top
- Tooth and Claw (Guardian), displayed Top
- Dream of Cenarius (Guardian), displayed Left/Right
- Dream of Cenarius (Feral), displayed Left/Right
- Mangle! (Guardian), displayed Top

### Glowing Buttons

| Ability            | Triggered by              |
|:------------------ |:------------------------- |
| Healing Touch      | Predatory Strikes (Feral) |
| Rebirth            | Predatory Strikes (Feral) |
| Entangling Roots   | Predatory Strikes (Feral) |
| Hibernate          | Predatory Strikes (Feral) |
| Mangle (Bear form) | Mangle! (Guardian)        |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                       | Shooting Stars | Predatory Strikes | Tooth and Claw | Mangle!        |
| ------------------------- |:--------------:|:-----------------:|:--------------:|:--------------:|
| Shooting Stars (Balance)  |                | Different Spec    | Different Spec | Different Spec |
| Predatory Strikes (Feral) | Different Spec |                   | Different Spec | Different Spec |
| Tooth and Claw (Guardian) | Different Spec | Different Spec    |                | Scaled\*       |
| Mangle! (Guardian)        | Different Spec | Different Spec    | Scaled\*       |                |

\* Tooth and Claw and Mangle! have different scale factors but they still slightly overlap with each other. Using scale factors to make them not overlap at all would have resulted in weird visuals. Mangle! visuals have been setup to be always displayed on top of Tooth and Claw visuals, which works well due to how their respective visuals are designed.

| Left/Right                    | Omen (Feral)   | Omen (Resto)   | Lunar          | Solar          | Cenarius (Guardian) | Cenarius (Feral) |
| ----------------------------- |:--------------:|:--------------:|:--------------:|:--------------:|:-------------------:|:----------------:|
| Omen of Clarity (Feral)       |                | Different Spec | Different Spec | Different Spec | Different Spec      | Scaled\*\*       |
| Omen of Clarity (Restoration) | Different Spec |                | Different Spec | Different Spec | Different Spec      | Different Spec   |
| Lunar Eclipse (rune)          | Different Spec | Different Spec |                | Exclusive      | Different Spec      | Different Spec   |
| Solar Eclipse (rune)          | Different Spec | Different Spec | Exclusive      |                | Different Spec      | Different Spec   |
| Dream of Cenarius (Guardian)  | Different Spec | Different Spec | Different Spec | Different Spec |                     | Different Spec   |
| Dream of Cenarius (Feral)     | Scaled\*\*     | Different Spec | Different Spec | Different Spec | Different Spec      |                  |

\*\* Similar to Tooth and Claw vs. Mangle!, Omen of Clarity (Feral) and Dream of Cenarius (Feral) have different scale factors but they still slightly overlap with each other. Omen of Clarity visuals are always displayed on top of Dream of Cenarius.
