The [**Rogue**](https://warcraft.wiki.gg/wiki/Rogue) class exists since the very beginning of the game.

For more information about issues and pull requests related to Rogues, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Arogue

## Forever

### Spell Alerts

- Remorseless Attacks (Assassination), displayed Left/Right
- Riposte (Combat), displayed Top
- Ghostly Strike (Subtlety), displayed Left/Right
- Holy Strength (enchantment), displayed Left/Right

### Glowing Buttons

| Ability          | Triggered by         |
|:---------------- |:-------------------- |
| Riposte (Combat) | [counter](./Counter) |
| Shank            | counter              |

### Conflict matrix

There is no [conflict](./Conflict) on Top because there is only one spell alert: Riposte.

| Left/Right                          | Remorseless | Ghostly Strike | Holy Strength |
| ----------------------------------- |:-----------:|:--------------:|:-------------:|
| Remorseless Attacks (Assassination) |             | Shifted        | Shifted       |
| Ghostly Strike (Subtlety)           | Shifted     |                | Shifted       |
| Holy Strength (enchantment)         | Shifted     | Shifted        |               |

## Classic Era

The addon fully supports Rogue effects for Classic Era. Runes are only available on Season of Discovery.

### Spell Alerts

- Riposte (Combat), displayed Top

### Glowing Buttons

| Ability          | Triggered by         |
|:---------------- |:-------------------- |
| Riposte (Combat) | [counter](./Counter) |

### Conflict matrix

There is no [conflict](./Conflict) on Top because there is only one spell alert: Riposte.

## The Burning Crusade

The addon fully supports Rogue effects for Classic Era. Runes are only available on Season of Discovery.

### Spell Alerts

- Riposte (Combat), displayed Top

### Glowing Buttons

| Ability          | Triggered by         |
|:---------------- |:-------------------- |
| Riposte (Combat) | [counter](./Counter) |

### Conflict matrix

There is no [conflict](./Conflict) on Top because there is only one spell alert: Riposte.

## Wrath of the Lich King

The addon fully supports Rogue effects for Wrath of the Lich King.

### Spell Alerts

- Riposte (Combat), displayed Top

### Glowing Buttons

| Ability          | Triggered by         |
|:---------------- |:-------------------- |
| Riposte (Combat) | [counter](./Counter) |

### Conflict matrix

There is no [conflict](./Conflict) on Top because there is only one spell alert: Riposte.

## Cataclysm

The addon fully supports Rogue effects in Cataclysm, as detailed in [#264](../issues/264).

### Spell Alerts

_None_

### Glowing Buttons

| Ability  | Triggered by                                                |
|:-------- |:----------------------------------------------------------- |
| Backstab | [counter](./Counter), with Murderous Intent (Assassination) |

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict because the Rogue does not have any spell alert.

## Mists of Pandaria

The addon fully supports Rogue effects in Mists of Pandaria.

### Spell Alerts

- Blindside, displayed Left/Right

### Glowing Buttons

There are no glowing buttons, because the game client already glows buttons natively in Mists of Pandaria.

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no [conflict](./Conflict) on Top because there is only one spell alert: Blindside.
