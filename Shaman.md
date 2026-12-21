> _This article is a draft concerning a playable class. Please read [Death Knight](./Death-Knight) to get an idea of what can be written in this kind of article._

The [**Shaman**](https://warcraft.wiki.gg/wiki/Shaman) class exists since the very beginning of the game.

For more information about issues and pull requests related to Shamans, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3Ashaman

## Forever

### Spell Alerts

- Elemental Focus (Elemental), displayed Left/Right
- Maelstrom Weapon (Enhancement), displayed Top
- Stormstrike debuff (Enhancement), displayed Top
- Revelation (enchantment), displayed Left/Right
- Insight (enchantment), displayed Left/Right
- Holy Strength (enchantment), displayed Left/Right
- Edward the Odd (item), displayed Left/Right
- Darkmoon Card: Blue Dragon (item), displayed Left/Right

### Glowing Buttons

- Lightning Bolt, at 5 stacks of Maelstrom Weapon (Enhancement)

### Conflict matrix

The [conflict matrix](./Conflict#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                              | MSW          | Stormstrike   |
| ---------------------------------|:------------:|:-------------:|
| Maelstrom Weapon (Enhancement)   |              | Scaled        |
| Stormstrike debuff (Enhancement) | Scaled       |               |

| Left/Right                  | Elemental Focus | Revelation | Insight    | Holy Strength | Edward      | Blue Dragon |
| ----------------------------|:---------------:|:----------:|:----------:|:-------------:|:-----------:|:-----------:|
| Elemental Focus (Elemental) |                 | Shifted    | Shifted    | Shifted       | Shifted     | Shifted     |
| Revelation (enchantment)    | Shifted         |            | Exclusive\*| Exclusive\*   | Shifted     | Shifted     |
| Insight (enchantment)       | Shifted         | Exclusive\*|            | Exclusive\*   | Shifted     | Shifted     |
| Holy Strength (enchantment) | Shifted         | Exclusive\*| Exclusive\*|               | Shifted     | Shifted     |
| Edward the Odd (item)       | Shifted         | Shifted    | Shifted    | Shifted       |             | Shifted     |
| Blue Dragon (item)          | Shifted         | Shifted    | Shifted    | Shifted       | Shifted     |             |

\* It is possible that an Enhancement Shaman equips two weapons and puts e.g. Revelation on one weapon and Insight on the other. Although that is unlikely, if that happens then a Priority system will take over to make sure that both spell alerts are visible simultaneously at the same place at the same time.

## Other flavors

_TBD_