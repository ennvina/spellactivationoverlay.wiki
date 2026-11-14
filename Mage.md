The [**Mage**](https://warcraft.wiki.gg/wiki/Mage) class exists since the very beginning of the game.

For more information about issues and pull requests related to Mages, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Amage

## Forever

### Spell Alerts

- Clearcasting (Arcane), displayed Left/Right
- Missile Barrage (Arcane), displayed Left/Right
- Heating Up (Fire), displayed Left/Right
- Fingers of Frost (Frost), displayed Left/Right
- Frozen debuff, displayed Top

### Glowing Buttons

- Ice Barrier (Frost)

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Frozen debuff.

| Left/Right               | Clearcasting | Missile Barrage | Heating Up     | Fingers of Frost |
| -------------------------|:------------:|:---------------:|:--------------:|:----------------:|
| Clearcasting (Arcane)    |              | Scaled          | Scaled         | Scaled           |
| Missile Barrage (Arcane) | Scaled       |                 | Scaled         | Scaled           |
| Heating Up (Fire)        | Scaled       | Scaled          |                | Different Spec   |
| Fingers of Frost (Frost) | Scaled       | Scaled          | Different Spec |                  |

## Other flavors

_TBD_