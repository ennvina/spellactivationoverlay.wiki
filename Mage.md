The [**Mage**](https://warcraft.wiki.gg/wiki/Mage) class exists since the very beginning of the game.

For more information about issues and pull requests related to Mages, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Amage

## Forever

### Spell Alerts

- Clearcasting (Arcane), displayed Left/Right
- Missile Barrage (Arcane), displayed Left/Right
- Heating Up (Fire), displayed Left/Right
- Fingers of Frost (Frost), displayed Left/Right
- Frozen debuff, displayed Top
- Wit's End (item), displayed Left/Right
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right
- Darkmoon Card: Blue Dragon (item), displayed Left/Right

### Glowing Buttons

- Ice Barrier (Frost)

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

There is no conflict on Top because there is only one spell alert: Frozen debuff.

| Left/Right               | Clearcasting | Missile Barrage | Heating Up     | Fingers of Frost | Wit's End | Revelation | Insight   | Blue Dragon |
| -------------------------|:------------:|:---------------:|:--------------:|:----------------:|:---------:|:----------:|:---------:|:-----------:|
| Clearcasting (Arcane)    |              | Shifted         | Shifted        | Shifted          | Shifted   | Shifted    | Shifted   | Shifted     |
| Missile Barrage (Arcane) | Shifted      |                 | Scaled         | Scaled           | Shifted   | Shifted    | Shifted   | Shifted     |
| Heating Up (Fire)        | Shifted      | Scaled          |                | Different Spec   | Shifted   | Shifted    | Shifted   | Shifted     |
| Fingers of Frost (Frost) | Shifted      | Scaled          | Different Spec |                  | Shifted   | Shifted    | Shifted   | Shifted     |
| Wit's End (item)         | Shifted      | Shifted         | Shifted        | Shifted          |           | Shifted    | Shifted   | Exclusive   |
| Revelation (enchantment) | Shifted      | Shifted         | Shifted        | Shifted          | Shifted   |            | Exclusive | Shifted     |
| Insight (enchantment)    | Shifted      | Shifted         | Shifted        | Shifted          | Shifted   | Exclusive  |           | Shifted     |
| Blue Dragon (item)       | Shifted      | Shifted         | Shifted        | Shifted          | Exclusive | Shifted    | Shifted   |             |


## Other flavors

_TBD_