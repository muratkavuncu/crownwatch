# Crownwatch

## What's new in the visual overhaul

The valley now changes from sunlit mountain country to a moonlit siege. The keep shows damage as you lose health. Watch for the dragon's wingbeats, the warlord's swing, flying gold and the arcane cannon's burst. All five weapons and all nine enemy types have new artwork. The controls, prices, difficulty and save format are unchanged.

## Visual overhaul checklist

- [x] **Sprite system.** Offscreen Canvas 2D artwork is painted at twice its logical resolution. Shared static layers, individual equipment, unit parts, animation frames, projectiles, effects and interface textures are cached. Enemy parts are baked on first use. No external assets or dependencies.
- [x] **Painting and lighting.** Layered Bézier silhouettes, directional gradients, top-left highlights, darker rims, material grain, small surface marks and soft contact shadows.
- [x] **Keep.** Shaded stone courses, mortar, chipped blocks, crenellations, plank door, metal hinges, glowing night windows, moss, ivy, waving standard and hanging banner. Cracks, smoke and fires follow current HP.
- [x] **Weapons.** Longbow and string, steel-fitted crossbow, rope-bound ballista, fire-bucket catapult and rune cannon. Each has its own recoil and projectile artwork.
- [x] **Units.** Militia, wolf rider, knight, archer, ram, shield bearer, ogre, dragon and Dark King. Eight-pose articulated motion, attack poses, rolling wheels, wing flaps and club swings. White tint for the first 80 ms of the hit timer, then a falling, fading death with fragments.
- [x] **Landscape.** Moving sky and clouds, snowy peaks, wooded hills, river, distant castle, foreground trees and road. Parallax, grass, flowers, rocks, fence posts, daytime, sunset and night grading, stars, moon and lit windows.
- [x] **Combat effects.** Projectile trails, sparks, dust, impact flashes, explosions, magic rings, smoke, fire, coins flying to the HUD, additive bloom and vignette.
- [x] **Atmosphere.** Drifting clouds, birds, falling leaves, rain, fireflies and flickering sconces.
- [x] **Interface.** Gilded crest, dimensional title, parchment cards, wood panels, metal corners and studs, 14 upgrade icons, hover and press feedback. Landscape shop and desktop controls retained.
- [x] **Performance implementation.** Static layers and reusable 2× sprites, capped device pixel ratio of 2, compact limits of 88 ordinary particles, 120 total particles including text and 28 transient effects. The all-unit inspection scene cached about 80 MiB of uncompressed sprite pixels.
- [ ] **Hardware verification only.** Sustained 60 fps on an actual iPhone and Safari-specific rendering remain unmeasured. No physical iPhone was available.

### Verification of the visual build

- Compared seeded simulations against the pre-overhaul file. All 32 logged checkpoints matched on each difficulty, including a wave 15 save restore, 686 kills at campaign victory and the unupgraded defeat. Both runs entered wave 31. No balance or serialization changes.
- Inspected browser renders of the title, landscape, units, each weapon tier, day and night lighting, damaged tower, spells, mobile combat and mobile shop. Revised foliage, armor, face visibility and boss label placement after inspection.
- Headless Edge exercised walking, attacks, white hit tint, death cleanup, the compact and desktop controls, pointer buying, pause, saved campaign recovery, victory and endless mode. Checked touch target bounds and overlaps, including 844 × 390 and the 750 × 369 safe-area simulation.

## Earlier gameplay and mobile updates
- Play in landscape on a phone. Open Upgrades to pause the battle, tap a card to inspect it and tap Buy to spend gold. The ? button opens the field guide. On desktop, toggle Info to inspect upgrades and abilities.
- Rally speeds up volleys. Frost Bell slows enemies and their attacks. Tap either ability or press Q or E.
- Choose relics after waves 5, 12, 19 and 25. Pause to review your collection.
- Scout upcoming assaults, counter each boss's second phase and try Veteran for a separate record. Watch the valley change from drifting leaves to rain and fireflies.

## Campaign work


Open D:/Crownwatch/index.html in a browser. See DESIGN_REVIEW.md for rationale.

- [x] Validate saves and fix combat edge cases so an interrupted run stays playable.
- [x] Add Rally and Frost Bell with separate cooldowns so timing matters during a wave.
- [x] Offer a choice of relics at milestones so each campaign can develop a different specialty.
- [x] Give each boss a visible second phase so players can anticipate and counter its strongest move.
- [x] Show scouting reports and a tier preview so players can plan purchases before a threat arrives.
- [x] Add a Veteran campaign with a separate record so experienced players have a reason to return.
- [x] Enrich the landscape and tower lighting with weather and moving wildlife to mark campaign chapters.
- [x] Tune the full campaign against several builds so good decisions matter through the final siege.

Verified through item 8 with automated start, save recovery, campaign victory, endless and loss checks. All planned work complete.

## iPhone Safari follow-up
- [x] Safe-area canvas, Home Screen metadata and input
- [x] Landscape controls, upgrade sheet and tap info
- [x] Layout and regression tests

## Verification
- Preserved the original 30 waves, five weapon tiers, upgrade tabs, Web Audio, speed controls, stats, victory and endless mode. Existing v1 runs inherit defaults for new fields.
- Simulated several build paths on Standard and Veteran. Checked a legacy save and mid-wave restoration. Verified defeat, victory and wave 31.
- Headless Edge rendered the compact title, battle, shop, relics, wave break and boss warning at 750 × 369 CSS pixels with 2× backing resolution. Tested 844 × 390 and additional sizes from 568 × 240 to 1440 × 900. Checked buttons for overlaps, minimum 44 × 44 CSS pixels and bounds. Exercised pointer controls, tier access, pause, help, abilities and desktop Info and Buy.
- Physical iPhone Safari, Home Screen installation and audible playback remain unverified. Saves depend on storage being available in the browser context.

All planned implementation items are complete.

