World of Warcraft: Forever is a new instance of World of Warcraft, separate from Modern WoW and WoW Classic. WoW Forever was announced at Blizzcon 2026 and launches on November 4th, 2026.

## Progress

WoW Forever is handled as a new [Flavor](./Flavor.md).

The development of Forever must follow either Classic or Modern design
- WoW Classic is very friendly with addons; the game shares a lot of information both in combat and out of combat
- In Modern Wow, starting with Midnight, addons are much more restricted about what kind of information is available, when, and how to use it

WoW Forever falls in the latter category. Because of that, many features that were available in Classic versions of the addon have to be redesigned for WoW Forever. The [Forever Progress issue](../issues/485) tries to track everything that needs to be done.

## Known Limitations

The sections tries to compile an exhaustive list of features that were available in Classic versions of the addon but are not available in Forever. It also tries to estimate whether these limitations can be resolved.

Glowing Buttons are not supported for auras e.g, Shadow Bolt for Nightfall
- It is unsure whether Glowing Buttons can become a reality with auras
- Non-auras Glowing Buttons, such as Warrior's Execute, do work

Aura-based Spell Alerts support countdown text through the Spell Alert Text Countdown option
- The text size is adjustable; setting it to zero hides the countdown
- The Spell Alert Visual Countdown option makes Left, Right, and Top overlays shrink toward the center as time runs out
- Other positions and alert types may not support the shrinking effect

Most Spell Alerts cannot have different visuals based on number of stacks
- Because of that, some effects have been postponed
- Alternatives are being evaluated

Most Spell Alerts do not support Sound Effects
- Some sound alternatives are being evaluated
- If support is possible, it will be probably similar to Classic's sound

Custom effects are not supported
- This includes things like Mage's Freeze effect
- There is no ETA on this matter, as it requires further investigation

Non-exclusive execute-like effects are not supported
- 'Non-exclusive execute' means a spell that can be cast at any time
- This includes things like Priest's Shadow Word: Death
- Excusive execute, such as Warrior's Execute, are correctly supported

Some effects are supported only outside dungeons and raids
- For example, Paladin's Exorcism will _not_ work in a dungeon or raid
- This is a limitation wanted by Blizzard and unlikely to change, sorry

For some Spell Alerts disabling them from the Options Panel has no effect
- On the other hand, disabling a Glowing Button always work

Druid's Omen of Clarity may not work right after learning Cat/Bear form
- This is a one-time issue happening when finishing their respective quests
- Simply logging out and logging back in fixes the issue

Stance-based visuals may display a short ghost when switching stance
- Druid's Omen of Clarity may trigger that issue when visuals go red/green
- The issue does not trigger if the stance never changes during the effect