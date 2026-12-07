> _This article is a draft concerning a playable class. Please read [Death Knight](./Death-Knight) to get an idea of what can be written in this kind of article._

The [**Priest**](https://warcraft.wiki.gg/wiki/Priest) class exists since the very beginning of the game.

For more information about issues and pull requests related to Priests, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Apriest

## Forever

### Spell Alerts

- Focused Casting (Discipline), displayed Left/Right
- Searing Light (Holy), displayed Top
- Blackout (Shadow), displayed Top
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right

### Glowing Buttons

- Shadowform (counter)

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                  | Searing Light | Blackout |
| ---------------------|:-------------:|:--------:|
| Searing Light (Holy) |               | Shifted  |
| Blackout (Shadow)    | Shifted       |          |

| Left/Right                   | Focused Casting | Revelation | Insight   |
| -----------------------------|:---------------:|:----------:|:---------:|
| Focused Casting (Discipline) |                 | Shifted    | Shifted   |
| Revelation (enchantment)     | Shifted         |            | Exclusive |
| Insight (enchantment)        | Shifted         | Exclusive  |           |


## Other flavors

_TBD_