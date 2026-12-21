The [**Hunter**](https://warcraft.wiki.gg/wiki/Hunter) class exists since the very beginning of the game.

For more information about issues and pull requests related to Hunters, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Ahunter

## Forever

### Spell Alerts

- Mongoose Bite (counter), displayed Top
- Rapid Killing (Marksmanship), displayed Left/Right
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right
- Darkmoon Card: Blue Dragon (item), displayed Left/Right

### Glowing Buttons

| Ability                  | Triggered by         |
|:------------------------ |:-------------------- |
| Counterattack            | [counter](./Counter) |
| Mongoose Bite            | counter              |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Mongoose Bite.

| Left/Right                   | Rapid Killing | Revelation | Insight    | Blue Dragon |
| -----------------------------|:-------------:|:----------:|:----------:|:-----------:|
| Rapid Killing (Marksmanship) |               | Shifted    | Shifted    | Shifted     |
| Revelation (enchantment)     | Shifted       |            | Exclusive\*| Shifted     |
| Insight (enchantment)        | Shifted       | Exclusive\*|            | Shifted     |
| Blue Dragon (item)           | Shifted       | Shifted    | Shifted    |             |

\* It is possible that a Hunter equips two weapons and puts Revelation on one weapon and Insight on the other. Although that is unlikely, if that happens then a Priority system will take over to make sure that both spell alerts are visible simultaneously at the same place at the same time.

## Classic Era

The addon fully supports Hunter effects for Classic Era. Runes are only available on Season of Discovery.

### Spell Alerts

- Lock and Load (rune), displayed Top
- Flanking Strike (rune), displayed Left/Right
- Cobra Strikes (rune), displayed Left/Right
- Mongoose Bite (counter), displayed Top

### Glowing Buttons

| Ability                  | Triggered by         |
|:------------------------ |:-------------------- |
| Mongoose Bite            | [counter](./Counter) |
| Counterattack (Survival) | counter              |
| Flanking Strike (rune)   | counter              |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                     | Lock and Load | Mongoose Bite |
| ----------------------- |:-------------:|:-------------:|
| Lock and Load (rune)    |               | Scaled        |
| Mongoose Bite (counter) | Scaled        |               |

| Left/Right                   | Flanking Strike | Cobra Strikes |
| ---------------------------- |:---------------:|:-------------:|
| Flanking Strike (rune)       |                 | Scaled        |
| Cobra Strikes (rune)         | Scaled          |               |

## The Burning Crusade

The addon fully supports Hunter effects for The Burning Crusade.

### Spell Alerts

- Kill Command, displayed Left/Right
- Mongoose Bite (counter), displayed Top

### Glowing Buttons

| Ability                  | Triggered by         |
|:------------------------ |:-------------------- |
| Mongoose Bite            | [counter](./Counter) |
| Counterattack (Survival) | counter              |
| Kill Command             | counter              |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Mongoose Bite.

There is no conflict on Left/Right because there is only one spell alert: Kill Command.

## Wrath of the Lich King

The addon fully supports Hunter effects for Wrath of the Lich King.

### Spell Alerts

- Improved Steady Shot (Marksmanship), displayed Top
- Lock and Load (Survival), displayed Top

### Glowing Buttons

| Ability                     | Triggered by                        |
|:--------------------------- |:----------------------------------- |
| Kill Shot                   | [counter](./Counter)                |
| Counterattack               | counter                             |
| Aimed Shot (Marksmanship)   | Improved Steady Shot (Marksmanship) |
| Arcane Shot                 | Improved Steady Shot (Marksmanship) |
| Chimera Shot (Marksmanship) | Improved Steady Shot (Marksmanship) |
| Arcane Shot                 | Lock and Load (Survival)            |
| Explosive Shot              | Lock and Load (Survival)            |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Left/Right                          | Improved SS | Lock and Load |
| ----------------------------------- |:-----------:|:-------------:|
| Improved Steady Shot (Marksmanship) |             | Uncommon      |
| Lock and Load (Survival)            | Uncommon    |               |

## Cataclysm

The addon partially supports Hunter effects for Cataclysm, as detailed in [#256](../issues/256).

### Spell Alerts

- Master Marksman (Marksmanship), displayed Top
- Lock and Load (Survival), displayed Top
- Burning Adrenaline (Firelands 4pc), displayed Left/Right

### Glowing Buttons

| Ability                   | Triggered by                     |
|:------------------------- |:-------------------------------- |
| Kill Shot                 | [counter](./Counter)             |
| Counterattack             | counter                          |
| Kill Command              | Killing Streak\* (Beast Mastery) |
| Aimed Shot (Marksmanship) | Rapid Killing\* (Marksmanship)   |
| Steady Shot               | Rapid Killing\* (Marksmanship)   |
| Cobra Shot                | Rapid Killing\* (Marksmanship)   |
| Multi-Shot                | Bombardment\* (Marksmanship)     |
| Aimed Shot (Marksmanship) | Master Marksman (Marksmanship)   |
| Explosive Shot            | Lock and Load (Survival)         |

\* unsupported yet

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                            | Master Marksman | Lock and Load |
| ------------------------------ |:---------------:|:-------------:|
| Master Marksman (Marksmanship) |                 | Too deep      |
| Lock and Load (Survival)       | Too deep        |               |

## Mists of Pandaria

The addon fully supports Hunter effects for Mists of Pandaria.

### Spell Alerts

- Master Marksman (Marksmanship), displayed Top
- Lock and Load (Survival), displayed Top
- Thrill of the Hunt (talent), displayed Left/Right

### Glowing Buttons

There are no glowing buttons, because the game client already glows buttons natively in Mists of Pandaria.

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                            | Master Marksman | Lock and Load  |
| ------------------------------ |:---------------:|:--------------:|
| Master Marksman (Marksmanship) |                 | Different Spec |
| Lock and Load (Survival)       | Different Spec  |                |

There is no conflict for Left/Right because there is only one spell alert: Thrill of the Hunt.
