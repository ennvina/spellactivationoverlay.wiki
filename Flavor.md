A **flavor** is a specific packaging, one for each audience.

## Support

The addon officially supports the following flavors:
- **Vanilla** for [Classic Era](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Classic), including [Hardcore](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Classic_Hardcore), [Season of Discovery](https://warcraft.wiki.gg/wiki/World_of_Warcraft_Classic:_Season_of_Discovery) and [20th Anniversary Edition](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Classic_20th_Anniversary_Edition)
- **TBC** for [The Burning Crusade Classic Anniversary Edition](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Burning_Crusade_Classic_Anniversary_Edition)
- **Wrath** for [Wrath of the Lich King Classic](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Wrath_of_the_Lich_King_Classic), including [Titan Reforged: Wrath](https://warcraft.wiki.gg/wiki/Titan_Reforged_-_Chrono)
- **Cata** for [Cataclysm Classic](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Cataclysm_Classic)
- **MoP** for [Mists of Pandaria Classic](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Mists_of_Pandaria_Classic)

The following flavors are in development:
- **Retail** for [Modern](https://warcraft.wiki.gg/wiki/Retail), currently in _alpha_ phase
- **Forever** for [Forever](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Forever), currently in _beta_ phase

There are also special flavors:
- **Universal** is a build that works across all flavors; a player can choose to download this package once and use it on all flavors s/he is playing
- **Necrosis** is a subset meant to be embedded in [Necrosis](https://www.curseforge.com/wow/addons/necrosis-tbc-classic-bcc-for), focused on the Warlock class

### Other flavors

There is no flavor that supports officially [Season of Mastery](https://warcraft.wiki.gg/wiki/World_of_Warcraft_Classic:_Season_of_Mastery) nor the non-anniversary [Burning Crusade Classic](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Burning_Crusade_Classic), because they existed prior to the initial development of the addon, which started with Wrath of the Lich King Classic. With that said, the addon is _theoretically_ compatible with those versions of the game. It is just impossible to tell with 100% certainty, because these versions are no longer available to run tests.

Season of Discovery introduced [runes](https://warcraft.wiki.gg/wiki/Rune_system) to Classic Era. Because players who play Season of Discovery are playing under the same installation as Classic Era, there is no dedicated "Season of Discovery" flavor. The Vanilla flavor includes code for both _unseasoned_ Classic Era and Season of Discovery. Because of that, a player of Classic Era who does not play Season of Discoery needs to download an addon which is heavier than required, but it is still lighter than downloading Universal.

## Packaging

Each flavor has its own packaging, allowing players to download an addon with no more files than what they need. An exception to this rule is Classic Era players who do not play Season of Discovery but still need to download files associated to it, as mentioned [earlier in this article](#other-flavors).

### Forever

Forever packaging removes code related to Death Knight and Monk, because there are no such classes yet.

Forever packaging removes most textures because game files are based on Retail, which already has almost all textures.

### Vanilla

Vanilla packaging removes code related to Death Knight and Monk, because there are no such classes yet.

### Wrath of the Lich King

Wrath packaging removes code related to Monk because there is no such class yet.

### Cataclysm

Cataclysm packaging removes code related to Monk because there is no such class yet.

Cataclysm packaging removes some spell alert [textures](./Texture) because they are already embedded in native game files.

The packaging also removes the generic spell alert sound, already embedded in native game files.

### Mists of Pandaria

Mists of Pandaria follows the same rules as Cataclysm, with two differences
- The Monk class is included
- The packaging removes even less textures

### Retail

Retail removes no classes and no textures because, almost by definition, Modern WoW has the most up-to-date version of the game client, including its data.

However, the sound file is _not_ removed, because for some reason the sound file for spell alerts is silent in Modern's game files.

## Re-inventing effects

The SpellActivationOverlay functionality was introduced in [Cataclysm](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Cataclysm). Because of that, effects prior to Cataclysm had to be invented. This is especially true for [overlays](./Overlay).

Ideally, an effect has not changed at all throughout its entire lifespan, in which case its texture and position can be re-used. This is by far the easiest situation to work with.

Sometimes, however, there is either no such effect in [Modern WoW](https://warcraft.wiki.gg/wiki/Retail), or the effect has changed significantly since then. In this case, some freedom was necessary to propose effects to this newfound land. It may cause some discrepancies, such as having different visuals for different flavors for the same effect. There is no perfect solution to this. Even Blizzard Entertainement has to deal with it every other expansion.
