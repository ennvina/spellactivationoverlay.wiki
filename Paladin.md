The [**Paladin**](https://warcraft.wiki.gg/wiki/Paladin) class exists since the very beginning of the game.

For more information about issues and pull requests related to Paladins, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Apaladin

## Forever

### Spell Alerts

- Infusion of Light (Holy), displayed Left/Right
- Sealed Wrath, displayed Top
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right
- Holy Strength (enchantment), displayed Left/Right
- Edward the Odd (item), displayed Left/Right
- Darkmoon Card: Blue Dragon (item), displayed Left/Right

### Glowing Buttons

| Ability             | Triggered by         |
|:------------------- |:-------------------- |
| Hammer of Wrath     | [counter](./Counter) |
| Exorcism            | counter              |
| Holy Shock (Holy)   | counter              |

### Conflict matrix

There is no [conflict](./Conflict) on Top because there is only one spell alert: Sealed Wrath.

| Left/Right                  | Infusion | Revelation | Insight   | Holy Strength | Edward    | Blue Dragon |
| ----------------------------|:--------:|:----------:|:---------:|:-------------:|:---------:|:-----------:|
| Infusion of Light (Holy)    |          | Shifted    | Shifted   | Shifted       | Shifted   | Shifted     |
| Revelation (enchantment)    | Shifted  |            | Exclusive | Exclusive     | Shifted   | Shifted     |
| Insight (enchantment)       | Shifted  | Exclusive  |           | Exclusive     | Shifted   | Shifted     |
| Holy Strength (enchantment) | Shifted  | Exclusive  | Exclusive |               | Shifted   | Shifted     |
| Edward the Odd (item)       | Shifted  | Shifted    | Shifted   | Shifted       |           | Shifted     |
| Blue Dragon (item)          | Shifted  | Shifted    | Shifted   | Shifted       | Shifted   |             |

## Classic Era

The addon fully supports Paladin effects for Classic Era. Runes are only available on Season of Discovery.

### Spell Alerts

- _none_

### Glowing Buttons

| Ability             | Triggered by         |
|:------------------- |:-------------------- |
| Hammer of Wrath     | [counter](./Counter) |
| Exorcism            | counter              |
| Holy Shock (Holy)   | counter              |
| Divine Storm (rune) | counter              |

### Conflict matrix

There is no [conflict](./Conflict) in Classic Era because there are no spell alerts.

## The Burning Crusade

_TBD_

## Wrath of the Lich King

The addon fully supports Paladin effects for Wrath of the Lich King.

### Spell Alerts

- Infusion of Light (Holy), displayed Left/Right
- The Art of War (Retribution), displayed Left/Right
- Healing Trance / Soul Preserver (item), displayed Left/Right

### Glowing Buttons

| Ability                    | Triggered by                 |
|:-------------------------- |:---------------------------- |
| Hammer of Wrath            | [counter](./Counter)         |
| Exorcism                   | counter                      |
| Holy Shock (Holy)          | counter                      |
| Divine Storm (Retribution) | counter                      |
| Flash of Light             | Infusion of Light (Holy)     |
| Holy Light                 | Infusion of Light (Holy)     |
| Exorcism                   | The Art of War (Retribution) |
| Flash of Light             | The Art of War (Retribution) |
| Pray for Light             | Righteousness                |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Left/Right                   | Infusion | Art of War | Soul Preserver |
| ---------------------------- |:--------:|:----------:|:--------------:|
| Infusion of Light (Holy)     |          | Too deep   | Scaled         |
| The Art of War (Retribution) | Too deep |            | Scaled         |
| Soul Preserver (item)        | Scaled   | Scaled     |                |

## Cataclysm

The addon partially supports Paladin effects for Cataclysm, as detailed in [#242](../issues/242).

### Spell Alerts

- Charges of Holy Power, displayed Left/Right
- Infusion of Light (Holy), displayed Top\*\*
- Daybreak (Holy), displayed Left/Right
- Grand Crusader (Protection), displayed Left/Right
- The Art of War (Retribution), displayed Left/Right
- Divine Purpose (Retribution), displayed Top

\*\* different from Wrath of the Lich King

### Glowing Buttons

| Ability                       | Triggered by                 |
|:----------------------------- |:---------------------------- |
| Hammer of Wrath               | [counter](./Counter)         |
| Exorcism                      | counter                      |
| Holy Shock (Holy)             | counter                      |
| Divine Storm (Retribution)    | counter                      |
| Flash of Light                | Infusion of Light (Holy)     |
| Holy Light                    | Infusion of Light (Holy)     |
| Divine Light                  | Infusion of Light (Holy)     |
| Holy Radiance                 | Infusion of Light (Holy)     |
| Holy Shock                    | Daybreak (Holy)              |
| Avenger's Shield (Protection) | Grand Crusader (Protection)  |
| Shield of the Righteous       | Sacred Duty\* (Protection)   |
| Exorcism                      | The Art of War (Retribution) |
| Holy Light                    | Crusade (Retribution)        |
| all Holy Power abilities\*\*  | Divine Purpose (Retribution) |
| Crusader Strike               | Zealotry\* (Retribution)     |

\* unsupported yet

\*\* all Holy Power abilities available to Retribution paladins

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                          | Infusion of Light | Divine Purpose |
| ---------------------------- |:-----------------:|:--------------:|
| Infusion of Light (Holy)     |                   | Too deep       |
| Divine Purpose (Retribution) | Too deep          |                |

| Left/Right                   | HolyPower | Daybreak | Grand Crusader | Art of War     |
| ---------------------------- |:---------:|:--------:|:--------------:|:--------------:|
| Charges of Holy Power        |           | Scaled   | Scaled         | Scaled         |
| Daybreak (Holy)              | Scaled    |          | Too deep       | Too deep       |
| Grand Crusader (Protection)  | Scaled    | Too deep | Too deep       |                |
| The Art of War (Retribution) | Scaled    | Too deep |                | Too deep       |

## Mists of Pandaria

The addon fully supports Paladin effects for Mists of Pandaria.

### Spell Alerts

- Charges of Holy Power, displayed Left/Right
- Infusion of Light (Holy), displayed Top
- Daybreak (Holy), displayed Left/Right
- Grand Crusader (Protection), displayed Left/Right
- Divine Purpose (Retribution), displayed Top
- The Art of War (Retribution), displayed Left/Right
- Divine Crusader (item), displayed Left/Right

### Glowing Buttons

| Ability                       | Triggered by                 |
|:----------------------------- |:---------------------------- |
| Hammer of Wrath               | [counter](./Counter)         |
| Exorcism                      | counter                      |
| Holy Shock (Holy)             | counter                      |
| Divine Storm                  | 3 Holy Power                 |
| Eternal Flame                 | 3 Holy Power                 |
| Inquisition                   | 3 Holy Power                 |
| Light of Dawn                 | 3 Holy Power                 |
| Shield of the Righteous       | 3 Holy Power                 |
| Templar's Verdict             | 3 Holy Power                 |
| Word of Glory                 | 3 Holy Power                 |
| Holy Light                    | Infusion of Light (Holy)     |
| Divine Light                  | Infusion of Light (Holy)     |
| Holy Radiance                 | Infusion of Light (Holy)     |
| Holy Shock                    | Daybreak (Holy)              |
| Avenger's Shield (Protection) | Grand Crusader (Protection)  |
| Divine Storm                  | Divine Purpose (Retribution) |
| Eternal Flame                 | Divine Purpose (Retribution) |
| Inquisition                   | Divine Purpose (Retribution) |
| Light of Dawn                 | Divine Purpose (Retribution) |
| Shield of the Righteous       | Divine Purpose (Retribution) |
| Templar's Verdict             | Divine Purpose (Retribution) |
| Word of Glory                 | Divine Purpose (Retribution) |
| Flash of Light                | Supplication (Passive)       |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                          | Infusion of Light | Divine Purpose |
| ---------------------------- |:-----------------:|:--------------:|
| Infusion of Light (Holy)     |                   | Different Spec |
| Divine Purpose (Retribution) | Different Spec    |                |

| Left/Right                   | Holy Power | Daybreak       | Grand Crusader | The Art of War | Divine Crusader |
| ---------------------------- |:----------:|:--------------:|:--------------:|:--------------:|:---------------:|
| Charges of Holy Power        |            | Scaled         | Scaled         | Scaled         | Scaled          |
| Daybreak (Holy)              | Scaled     |                | Different Spec | Different Spec | Different Spec  |
| Grand Crusader (Protection)  | Scaled     | Different Spec |                | Different Spec | Different Spec  |
| The Art of War (Retribution) | Scaled     | Different Spec | Different Spec |                | Priority        |
| Divine Crusader (item)       | Scaled     | Different Spec | Different Spec | Priority       |                 |
