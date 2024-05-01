The [**Death Knight**](https://warcraft.wiki.gg/wiki/Death_knight) class was introduced in [Wrath of the Lich King](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Wrath_of_the_Lich_King). The class is excluded from [flavors](./Flavor) prior to Wrath Classic.

For more information about issues and pull requests related to Death Knights, please visit https://github.com/ennvina/spellactivationoverlay/issues?q=label%3A%22death+knight%22

## Wrath of the Lich King

The addon fully supports Death Knight effects for Wrath of the Lich King.

### Spell Alerts

- Rime (Frost), displayed Top
- Killing Machine (Frost), displayed Left/Right

### Glowing Buttons

| Ability               | Triggered by            |
|:--------------------- |:----------------------- |
| Rune Strike           | [counter](./Counter)    |
| Howling Blast (Frost) | Rime (Frost)            |
| Icy Touch             | Killing Machine (Frost) |
| Frost Strike (Frost)  | Killing Machine (Frost) |
| Howling Blast (Frost) | Killing Machine (Frost) |

### Conflict matrix

There is no [conflict](./Conflict) in Wrath Classic because there are only two overlays, and each one is displayed at a different location.

## Cataclysm

The addon almost fully supports Death Knight effects for Cataclysm. The full list is detailed in [#232](../issues/232).

### Spell Alerts

- Crimson Scourge (Blood), displayed Left/Right
- Will of the Necropolis (Blood), displayed Top
- Rime (Frost), displayed Top
- Killing Machine (Frost), displayed Left/Right
- Sudden Doom (Unholy), displayed Left/Right

### Glowing Buttons

| Ability               | Triggered by                   |
|:--------------------- |:------------------------------ |
| Rune Strike\*         | [counter](./Counter)           |
| Blood Boil            | Crimson Scourge (Blood)        |
| Rune Tap (Blood)      | Will of the Necropolis (Blood) |
| Howling Blast (Frost) | Rime (Frost)                   |
| Icy Touch             | Rime (Frost)                   |
| Obliterate            | Killing Machine (Frost)        |
| Frost Strike (Frost)  | Killing Machine (Frost)        |
| Death Coil            | Sudden Doom (Unholy)           |

\* Rune Strike currently does not detect current presence, cf. [#229](../issues/229).

There is currently no glowing button for Bone Shield. This will have to wait for [#231](../issues/231).

### Conflict matrix

The [conflict matrix](./conflict.md#conflict-matrix) lists potential conflicts between spell alerts displayed at the same location, and what was done to limit their impact.

| Top                            | WoTN      | Rime      |
| ------------------------------ |:---------:|:---------:|
| Will of the Necropolis (Blood) |           | Too deep  |
| Rime (Frost)                   | Too deep  |           |


| Left/Right              | CS        | KM        | SD        |
| ----------------------- |:---------:|:---------:|:---------:|
| Crimson Scourge (Blood) |           | Too deep  | Too deep  |
| Killing Machine (Frost) | Too deep  |           | Too deep  |
| Sudden Doom (Unholy)    | Too deep  | Too deep  |           |

