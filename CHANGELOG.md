# Changelog

## Unreleased (2026-11-14)

### Gameplay fixes
- Six Soak abilities now clear both vanilla Wet effects from their Soak targets with linked gameplay enabled.

### Fixed (2026-12-05, found by a scan of effect names against the 0.10.7 game; not yet tested in game)
- Brine Skin's reflect now works: it uses the game's thorns (damage_reflect did nothing).
- Fog Bank now really soaks creatures that walk into it with 1 Wet stack: it summons the mod's Dense Fog, which carries that on-enter effect (the old on_enter_apply_stack key did nothing).
- (2026-12-06) Fluid Body's extender rule fired for every creature that took damage; it now only fires for you, from level 19, and stops when you turn Fluid Body off on the Skills screen. With the extender the interim on-attack roll is removed, so the two never both fire.

### Added
- Custom sound effects for 10 abilities (Stable Audio, built from Noise Alchemy / Dark Fantasy Studio reference sounds; credit in the mod description). Mod combat sounds are new to Soulash 2, so please report any ability that plays no sound.
- Rare site Drowned Font with a recruitable Hydrostatic Adept.
- Water and Greater Water Elementals sway.
- Optional Soulash Extender support (needs the Variants plugin in Mode=active and the MagicScaling plugin): the knockback collision damage of Deluge, Geyser Burst, Water Bolt, Water Splash, Waterfall Blast and Whirlpool Blast scales with Magic Power instead of Strength. Not yet tested in game.

### Changed
- Mod description now states that the mod was implemented with the aid of AI tools.
- Bleed per damage brought closer to vanilla (the game's Open Wound gives 0.2 bleed stacks per point of damage): Water Jet 0.3 (was 3), Geyser Burst 0.2 (was 1), Pinprick Bleed 0.2 (was 1). Tooltips updated. Not yet tested in game.

### Fixed
- Soak lasted 50 turns while its tooltip says 6; it lasts 6 turns again, as at first release. Not yet tested in game.
- Water Jet and Water Splash tooltips (raw token / "0 turns").
- Fog Bank sped up creatures in the fog instead of slowing them; it now slows.
- The Hydromantic Collegium did not show up in the build list: it had no building group or minimum area, which every buildable vanilla building has. It is now listed under Military, with a minimum area of 30. Not yet tested in game.

## Earlier history

- 2026-10-25: Add interim Fluid Body deflection trigger
- 2026-10-23: Update collegium and map metadata
- 2026-10-17: New art and icons generated via my local sd pipeline and new animations that are more fitting then just reusing the game animations
- 2026-10-12: Finally should be free of building issues
- 2026-10-09: Passive fixes
- 2026-10-07: Fixed waterfall blast error changed it so it applies 5 stacks of the soaking wet debuff
- 2026-10-07: Trainer should finally work
- 2026-10-04: Update still needs trainers wired
- 2026-09-30: Small fixes
- 2026-09-29: Mostly amp related changes removed the magic scaling bleed swapped for bleed per damage instead so it fully counts as bleed and is still able to scale from improvements to damage indirectly
- 2026-09-27: First release
