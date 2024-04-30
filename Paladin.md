The [**Paladin**](https://warcraft.wiki.gg/wiki/Paladin) class exists since the very beginning of the game.

For more information about issues and pull requests related to Paladins, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Apaladin

## Classic Era

The addon fully supports Paladin effects for Classic Era.

### Spell Alerts

- _none_

### Glowing Buttons

- Hammer of Wrath
- Exorcism
- Holy Shock (Holy)
- Divine Storm, only on Season of Discovery

### Conflict matrix

There is no [conflict](./Conflict) in Classic Era because there are no spell alerts.

## Wrath of the Lich King

The addon fully supports Paladin effects for Wrath of the Lich King.

### Spell Alerts

- Infusion of Light (Holy), displayed Left/Right
- The Art of War (Retribution), displayed Left/Right
- Healing Trance / Soul Preserver (item), displayed Left/Right

### Glowing Buttons

- Hammer of Wrath
- Exorcism
- Holy Shock (Holy)
- Divine Storm (Retribution)
- Flash of Light, during Infusion of Light (Wrath)
- Holy Light, during Infusion of Light (Wrath)
- Exorcism, during The Art of War (Retribution)
- Flash of Light, during The Art of War (Retribution)

### Conflict matrix

The [conflict matrix](./conflict.md#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Left/Right                   | Infusion | Art of War | Soul Preserver |
| ---------------------------- |:--------:|:----------:|:--------------:|
| Infusion of Light (Holy)     |          | Too deep   | Scaled         |
| The Art of War (Retribution) | Too deep |            | Scaled         |
| Soul Preserver (item)        | Scaled   | Scaled     |                |

## Cataclysm

The addon partially supports Paladin effects for Cataclysm. The full list is detailed in [#242](../issues/242).

### Spell Alerts

- Infusion of Light (Holy), displayed Top\*\*
- Daybreak (Holy), displayed Left/Right\*
- Grand Crusader (Protection), displayed Left/Right\*
- The Art of War (Retribution), displayed Left/Right
- Divine Purpose (Retribution), position TBD\*

\* unsupported yet

\*\* different from Wrath of the Lich King


### Glowing Buttons

- Hammer of Wrath
- Exorcism
- Holy Shock (Holy)
- Divine Storm (Retribution)
- Flash of Light, during Infusion of Light (Wrath)
- Holy Light, during Infusion of Light (Wrath)
- Divine Light, during Infusion of Light (Wrath)
- Holy Radiance, during Infusion of Light (Wrath)
- Holy Shock (Holy), during Daybreak (Holy)\*
- Avenger's Shield (Protection), during Grand Crusader (Protection)\*
- Shield of the Righteous, during Sacred Duty (Protection)\*
- Exorcism, during The Art of War (Retribution)
- Holy Light, during Crusade (Retribution)\*
- all Holy Power abilities available to Retribution paladins, during Divine Purpose (Retribution)\*
- Exorcism, during The Art of War (Retribution)
- Crusader Strike, during Zealotry (Retribution)\*

\* unsupported yet


### Conflict matrix

The [conflict matrix](./conflict.md#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Infusion of Light.

| Left/Right                   | Daybreak | Art of War | Grand Crusader |
| ---------------------------- |:--------:|:----------:|:--------------:|
| Daybreak (Holy)              |          | Too deep   | Too deep       |
| Grand Crusader (Protection)  | Too deep | Too deep   |                |
| The Art of War (Retribution) | Too deep |            | Too deep       |
