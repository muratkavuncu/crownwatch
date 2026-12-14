# Crownwatch backlog

Work loop rules:
- Do the top unchecked item, one item per round.
- Verify it in the browser (file:///D:/Crownwatch/index.html) at 568×320, 844×390 and 1440×900. The console must be clean.
- Add a dated section to PROGRESS.md (in Turkish), then commit and push.
- Check the item here with the commit hash. If an item turns out to be too risky or unclear, move it to "Parked" with a reason.
- Keep balance unchanged unless the item is about balance. Check it with the seeded bot sim: same seeds, old vs new.

## Up next
- [x] (c0c51aa) Relic feedback: give each new relic a visible moment when it fires. Ideas: a short white slash on Headsman's Axe kills, a gold sparkle and coin jingle on Midas drops, a red "Last Stand" pulse on the keep while it is active, and a bright trail on the Split Fletching bounce.
- [x] (8913e8d) First-run hints (most existed already; added the Upgrades pulse and an Aim hint): in the first campaign only, pulse the Upgrades button the first time gold covers an upgrade. Explain the Aim button once, at wave 3. Explain Rally and Frost Bell once, at the first wave where an archer or wolf appears. All hints skippable, shown once, stored in prefs.
- [x] (fecbf7f) Tap-to-strike: tapping the battlefield fires a single empowered bolt at the tapped enemy (e.g. 3× damage) on a 12 s cooldown, with a cooldown ring at the touch point. This adds agency between ability casts.
- [x] (0a29550) Wave-clear recap: on the break screen, show a 1-line summary (kills, gold, damage taken) and the next wave's threat, so breaks feel like a beat rather than dead time.
- [x] (efe4bb9) Sound polish for new features: relic pick sting variants, Aim toggle click, Midas jingle, execute chop (all synthesized through the existing `compose()`/`voice()`).
- [x] (2ec5345) Endless mode goals: after wave 30, give every 5th endless wave a named modifier (e.g. "Iron tide: +armor", "Wolf moon: riders double") and track best endless wave on the menu.
- [x] (276632f) Accessibility: a larger-text option in settings, and a colour-blind safe option for the damage, crit and status colours.
- [x] (9505178) Mobile performance: measure frame time with many enemies at 3×. Cap particles and trail points adaptively if frames exceed 16 ms.
- [x] (bc8e8a1) Relic reminder in battle: show small icons for held relics under the HUD (or in the pause menu on phones). Tapping one shows its name and effect, so players don't forget what they drafted ten waves ago.
- [x] (7f7ab01) Guide book entries for new systems: add short pages for relics (what each does), Endless modifiers, Aim and tap-to-strike, so the book matches the game.
- [x] (3df6a31) Haptics on Android: a short `navigator.vibrate` on keep hits, boss arrival and execute, with a settings toggle. Skip silently where it is unsupported (iOS Safari).
- [x] (e1017ad) Share a run: on the victory/defeat screen, a "Copy result" button that puts a short text on the clipboard (mode, wave reached, seal, relics, best hit, the game link). Players already share by sending the link; this gives them something to brag with.
- [x] (14f28f1) Strike discoverability: the wave 7 hint is text only. The first time strike is ready in a campaign, pulse a small crosshair over the nearest foe for 2 s, so players learn by seeing it. Shown once, stored in prefs.
- [x] (8b6d11b) Settings touch size on small phones: with six rows the right-hand buttons are 37 px tall at 568×320, under the 44 px touch guideline. Use two columns for the toggles on short screens.
- [x] (5bcc509) Personal records page in the Royal court: best wave per mode, best Endless wave, highest hit, most relics in one run, total kills. Track these as new fields in the existing save, with validation.
- [x] (4193da0) New record callout: on the victory/defeat screen, mark any stat that beat its Records value (gold "New record" tag beside the row), so the Records tab pays off right away.
- [x] (bb807ff) Keyboard strike on desktop (F, since S is slow motion): press S to strike the foe nearest the gate, with the same cooldown and message as tapping. Mention it in the Relics guide page.
- [x] (4f6b87d) Victories and play time in Records: count campaign wins per mode and total minutes played (from the fixed-step tick, not wall clock), validated like the other record fields.
- [x] (da46957) Undo a mis-tapped upgrade: for 3 s after buying an upgrade, show "Undo" on that card and refund in full. On phones the upgrade grid is dense and a wrong tap costs a wave's gold.
- [x] (6cc340b) Run history in Records: keep the last 5 finished campaigns (mode, seal, wave reached, won/lost, relics) in the court save, validated on load, shown under the records.
- [x] (4dc8d2d) Play offline / add to home screen (the in-app browser pane refuses service worker scripts on some origins; confirm offline launch on a phone): a web app manifest and a small service worker that caches index.html and assets, so a friend's phone can install the game and play without signal. This needs two small extra files next to index.html; check that GitHub Pages serves them.
- [x] (f51a112) Keyboard help overlay on desktop: press ? (or H) to show every shortcut (Q, E, F, T, S, Space, Esc, mute key) on one small panel. The keys exist but are only scattered through the guide.
- [x] (26420a1) Daily quests at a glance: a small line on the main menu under Start Campaign ("Quests 1/3 · next crown: defeat 40 foes"), so the Royal court's daily goals are visible without opening it.
- [x] (11d990b) Erase progress (placed in Records, Settings is full): a two-step "Erase all progress" (tap, then confirm within 4 s) that clears the run, best waves, court and records. Useful for handing the phone to a friend for a fresh start.
- [x] (54f1a38) Boss intro card: when a boss wave starts, show its name and one-line weakness for 2 s (e.g. "Ogre Warlord · slow, hits the wall hard: buy Stone walls"), so the hardest waves teach instead of just punishing.
- [x] (already in place: background() on visibilitychange/pagehide) Auto-pause when the tab or app goes to the background mid-wave (visibilitychange), so a phone call or app switch never costs the keep.
- [x] (a0dc38f) Wave preview on the break banner: small enemy icons with counts for the next wave, instead of text only, so players can plan Frost/Rally at a glance.
- [x] (735a24f) Low keep warning: when tower HP drops under 30% during a wave, pulse the HP bar red and show one hint per wave ("The keep is failing! Rally and Frost Bell can turn the tide"), so players notice in time to react.
- [x] (f3c255a) Remember game speed: keep the chosen 1×/2×/3× across waves and runs (prefs), instead of resetting to 1× on every start.
- [x] (dc8459f) Tap a figure in the break banner's wave preview to open that foe's guide page, since the icons replaced the names.
- [x] (f8305e2) Damage by source on the result screen: arrows, fire, moat, strike and relics as small bars, so players see which upgrades paid off.
- [x] (9b2bf0d) New best wave toast: the moment a run passes the player's previous best wave (when there is one), show a short gold "New best wave!" message with a sound, once per run, so records feel earned during play and not only on the result screen.
- [x] (072fa44) Number keys 1/2/3 set game speed on a keyboard, listed in the keyboard help overlay.
- [x] (15eec29) Copy result: add the top two damage sources (e.g. "Arrows 48% · Seals 19%") to the shared text.
- [x] (f60f548) Run time: show the battle time of the run (mm:ss) on the result/pause screen and in the copied result, so players can compare runs.
- [x] (04f65d8) Lifetime damage by source on the Records tab: add each run's damage-by-source to court records and show the overall shares, so long-term play style is visible.
- [x] (b73464f) Ability use counts on the result screen hint: count Rally, Frost Bell and Strike casts per run and add them to the copied result.
- [x] (c616c57) Daily quests on the pause screen: show "Quests 1/3 · next goal 3/4" under the stats while paused, so players can check progress mid-run without leaving.
- [x] (14cdef0) Build label in Settings: a small "Build 2026-12-14" line, so a friend reporting a bug can say which version they played.
- [x] (2a7377c) Lifetime ability uses on Records: total Rally, Frost Bell and Strike uses across runs, from the per-run counts.
- [x] (738f9d0) Counter hint in the upgrade shop: during a break, mark one upgrade that best answers the next wave (from scouts(n)), e.g. Piercing before a shield wave, Range before archers or a dragon, Fire rate before wolf riders, Damage before knights. Show a small "Next wave" tag on that upgrade card, only when the player can afford it or is close. No balance change.
- [x] (5c8ef20) Unspent gold nudge: if a break ends with gold above three times the cheapest affordable upgrade, show a one-line hint once per campaign ("Gold left unspent: upgrades work between waves"). Stored in the tips bitmask.
- [x] (b59c520) Desktop upgrade keys: during a break with the upgrade sheet open, keys Z X C V B N , . (Q/E/T stay abilities) buy the upgrade cards in screen order, with the key letter drawn on each card at w≥700. Add the row to the key help.
- [x] (af5fe9d) Range ring feedback: after buying Range (and while hovering the Range card on desktop), draw the tower's attack radius as a soft gold ring on the battlefield for about 1.5 s, so the upgrade's effect is visible. No balance change.
- [x] (cf2fce1) Boss bar half-health marker: draw a small notch at 50% on the boss health bar, since every boss changes behaviour there (counsel text already says so). Flash the notch when the boss crosses it.
- [x] (a6e7d02) Gamepad support (desktop): left stick or d-pad moves a focus highlight across buttons, A presses, B goes back/pauses, LB/RB cast Rally and Frost Bell, Start pauses. Use the Gamepad API with polling in the main loop; no effect when no pad is connected.
- [x] (0c7994d) Restart from the pause menu: next to Main menu, a "Restart" button (two-tap confirm) that starts the same mode and seal again, so a bad opening does not need a trip through the menus.
- [x] (2b5c016) Low keep heartbeat: while the keep is under 30% health, play a soft synthesized heartbeat every ~0.9 s (through the existing sound helpers, respects the effects volume and mute), speeding up under 15%.
- [x] (b63b8cf) Wave timer in the HUD on desktop: a small "0:42" since the wave started next to the wave number at w≥700, to help players judge their clear speed in Endless.
- [x] (d263dba) Enter calls the next wave early: during the break on the battle screen, Enter does what the early-call button does (same gold reward), and the keyboard help lists it.
- [x] (2e10f8b) Gamepad rumble: when a standard pad with a vibration actuator is in use, mirror the existing phone vibrations (keep hit, low keep, boss arrival) as short dual-rumble pulses, respecting the Vibration setting.
- [x] (d6fdf35) Fastest wave in the run summary: track the quickest cleared wave (number and time, from the new wave timer) and show it on the result screen and in Copy result.
- [x] (7e81e38) Pause when the gamepad disconnects: if the pad in use goes away mid-battle, pause the game and say why, so a flat battery does not cost the keep.
- [x] (0816a79) Enter label on the early-call button (desktop): show a small "Enter" key tag on the break card's early-call button at W≥700, like the card key labels.
- [x] (662d611) All-time fastest wave in Records: keep the quickest wave clear across runs in the court save and show it as a Records row.
- [x] (17d0078) Tab cycles the upgrade tabs: on the battle screen (or the open shop sheet), Tab / Shift+Tab move between Weapon, Tower and Economy so the card keys reach every card without the mouse; listed in the keyboard help.
- [x] (c10df4b) Gamepad LT/RT switch upgrade tabs, and the gamepad help row mentions it.
- [ ] Undo a mistaken purchase: for 3 s after buying a level (and before any other purchase or wave change), show "Undo" in the notice; tapping it, or pressing Backspace, refunds the exact cost and removes the level.

## Parked
- Ogre wall (wave 10), 13 Dec 2026, Claude:
  - The old bot never cast abilities, because `game.cast` refuses while paused. The fixed bot is in `qa/botsim.js` (local only, since `qa/` is excluded from git).
  - With abilities, Standard is healthy: 7/10 wins, average wave 27.8, only 1/10 dies at wave 10.
  - Veteran still dies at wave 10 in 8/10 runs. Ogre −15% HP or −20% damage only moves that to 6/10, and changing the charge speed does nothing.
  - Veteran is the intended hard mode, and the bot's naive buying is the likely limit there. Retuning Codex's balance from this bot would be guesswork, so balance is unchanged.
  - Revisit with real Veteran play feedback, or with a smarter bot that saves for tiers and buys armor before boss waves.
- Smarter bot follow-up, 13 Dec 2026, Claude: closed with no balance change. The smarter bot is `botRunSmart` in `qa/botsim.js` (10 seeds, Veteran):
  - Naive bot: 1 win, 8 runs die at wave 10.
  - Smart bot: 9 wins, none die at wave 10.
  - Smart buying without strike: 4 wins, 4 die at wave 10.
  - Naive buying with strike: 2 wins, 2 die at wave 10.
  - Standard with the smart bot: 10 wins.
  - The wall is a strategy check, not a tuning bug, and the 60% threshold for tuning was not met.
  - Watch item: a perfect strike every 12 s is worth a lot, and the bot is an upper bound. If real players find Veteran easy, lower `C.strike.power` from 3 to 2.5 first.

## Done
- [x] Relic drafts every 5 waves, plus 8 mechanic and seal-synergy relics (0b3f9eb)
- [x] UI layout pass: one-tap buy, speed cycle, gold pill, guide and sound moved to the pause menu (b2903a4)
- [x] Target priority and first-run quick start (ee04057)
