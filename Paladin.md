The [**Paladin**](https://warcraft.wiki.gg/wiki/Paladin) class exists since the very beginning of the game.

For more information about issues and pull requests related to Paladins, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Apaladin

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

- Infusion of Light (Holy), displayed Top\*\*
- Daybreak (Holy), displayed Left/Right\*
- Grand Crusader (Protection), displayed Left/Right\*
- The Art of War (Retribution), displayed Left/Right
- Divine Purpose (Retribution), position TBD\*

\* unsupported yet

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

There is no conflict on Top because there is only one spell alert: Infusion of Light.

| Left/Right                   | Daybreak | Art of War | Grand Crusader |
| ---------------------------- |:--------:|:----------:|:--------------:|
| Daybreak (Holy)              |          | Too deep   | Too deep       |
| Grand Crusader (Protection)  | Too deep | Too deep   |                |
| The Art of War (Retribution) | Too deep |            | Too deep       |

## Mists of Pandaria

The addon partially supports Paladin effects for Mists of Pandaria.

### Spell Alerts

- _none_

### Glowing Buttons

| Ability           | Triggered by         |
|:----------------- |:-------------------- |
| Hammer of Wrath   | [counter](./Counter) |
| Exorcism          | counter              |
| Holy Shock (Holy) | counter              |

### Conflict matrix

There is no [conflict](./Conflict) in Mists of Pandaria because there are no spell alerts for now.
