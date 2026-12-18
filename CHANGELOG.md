# Changelog

## 2026-12-18 — Project paused

- The Partisan Project is paused and deprecated by Liberation of Yantis; README and agent instructions say so.
- The *Walking Through* podcast scripts (`docs/podcast/`) are removed from this repository and the site no longer builds podcast pages.

## 2026-12-07 — Experience combat section: They have taken your land

- The experience page combat section now reads **They have taken your land. Take it back!**, with new copy about the Empire's occupation of Yantis, ambushing the invader and building your Resistance.
- The small eyebrow labels above the headings (Insurgency warfare simulator, Trailer, Combat) are gone from the experience page.

## 2026-12-04 — Intro tutorial: This is Yantis

- The game design doc gains **Intro tutorial: the RPG ambush, “This is Yantis”**: a physical, bodycam opening where two rebels hide from helicopters, check a magazine, kick open an RPG crate and ambush an APC under floating brush-script prompts, ending on the title screen.

## 2026-12-03 — Terrifying combat, gentle acoustic camp

- The game design doc gains **Terrifying combat, gentle acoustic camp**: the switch from chaotic, music-free firefights to the folk music and safety of the camp is the crux of how Partisan should feel, with rules for how the audio changes in each direction.
- The experience page gains a full-width **Will you give your life for the resistance?** section after the trailer, over a looping combat footage slot. It shows a placeholder until `data-clip` points at a local video (own captures only); the clip plays muted and looping, and stays still under reduced motion.

## 2026-11-27 — Top bar: Play on the left; heading weight 560

- **Play** now sits right after the Partisan Project mark. Experience page headings are weight 560, halfway between the earlier 700 and 420.

## 2026-11-27 — Experience page is the homepage

- The site root now opens the experience page. The top bar gains **Home / about** (the experience page; the Partisan Project mark links there too) and a highlighted **Play** button that opens the opening scene, which used to be the root.
- Experience page headings are about 40% lighter (weight 420 instead of 700), set in Bahnschrift Condensed where available.

## 2026-11-27 — Experience page restyle

- The experience page now reads **Project: Partisan** under the eyebrow **Insurgency warfare simulator**, with condensed distressed headings, light film grain, a near-black background with cream and gold accents, cream filled and outlined buttons, gold section numbers and dash lists in the gameplay rows. Still placeholders throughout.

## 2026-11-27 — Experience homepage (placeholder layout)

- New page at `docs/experience.html`, linked from the game design doc hero: a full-width hero, a trailer section with a placeholder video, and four gameplay rows that alternate footage left and right, then a closing call to action. Every image, video and line of copy is a placeholder.

## 2026-11-13 — Weapon Workbench: canted showroom view

- Every rifle in the Weapon Workbench now sits in the StG bench's canted view: rolled 0.2 rad about the bore in the hero and 3/4 views (0.1 at the muzzle, level in left, right and top), from the StG's camera angle, with its vignette over the showroom stage. The sidebar is unchanged.

## 2026-11-13 — StG 44 concept comparison

- Added Magnific · Tripo P2 A and Magnific · Tripo P2 B beside Claude Opus A and Claude Opus B. Both Tripo P2 models also open in the main weapon modder, which now starts with the comparison viewer’s studio lighting and floor.

## 2026-11-12 — StG 44 (2044): two competing rebuilds

- The StG bench now loads a detailed rifle in two versions built from the same base model, with a Rebuild switch: **A · LLM-Rebuild** (rebuilt part by part in code, checked against reference rifles for bolt, ejection port, selector, pins and sights; chamfered throughout) and **B · Neuro-Bash** (the base hull kept, with its blobby parts replaced by parts from free donor rifles).
- The switch keeps the build, finish and wear; attachments re-seat on each rifle's rails. B adds the adjustable stock, which A greys out. The muzzle slot now shows each rifle's own muzzle device.
- Generators: `tools/assets/build-stg44-2044-a.py`, `build-stg44-2044-b.py`, shared `stg44_kit.py` (Blender as a Python module). The earlier rifle built in the browser is retired.

## 2026-11-11 — StG 44 (2044) gunsmith bench

- New bench at `workbench/stg44/`, linked from the Weapon Workbench: a modernised StG 44 built from parts in code, with rails on the receiver, handguard top, underside and both sides.
- Seven slots (optic, laser, weapon light, underbarrel, muzzle, stock, magazine) with 20 parts. Rail parts slide in 10 mm steps by slider or by dragging the part; the stock has a length-of-pull slider.
- Feldgrau, dark grey and two-tone finishes with a wear control that chips paint to bare steel on chamfers and in patches.
- Showroom lighting (warm key, cold rim, studio reflections), a canted default view, and handling sounds from `shared/mech.js` when the rifle is turned or a part is fitted or moved. The build is stored in the page address.

## 2026-11-09 — Yantis culture and marketing notes

- Added Vincent’s emotional core, resistance stakes and typography influences to the culture section; preserved the marketing idea as a short stub.
- Saved six supplied typography images for human review outside the shipped site.

## 2026-10-27 — Recorded campaign acoustic guitar (W34 audio milestone)

- Replaced the synthesized campaign score with a local recording of 3 Acoustic Guitars by Aussens@iter.
- Quieter playback and short loop-edge fades retain campaign music preferences and demo handoff.

## 2026-10-27 — Stable combat loading feedback (W38)

- Combat loading now ends after mission data and game initialization, preventing a loader from remaining over the scenario.
- Loading cards retain their dimensions across changing phase text, progress and errors, including narrow screens.

## 2026-10-22 — Culture of Yantis direction (W41)

- Recorded Mediterranean, southern Balkan and Caucasus influences; analogue, nature-connected homeland contrasted with technologically superior occupiers, reinforcing captured-weapon progression. Added Vincent’s visual-reference notes and Star Wars Rebels aside; art production is planned.

## 2026-10-22 — Loading feedback across gameplay and demos (W38)

- Fixed top-left loader positioning caused by shared status styles. Loaders show phase/resource names, accessible progress and actionable failure messages.
- Real Three.js resource completion counts and equipment-icon progress; unknown work stays visibly indeterminate. Map, combat, band and catalogue have named loading phases.

## 2026-10-22 — Looted weapons and visible medicine actions (W39/W40)

- Replacing Primary in inventory now selects the new weapon even when the sling was active. Verified firing/reloading through live combat inputs.
- Added visible Use medicine buttons alongside H; full-health use preserves supplies and depleted bandages are removed.

## 2026-10-22 — Paper campaign command interface (W37)

- Approved paper menus: left management, bottom circular Play/Pause and time controls, right objectives and recent field reports. Intelligence filters rumours/intercepts; mobile drawers preserve map space.
- Existing island rendering and campaign data/actions retained. W38 loaders, W39 looted primary firing/reload and W40 bandage investigation logged before follow-up work.

- WP-W35/W36: Full-screen combat controls with visible inventory and weapon slots; fixed looted weapon ammunition/switching; added post-victory body recovery before departure. Loot rewards now use recorded handling Foley. Campaign map adds quiet countryside, travelling footsteps, radio and walla with persistent SFX controls.

- WP-W33: Added Yantis culture/music direction, campfire and occupier scene briefs and three YouTube references to the design document. New campaigns fade into an island approach with the Resistance call to arms, dramatic pause, skip/pause and reduced-motion support; existing saves resume normally.

- WP-W29: Fullscreen village dialogue with A/B/C/D choices, saved weekly persuasion rolls, better barter prices and extra healthy volunteers.

## 2026-10-18 — larger campaign approaches

- Add 32–44 metres of covered staging ground to campaign Roadblock, convoy, forest-road, compound, checkpoint and village missions.
- Start the whole rebel squad farther from contact and expand map bounds, keeping objective and extraction areas intact.
- Preserve the authored cave/hilltop defence preparation phases and standalone practice layouts.

## 2026-10-18 — dedicated campaign ambience

- Replace workbench/demo music on campaign entry with a quiet original minor-key plucked-string and soft-string score.
- Keep campaign ambience across map, combat and band pages, preserving mute/volume and the separate saved demo selection.
- Stop outgoing recordings and synthesized tails on track changes; rapid navigation can no longer restart an old source.

## 2026-10-18 — field reports, inventory handling and Roadblock departure

- Add a saved campaign field log with recovery notices, quiet recovery SFX, unconfirmed rumours and intercepted orders.
- Add inventory silhouettes and reliable double-click transfers. Unlock primary dragging/swapping, provide a ground-drop panel, make rigs/backpacks lootable and wearable, and preserve magazines during swaps.
- Explain incompatible magazines and insufficient pocket space; allow Escape to cancel a drag.
- Show Roadblock secured with an explicit Finish raid button after the guards are defeated, leaving time to loot.
- Record larger mission approaches and a separate campaign guitar/string soundtrack as upcoming work.

## 2026-10-18 — rebel follow spacing and cover

- Spread following rebels into staggered rows with separate reachable destinations; blocked slots no longer default to the player’s feet.
- Seek nearby protected cover against visible enemies, hold it briefly after breaking sight, and move on with the leader. Preserve explicit hold/sector orders and reset formation heading when switching characters.
- Record campaign recovery/intelligence event history and fullscreen A/B/C/D persuasion dialogue as the next roadmap milestones.

## 2026-10-18 — ammunition-aware auto-resolve

- Base auto-resolve strength on the selected fighters’ actual carried firearms and compatible ammunition, alongside experience tiers. Dry, unsupported or under-supplied kits cannot bypass combat scarcity.
- Preview the exact ammunition cost and deduct it on both outcomes. Save failure leaves all rounds intact; settlement and reload cannot refund or spend them twice. Show ammunition spent in the recovery report.
- Publish a new fifty-campaign W23 sample in ten-seed chunks and 3,000 equipped-veteran resolver outcomes. Preserve earlier reports as historical baselines; human-play comparison remains open.

## 2026-10-17 — gentler campaign opening and Roadblocks

- Start routine occupiers with slower reactions, wider aim and 35% less incoming damage on the selected difficulty; escalate gradually with occupation response.
- Give the eight healthy starters five Mosin rifles, two TT-33 pistols and one AKM, each with ten owned rounds. Existing saves retain their earned kits. Fix TT magazine calibre matching for reloads.
- Add the Oros Roadblock: exactly four riflemen, two-to-four-rebel deployment, no reinforcements, body looting and a marked extraction zone.
- Show prominent VICTORY/DEFEAT headlines and distinct result cues honoring SFX mute/volume, including the victory spoils screen.

## 2026-10-17 — campaign GUI clarity

- Show the current objective, operation progress, travel order, clock state and real fighter/ammunition readiness on the campaign map. Add visible Find band, Stop travel and Controls actions.
- Group kit and weapon actions with each fighter; add section navigation for fighters, recovery/trade and reserve stash, plus clear empty-stash guidance.
- Improve desktop/phone layouts, readable panels, deployment counts, keyboard activation and reachable modal controls. Status updates continue while paused.

## 2026-10-17 — inventory and body-looting Foley

- Play prominent recorded gun-handling Foley when opening/closing body loot, caches and campaign kits, picking up/placing items, quick-looting, rotating, unloading and ejecting magazines.
- Use quieter feedback for failed placements; bound overlapping voices and honor the tactical SFX mute/volume controls, including active sound tails. Recorded samples load once on interaction, with immediate fallback when unavailable.

## 2026-10-17 — W23 scarce-opening audit

- Add carried weapon/ammunition counts and per-fight ammunition expenditure to the campaign balance harness.
- Publish 100 Mosin-start runs in ten-seed chunks. All 565 auto-resolved fights spent zero rounds, exposing an auto-resolve limitation rather than validating tactical scarcity.
- Record equipment-aware auto-resolve and tactical/barter testing as remaining roadmap work; preserve historical reports.

## 2026-10-17 — scarce campaign start and sniper scope

- Fresh campaigns start with eight healthy fighters carrying Mosin-style rifles and ten rounds each, with an empty reserve stash. Existing earned equipment remains.
- Campaign weapons follow carried inventory: no free class replacement, secondary weapons or grenades; field swaps no longer duplicate the original kit at settlement.
- Snipers hold right-click for a 2.4× scope and directional sight up to 90 metres, with left-click firing. Cover and smoke still block sight; Escape and interrupted controls cancel safely.

## 2026-10-16 — campaign balance harness (Codex)

- Add a fifty-seed campaign harness with ten-seed resumable checkpoints, shared game rules, explicit non-reached milestones and machine-readable pacing reports.
- Publish baseline and paired early-recovery results. Both flag missing promotion progression under auto-resolve-only play; preserve the findings and limits rather than adjusting gameplay from incomplete evidence.

## 2026-10-15 — occupation escalation

- Add four response tiers driven by the named band and liberated territory. Explain current strength and the next tier in Party and show the response before encounters.
- Higher tiers bring larger hunter columns, earlier heat activation, faster reactions, tighter fire and more specialist equipment. Hunter missions field their exact displayed strength; settlement and convoy counts stay authoritative.
- Save the response with each deployment. Auto-resolve reflects tougher enemies in its odds and wound forecast. Add a deterministic response-curve harness.

## 2026-10-15 — village recruits and barter

- Barter spare equipment and recovered valuables for finite weekly village supplies. Liberated villages offer better rates and larger stock; campaign camps no longer have a trader. Practice trading is unchanged.
- Recruit healthy tier-one volunteers at liberated villages, with weekly quotas, meal costs and an 18-fighter band limit. Select them for the next mission and promote normally.
- Preview exchanges before committing. Failed storage leaves equipment and volunteers unchanged; saved weekly stocks survive reload. Combat recovery reports now show consistent barter values.

## 2026-10-15 — territory and counterattacks

- Liberated settlements provide four weekly meals; each adds six hours of wound recovery during rest.
- After a day, the nearest eligible occupation garrison sends a saved column of up to 24 soldiers. Intercept or defend against it; an unattended six-hour siege or lost defence returns the settlement to occupation.
- Counterattack troops come from the sending garrison. Map labels and province cards show current ownership and defender counts.

## 2026-10-14 — settlement assaults

- Choose a supply raid or liberation assault. Tactical defenders now match the saved garrison and militia, with at most 24 active at once and reserves arriving in groups. Night conditions carry through.
- Raids and failed assaults reduce the remaining defenders; only a won liberation assault changes ownership.

## 2026-10-14 — healthy campaign start and limited auto-resolve

- Start fresh campaigns with nine reserve items instead of the generous demo depot; carried kits remain separate and existing saved inventories are preserved.
- Add detailed recovery screens after every campaign mission and auto-resolve: mission loot, convoy cargo, valuables, net carried-kit additions and expandable returned kits. Debrief reload shows the same stored report.
- Correct the map’s initial band card to eight fit fighters and zero wounded. Fresh saves start healthy; continuing a campaign preserves wounds earned in play.
- Offer seeded auto-resolve for lopsided encounters and the Orion patrol, with selected-squad odds and expected wounds shown first. Exclude captures, Fort Orion and defences; reduce recovered loot/cargo by 25%.
- Apply results once through campaign settlement, with safe retry when storage fails. Refresh the campaign roadmap to reflect the shipped clock, world, convoy and hunter systems.

## 2026-10-14 — weapon attachment fitting

- Fit shared attachments to authored seats on all 12 weapon variants, with low scope rings, visible adapter rails, correctly oriented lights and AK drums, and magazine clearance for underbarrel parts. Fictional combinations such as G3 + GP-25 remain available.
- Preserve fixed chassis and trigger guards during stock, magazine and grip swaps; correct floating triggers, charging handles and sling endpoints.
- Add a reproducible 446-choice visual audit and browser checks for interacting selections, rail extremes and alternate handguards.

## 2026-10-13 — separate gameplay and demo loading

- Give the sprite campaign map and 3D overworld demo separate entry points; remove the implicit operator-rig fallback from party construction. Keep terrain and original 3D convoy vehicles.
- Move shared handling sounds out of the weapon-demo directory so the campaign band screen has no demo imports.
- Add transitive import-boundary tests and browser request checks through the shell, map, band and mission; check standalone demo startup separately.

## 2026-10-09 — 3D campaign convoys and faction art direction

- Restore the original truck, M-ATV and Humvee models on the default 2.5D campaign map while keeping sprite people. Vehicle loading is separate from the optional 3D operator/weapon modules.
- Add occupier/insurgent silhouette, clothing and face-covering rules to the graphics, campaign and master roadmaps and character work packets. Faction appearance changes remain planned work.


## 2026-10-09 — paused-map performance and campaign fixes

- Stop continuous GPU submissions for a paused, settled map; camera input, resizing and ground clicks wake it immediately.
- Reuse convoy interpolation vectors, skip unchanged paused transforms and party-card DOM, and synchronize shadow-camera work with shadow refresh.
- Preserve saved speed and pause after leaving an encounter; show the actual fit roster on the map token, refresh trade summaries immediately and restore convoy orientation correctly.
- Fix the hosted operator reload timeout by waiting for DOM readiness before the existing model-readiness assertions.
- Hosted main passed build/unit/deploy, general smoke, campaign bridge/travel/loop and inventory; later character tests and accessibility remain pending.


## 2026-10-08 — campaign vertical-slice integration

- Make the 2.5D island the default campaign map; retain the fully 3D map as a Dev tools demo and redirect old map25 links.
- Reduce map render resolution, post-process sampling and shadow cost; lazy-load 3D models, replace terrain triangle picking, throttle route/label updates and skip hidden tabs. CPU picking benchmark: 3.686 → 0.0063 ms median; browser FPS remains to be measured.
- Scale tactical health bars and returned wound classification against each fighter’s maximum HP.
- Start all seven mission types with eight rebels and 180 base HP; deploy six to nine fit fighters with exact identities, preserve old-save progression, and keep wounded fighters out.
- Add safe-haven rest and trade, persistent convoy movement and Operation Foothold's convoy/three-victory/Fort Orion objective. Prevent duplicate deployments and navigation after failed campaign saves.
- Reconcile the master/campaign roadmaps with implemented systems, remaining strategic work and explicit vertical-slice acceptance. Updated combat replay fixtures reflect the intentional roster/health change.
- Browser/device validation remains pending because this cloud sandbox blocks Chromium sockets; no achieved frame-rate claim is made.


Format: [Keep a Changelog](https://keepachangelog.com/). Versions follow SemVer; `VERSION` and `index.html` change together.

## [Unreleased]

### Added (mission talk)
- **Banter and barks in Partisan Tactical** (`convoy/banter.js`, lines in `convoy/banter-lines.js`): while nothing is happening, two militia near each other hold a whole conversation in CRPG-style bubbles, the speaker's name on top and the line wrapped, one line at a time for as long as it takes to read: the olive farm north of Agios Mynerios, letters baked into bread in Kastro, the bells of Agia Marina melted for shell casings, Father Stavros's bell tower at Vrisi. Soldiers the rebels are close enough to overhear talk too: rotations home that never come, the same road at the same time every week, the old woman who spat at a boot in Kastro. 18 militia and 16 soldier conversations, dealt without repeats; a shot cuts the talk short. In a fight, combat barks: kills, casualties by name, reloads, hits, low on rounds and out, pinned, and the army's taunts, in varied words, seeded so a replay says the same.

### Added (inventory screen, TAC-C-11)
- **Order a teammate to loot** (L): with rebels selected (Tab), point at a body, crate or wreck and press **L**; they walk over, search it and take what fits their own weapon (magazines with rounds, loose rounds) and any medicine, as far as their rig and pockets hold, then say what they took.
- **Supply crates and medicine** (`convoy/kit-ammo.js`, `shared/inventory/meds.js`): the crates in the levels (the checkpoint's stores, the village depot, the compound and the cave) are supply caches to search with E: a little ammunition, sometimes a medkit, a grenade or a rifle. Medicine works: **H** or a double click on a bandage or a medkit heals from its pool of points (an AI-2 holds 100 and gives up to 50 a use; a bandage two uses of 15) and shows what is left in it (`AI-2 50/100`). In a mission it heals your rebel; on the campaign map's kit screen it shortens a wounded fighter's time to heal.
- **The army counts its rounds too** (`convoy/kit-ammo.js`, WP-S11): in Partisan Tactical every soldier carries a real kit (the 60-round issue) and spends real rounds; a body holds exactly what its soldier had left, not a rolled guess. A fighter on either side who runs dry takes a magazine (or thumbs loose rounds into their own) off a body within a few metres and says so; with none near, they call for ammunition. A rebel who goes down is carried off with their kit.
- **Kits come home** (`shared/campaign/encounter.js`, `map/kit-screen.js`): in a campaign each fighter's grid kit travels with them into the mission and comes back as it is after the fight: rounds spent stay spent, magazines and rounds looted come home. A withdrawn mission brings the kits back as they left. A fighter promoted into a class with another weapon is issued a new kit in the field, and the old one goes to the band's **armoury**. On the map, the band panel (P) has a **Kit** button per fighter: their kit beside the armoury, to load rounds into magazines and restock before the next deployment.
- **Searching the dead in missions** (`convoy/field-search.js`, WP-S9, first cut): stand by a fallen soldier or a wreck in Partisan Tactical and hold **E** (a bar fills under the hint); the fight pauses and the grid inventory opens with your rebel's kit beside what they carried, rolled once from the mission's seed: a part-spent magazine in his rifle, a spare or two, a few loose rounds, sometimes a bandage or a grenade; a wreck holds cargo. Escape goes back to the fight.
- **Finite ammunition in the fights** (`convoy/kit-ammo.js`, WP-S11, first cut): each rebel's main weapon fires the real rounds in their kit, one by one, and the round fired sets the damage (BP hits a little lighter than PS: it is made to pierce armour). A reload swaps in the fullest real magazine from the rig and the old one goes back with what it held; after sixty rounds a rebel is dry until they loot. The ammo counter shows rounds ready and rounds carried. The army's counters are unchanged for now, and kits do not yet come home to the stash.
- **Inventory test page** (`inventory/`, on the Nokia index; WP-S10, first cut): your rebel's kit (the rifle in hand, the chest rig's pouches, pockets, a backpack) beside a fallen soldier and a supply cache. Drag items between grids, **R** turns what you carry, drop loose rounds on a magazine to load them (the right calibre only), drop a magazine on the rifle to swap it, **Shift**-drop splits a stack, **U** unloads a magazine, **E** on the rifle ejects its magazine; tiles read like Tarkov's (`6L23 26/30 PS`). Fully keyboard-operable (Enter picks up, arrows and [ ] move, Enter drops, Escape puts back). Rounds are never created or lost.

### Added (inventory core, TAC-C-11)
- **A Tarkov-style grid inventory, underneath** (`shared/inventory/`, WP-S8 and S43): items with their real footprints from the Equipment Wiki on grids, turned on their side, never overlapping, each in exactly one place; a rig of magazine pouches, pockets, backpacks, the dead, caches and the stash as containers. **Rounds and magazines are separate**: a magazine holds an ordered stack of real cartridges (5.45x39mm PS, BP, 7N40, ...; 7.62x54R LPS; 12-gauge buckshot; VOG-25; PG-7V) of its calibre only, up to its capacity; loose rounds stack; the chambered round sets damage and penetration; a reload swaps the actual magazine and the old one keeps what it held. **Ammunition is scarce**: a rebel deploys with 60 rounds (two full 30-round magazines for an AK) and nothing loose; the dead carry a part-spent magazine and a little more. Every weapon in the game maps to a real firearm. Not yet on screen: the grid UI (S10), looting in missions (S9) and finite ammunition in the fights (S11) come next.

### Added (overworld)
- **Overworld 2.5-D test** (`map25/`, on the Nokia index): the same 3-D island in an HD-2D style like Octopath Traveler. Every soldier, rebel and vehicle is a pixel sprite from Partisan Tactical's art (paper-doll people with their rifles, vehicles repainted Invader drab), standing upright on the 3-D world, always turned to the camera, showing front, side or back by where it heads, with real pixel shadows; the band walks with a bob. The frame is a tilt-shift miniature (the top and bottom of the screen blur), with a little bloom, a warm grade and a vignette, through a longer, lower lens. Click to march works here too.

### Added (campaign)
- **The band marches on the map** (WP-W3): click land on the Overworld Map and the Lead rebel's band walks there along the quickest route, never across the sea, quicker on roads and slower in forest, mountains and snow. A trail of dots shows the way to a marker, a note gives the destination and roughly how long it takes; the camera follows until you pan away (F brings it back), and pausing the clock stops the march. In a campaign (`map/?campaign=...`) the band's position is saved and survives a reload, and a mission left unfinished settles as withdrawn. Rules in `shared/campaign/nav.js`.
- **Opening scene**: three choices: **Start Test Campaign** (C), **Try all demos** (E) and **Start Guided Demo** (not available yet), each with a tooltip on hover and keyboard focus.

### Fixed (operator)
- **The new Recon foundation's Relaxed carry** no longer sinks the rifle into the jacket hem (raised and forward 8 cm in its pose profile; measured on the AK-74M, G3 and AK-15K).

### Added (campaign)
- **Mission bridge** (WP-W2): `convoy/?campaign=<id>&encounter=<id>` plays the deployment the campaign save holds (its level, seed and fighters, the kit taken out of the stash), with no mission select, restart or practice camp; the debrief writes one result and **Return to the map** settles it once (experience, wounds, kit back, loot in, the record). A reload on the debrief shows it again; a reload mid-mission counts as withdrawn (the fighters come back wounded, nothing taken); an old link plays nothing. Practice mode is unchanged. Rules in `shared/campaign/encounter.js`; the map starts sending deployments in W8/W9.

### Added (Rebel Band)
- **The character under your hands**: point at the big character (or focus it) and WASD or the arrows walk it in place with a stride bob, the mouse swings its weapon to aim while the character keeps facing you (it never turns its back), and when the mouse leaves the weapon eases back to the angle it rests at; a click, Space or F fires with recoil and a muzzle flash, and R reloads with the gun lowered and tilted. Each weapon handles as its type (automatic or one round per press, magazine, reload time) and sounds with the shooter's recordings: footsteps with a gear rattle, real shots, an empty click, the reload choreography from the foley bank. Rounds left show over the character. Reduced motion keeps it still while every action still sounds.

### Added (campaign)
- **Campaign save v1** (`shared/campaign/state.js`, WP-W1): one versioned save for the world, the band, the stash and the encounter log. It migrates the Partisan Tactical squad and the Rebel Band saves on first load (both stay in place for the standalone modules), keeps an unreadable save aside instead of overwriting it, and never throws when storage is blocked. Nothing uses it yet; the mission bridge (W2) and the band on the map (W3) are next.

### Fixed (Operator Modder)
- **No more pixel artefacts round the operator**: the depth-of-field blur and its 4× MSAA buffer are gone; the scene draws straight to the canvas with the browser's antialiasing, and the room behind is sharp. The dirty-lens flares stay, drawn on top, and still hide behind the operator and the crew. TAC-J-54.

### Added (docs)
- **Roadmap and design document consolidated** (5 October): the master roadmap's state, milestones, order of work, tracks, risks and decisions now match the code (eleven rifles, three missions, the sprite view, Rebel Band, Equipment Wiki, the map test, the campaign). Packets that shipped in another form are marked done as built (WP-S5, S6, S21 to S24, S26, V2, V3); the V milestone no longer holds the overworld. The design document's dispatches, campaign loop, progression, feature matrix, moodboard notes, open decisions and specs follow suit.
- **Campaign decisions** (WP-W26, delegated by the owner): barter at friendly villages, auto-resolve only for lopsided fights, an overrun camp is a setback, the 3-D map is the overworld (TAC-K-01 to K-04, `docs/design-decisions/K-campaign.md`); WP-V14 to V16 retired.
- **Campaign roadmap** (`docs/campaign-roadmap.md`, on the site as `docs/campaign-roadmap.html`): how every module becomes one Bannerlord-style game. The band moves on the world map; convoys launch the Convoy Ambush, settlements the Compound Assault, armies that catch you the Rebel Base Defence; loot promotes fighters, fits guns and changes looks. New milestone W (WP-W1 to W26, first playable loop at gate W-A).
- **Walking Through, episode two**: two weeks of vibe-coded games, GPT-6 Astra and Claude Opus 5.5, and what they change for the project (engine choice, cost, assets, disclosure; three experiments). The podcast is now on the site: `docs/podcast/`, rendered with an episode index.

### Added (Overworld Map, test)
- **A Bannerlord-style campaign map** of the island, on the index as Overworld Map: rocky Mediterranean terrain with a snowy massif and an azure coast, nine provinces in their owners' colours, towns, villages, the Invader's fort and the Resistance camp, roads, forests, gulls, boats and drifting clouds. Your party (the hooded Recon, rifle raised) stands on a hill; Invader patrols stand in the distance; convoys drive the roads. Nameplates on every party and town, time controls, party panel and menu bar (placeholders). TAC-J-53.

### Changed (Partisan Tactical)
- **You see them, they see you**: soldiers see as far as you do (30 m) and cannot spot or shoot you from off the screen. The camera starts closer. TAC-B-17.
- **Fog of war** no longer flickers; soldiers fade in and out of sight. TAC-B-17.
- **The squad moves up with you** by default and catches up when left behind. TAC-B-17.

### Changed (everywhere)
- **Antialiasing** in the Operator Modder (it had none). **Faster loading**: every model is parsed once per page, attachments are built when first chosen, rifles are prepared in the background; switching weapons is near-instant. TAC-J-52.

### Added (Operator and Weapon Modders)
- **Dirty lens** in the Operator Modder: when a lamp or the rim light looks into the camera it glints, streaks faintly and lights the grime on the glass; anything in front of the light hides it. TAC-J-51.
- **Room sound**: the warehouse is alive with real recordings: rain on the roof, men talking in the next bay, radio calls, rifles being charged and loaded, bolts, brass, tools, laughter, coughs, footsteps. A Room sound button turns it off. TAC-J-49.

### Added (Weapon Modder)
- **Warehouse backdrop**: the rifle keeps its studio lighting in front of a 360° picture of the Operator Customiser's warehouse (crew and workbench included) that stays put as you orbit. Backdrop shows the sky instead; Warehouse brings the room back. TAC-J-50.
- **CNC kit**: a folding skeletal stock, an M-LOK handguard (RPK, StG 44), a machined grip and a translucent polymer magazine. A **Modern RPK** preset puts them together. TAC-J-50.
- **Operator Modder scene as a GLB** in `outbound/operator-modder-scene/` (character, rifle, pose, crew, room, lights, camera, plus the render settings). TAC-J-50.
- **Every rifle takes every attachment**: optics, muzzle devices, back-up sights, foregrips (GP-25 included), side-rail lights and lasers, triggers, charging handles and slings on all eleven rifles. TAC-J-48.
- **MCX retro textures**: the Spear in chunky dithered bitmap textures. TAC-J-48.

### Fixed (Weapon Modder)
- **M16A1** no longer looks stretched (it was too tall and too thin). **Bren** has blued steel and a walnut stock and grip; **StG 44** a walnut butt and Bakelite grip instead of all black. TAC-J-48.

### Added (Operator Customiser)
- **A crew in the warehouse**: three insurgents idle in the background: one sits on a crate watching your operator, two go through an open weapons crate with their backs to the camera. The workbench, with a rifle on it, is in view under its lamp. TAC-J-47.
- **Depth of field**: the operator stays sharp while the room behind softens. TAC-J-47.

### Added (Partisan Tactical)
- **Real sound**: shots, impacts, flybys, explosions, engines, fires, footsteps, breathing and ambience are now real CC0 recordings (Freesound), fetched and prepared by `tools/audio/fetch-shooter-sounds.mjs`. TAC-J-46.
- **Fog of war**: the map darkens outside what your rebels can see, and enemies there are hidden. TAC-J-46.
- **Sprint** on Shift (stamina), sneak on Ctrl; **hand grenades** on G (three each). TAC-B-16.
- **Exploding vehicles**: a destroyed vehicle blows up, hurts whoever is near, can set off the next one and burns. TAC-B-16.

### Changed
- **Difficulty** now also sets how many soldiers turn up (Easy 55% to Brutal 100%); Normal fields about 70% of a level. TAC-B-16.
- **Operator Customiser**: Bannerlord-style layout (stash left, kit right) in a textured retro Nokia skin; the operator stands in a lit spot in a dark rebel warehouse with three-point lighting. TAC-J-46.

### Changed (index, intro, operator, Rebel Band)
- **Intro boot**: the workbench scene loads behind a Nokia-style boot. The backlight fades up, a lambda draws in, PARTISAN types out, a boot log ticks through and a pixel snake runs round the border as the bench loads. Then READY blinks and the dither reveal plays. About five seconds; any key or click skips it once the bench has loaded.
- **Nokia index**: four demos (Weapon Modder, Operator Modder, Top-down Shooter Tests, Rebel Band). The tools and documents (Equipment Wiki, Asset Viewer, Game Design Doc, Moodboard, Advanced animations, Art Style Lab, Master Roadmap) sit in a Dev tools folder that unlocks after seven taps. A demo's explainer has a big LAUNCH button, and tapping anything else folds it shut. The phone's blips are louder.
- **Operator poses**: three, Hero (rifle up, the default), Relaxed (rifle hanging muzzle-down in the right hand) and Low ready. Relaxed clears the gear with all eleven rifles.
- **Rebel Band**: every rebel idles (breathing, a weight shift, the gun swaying). The upgrade buttons sit right under the character. An upgrade plays an 8-bit fanfare while the character glows, dithers into the new class with a flash and light rays, and a PROMOTED banner shows.

### Added (Partisan Tactical campaign)
- **Loot**: every mission brings home items rolled from the Equipment Wiki's Tarkov-style catalogue: equipment for the stash, trade goods for the trader, salvage from wrecked vehicles. More for winning and on harder difficulties. TAC-C-10.
- **Camp**: between missions the card shows the three missions and their record, the squad with every next class and the equipment it costs, the stash and a trader (sell goods for scrip, buy equipment). Promotions now cost equipment as well as experience. The campaign persists in the browser. TAC-C-10.

### Added (Partisan Tactical: abilities, levelling, difficulty)
- **Class abilities in every level**: each rebel's class from the Rebel Band tree sets its weapons, passives and up to three abilities on Z X V (rockets, FPV drones, guided missiles, breaching charges, smoke, sandbags, mines, recon reveals, jamming, healing, stealth and more), with cooldowns on an ability bar. TAC-B-15.
- **Levelling**: the squad earns experience in missions (kills, objectives, survival, victory) and is promoted along the class tree from the debrief or the SQUAD panel; saved in the browser. TAC-H-14.
- **Difficulty**: Easy, Normal, Hard and Brutal scale damage taken, enemy aim and reactions, and experience. TAC-B-15.
- **Slow-motion switch**: choosing a rebel slows time and dithers the map to the Nokia's two tones. TAC-J-45.

### Removed
- The old 3-D view of the top-down shooter, archived in `docs/archive/convoy-3d/`; the RimWorld-style view is the base graphics system. TAC-J-45.

### Added (Rebel Band class tree)
- **Class tree with abilities**: 44 classes over seven tiers. The path runs Village Infantry → Fighter → Insurgent, then splits into Heavy, Medium or Light builds and their specialists: machine gunners, grenadiers, anti-armour, riflemen, engineers, sappers, medics, drone operators, signallers and EW specialists, scouts, recon, marksmen, snipers, saboteurs. Each class has two abilities and keeps those of earlier tiers. A full-screen Class Tree view shows every path. TAC-H-13.

### Added (Equipment Wiki)
- **Equipment Wiki** (`wiki/`, in the index): 4,227 lootable items in 82 categories, with search, rarity, sorting and item cards (stats, ammunition, mounts, description, loot rarity). Placeholder data is copied from tarkov.dev by `tools/wiki/import-tarkov.mjs`; the icons come from the project's placeholder art. TAC-C-09.

### Removed
- The onboarding tours ("New here?" steps) in the Weapon and Operator Modders. Deprecated; the module is archived in `docs/archive/`. TAC-A-26.

### Changed (Nokia index)
- **Explain, then launch**: the first tap on a demo folds open a small explainer with a dithered preview of its gameplay and its sounds as if heard down a 1990s phone call. A second tap opens the demo. TAC-J-44.

### Documentation
- **Walking Through, episode one** (`docs/podcast/walking-through-01-game-engines.md`): a researched, narration-ready episode on which engine could carry the project into a standalone Bannerlord-like game (Unreal 5, Unity 6, Godot 4, Bevy, Flax, Stride, O3DE, modding routes, staying on the web), weighed against this project. Recommends Godot 4 for the RimWorld-style direction, with Unity 6 as runner-up and Unreal 5 for a first-person version.

### Added (Rebel Band demo)
- **Rebel Band** (`band/`, in the index): a levelling and equipment demo in the RimWorld + Nokia style. Your leader stands in the middle, the band is on the right by class, and the stolen stash is on the left. Troops climb set paths, each step needs specific equipment, and raids give experience, loot and volunteers. TAC-H-12.

### Changed
- **Partisan Tactical**: no aim wait for the player any more. The magazine, reserve and reload now show on the map, with a reload ring at the cursor. TAC-J-41.
- **Opening scene**: the Nokia is at real size, and its LCD loops a dithered lambda and a console log. The scene now loads in with a Nokia-green ordered dither. TAC-J-42.
- **Recon** now wears its generated colours: the textured model's look is baked onto the runtime model (`tools/assets/bake-generated-recon.mjs`). TAC-J-43.
### Added (Mounted pouches, WP-CM6)
- Complete independent magazine, utility and owned radio/cable modules with six measured front/rear positions, duplication/removal, pouch colours and a Patrol preset. Removing the carrier preserves its pouch selections for restoration.
- Fix collapsed radio-display geometry, seat pouch backs against the webbing, and fit loaded poses through an equipment-specific profile, including main's newer Relaxed carry. Preserve keyboard focus when equipment or colour controls redraw.
- Validate closed exports, skin binding, per-copy budgets, 27 configurations across main's three current poses, motion samples, saved colours and mobile controls. See `docs/engineering/recon-pouches.md` and its final contact sheet.

### Added (Lightweight plate carrier, WP-CM5)
- Add an independent 1,116-triangle carrier with front/rear bags, straps, pads, cummerbund and removable front placard. Compare clean clothing and both carrier states in the inspector or Modder; fabric colours and carrier choices round-trip in saved links.
- Fit carrier-only carry poses, preserve the existing body, and add asset-backed assembly definitions, closed-surface checks and real rifle clearance tests.

### Added (Equipment assembly rules, WP-CM4)
- Add a renderer-independent equipment resolver with repeated item instances, parent-owned attachments, recoverable subtree removal, socket/grid footprints and explicit compatibility reasons. Coverage restores on removal and budgets include every loaded copy.
- Document the versioned contract for the first carrier and future editor; the existing Modder remains on its current interface.

### Added (Recon headwear and articulated hands, WP-CM3)
- Add a complete stylized head beneath independently removable mask and cap, and cuffed gloves with thirty finger joints. The original Recon remains available; the foundation keeps its hood-free silhouette and stronger chest/neck.
- Compare open, relaxed, rifle and support grips in the inspector. Headwear choices round-trip with saved outfits; poses select hand shapes automatically. The 5,568-triangle model preserves all 26 original body bones and records the recon-v2 extension.

### Changed (Recon foundation proportions, WP-CM2)
- Remove the outer hood from the clean foundation, preserve the textured eyes and rebuild a closed, fitted masked head. Broaden the chest and neck, smooth underarm deformation and retain wrist seam constraints. The foundation now uses 5,263 triangles; the original Recon remains available.

### Added (Recon clean clothing foundation, WP-CM2)
- Add an opt-in Recon foundation with a complete jacket, finished waist/neck, repaired clothing surfaces and fresh cloth textures. Remove the vest, harness and bags from this body; preserve the current Recon for comparison. The new foundation is 7,902 triangles on the unchanged 26-bone skeleton.
- Inspect it unarmed from four sides, switch poses and idles, or customise colours and carry rifles in the Operator Modder. Fit a separate grip and carry profile to the new sleeves; retain temporary headwear and fixed-finger gloves until CM3.

### Added (Recon source teardown, WP-CM1)
- Inspect all 27 original split pieces in assembled, exploded and body-candidate views; select, isolate, frame and inspect measured repair decisions. The stripped view exposes the fused vest, open torso, missing neck and right hand that need rebuilding.
- Record the canonical textured source, corrected skeleton and modular mount contract, with measured geometry allocations and a repeatable source audit. New carriers and the clean body remain subsequent modelling work.

### Planned (Deep character customisation, WP-CM0)
- Added a staged Recon-inspired modular character roadmap and dependency-linked work packets: complete underlying clothing/body, distinct carrier families, individual attachments and bags, fit validation, accessible editing and versioned outfits. This records planned work; new equipment is not implemented yet.

### Added (Recon original comparison, WP-CG2)
- Compare the complete, unchanged inbound Recon with the current modular model side by side. Orbit and zoom stay synchronized; full-body, torso and face views share lighting and scale. Available from the Operator Modder's "Compare Recon with the original model" link.

### Fixed (Recon textures and weapon poses, WP-CG1)
- Transfer the textured inbound model onto the modular Recon with a shared 2K atlas. Replace broken split eyes with the complete head, preserving its face UVs and repairing seam caps. Hood recolouring leaves the face intact; clothing colours retain fabric detail.
- Align glove bones and measured palm centres with the rifle grip solver. Refit eight carry poses to clear chest equipment and keep both hands within reach across eleven rifles. The complete operator remains within budget at 14,523 triangles and about 1.1 MB.
- Honor the existing site-build directory exclusion on Windows, preventing unpublished study links from entering the built site.

### Changed (Partisan Tactical: RimWorld-style shooting)
- **Rounds in flight**: bullets, rockets (with a smoke trail) and arcing grenades are drawn with the set's projectile sprites and land when they arrive; damage comes on arrival. TAC-J-40.
- **Aim warmup and the aim pie**: you aim for a moment before a string of shots; army shooters show the pie while they aim. Hovering an enemy shows your hit chance.
- **Flashes and impacts**: muzzle flashes that light the ground, dust and debris on the ground, sparks off metal, chips off walls, blood that stays.
- **Camera**: shake on your shots, near misses, hits and blasts; a screen flash for close blasts and a red edge when hit; the camera follows the mouse; hold the right button to zoom in a little and aim further.

### Changed (Operator Modder and opening scene)
- **Recon is the default operator**: the generated Recon, renamed from "Generated Recon", opens the Operator Modder; the kitbashed Recon is deprecated (off the roster, old links still work). TAC-J-38.
- **Always armed**: the AK-74M by default, or your Workbench build if you made one; rifle-less poses carry it slung across the back. No more "None" weapon.
- Faster, tighter camera moves in the Operator Modder, and Workbench handling sounds on every operator change (gear, colours, poses, weapons, presets).
- **Opening scene**: a lit Nokia on the bench; the button is now "Load all demos", which pushes in on the phone and opens the index. TAC-J-39.

### Changed (Partisan Tactical)
- **The 2.5-D RimWorld-style view is now Partisan Tactical** at `convoy/` and in the index; the old 3-D top-down page moved to `convoy/3d.html` and is deprecated. `convoy/sprites.html` redirects. TAC-J-36.

### Added (Partisan Tactical sound)
- **Soundscape** for the top-down missions (`convoy/soundscape.js`): per-weapon gunfire with echo and the speed-of-sound delay, close-pass snaps and whizzes, impacts per surface, explosions with debris and blast deafness, reloads from the foley bank, footsteps on dirt or stone, engines, burning wrecks, radio squelch, and ambience per mission (birds that fall silent when the shooting starts, wind, crickets and an owl at night, cave drips). M mutes. TAC-J-37.

### Fixed
- The hood on the lead rebel (and capes) in the 2.5-D view: drawn at double size and cropped into a green box beside the head.

### Added (Operator and Weapon Modder cameras)
- **Snap camera**: switching views in the Operator Modder and framing a slot in the Weapon Modder now accelerates, swings around the model, overshoots a touch and snaps into place, like the NFSU2 mod shop. TAC-J-35.
- **Low angle** view, **Gunner · low angle** pose and look preset in the Operator Modder: balaclava, black shirt, olive carrier and trousers, RPK with the drum across the chest, seen from knee height. The RPK now takes the drum in the Weapon Modder.

### Fixed (Weapon Modder fit pass)
- Every attachment mount on every rifle snapped onto the gun by a ray-cast audit (`tools/workbench/fit-audit.mjs`, `apply-fit.mjs`): optics and sights sit on their rails, foregrips and drums on the gun, muzzle devices on the barrel. ADR 0014.
- Bipod legs spread sideways; the AK drum follows its source; the GP-25 lost its loose grenade and clamps under the handguard; the hand stop and G3 scope sit right; the Spear's loose cartridge is gone; StG 44 and PPSh-41 mounts face the right way. Gun sprites re-rendered.

### Added (graphics test, round 2)
- **Gun sprites for every Weapon Modder rifle** (AK-74M, AK-15K, RPK, M16A1, G3A3, Mk 14, SIG Spear, StG 44, PPSh-41, Bren, Chauchat), rendered from the 3-D models with a dark outline by `tools/sprites/render-weapons.mjs` into `assets/sprites/weapons/`. Rebels carry them in the sprite view; the army carries the AK-15K. TAC-J-33.
- **Sprite cosmetics**: a Look panel per rebel (gun, body, skin, hair, shirt, outfit, headgear and their colours, from the placeholder layers) with a front and side preview, saved in the browser. TAC-J-34.

### Added (graphics test)
- **2.5-D sprite view** of Partisan Tactical (`convoy/sprites.html`, linked from the 3-D page): the convoy ambush and the other two missions drawn in the RimWorld style with the placeholder art (paper-doll pawns, sprite vehicles, props and walls, baked terrain with scatter, shadows, tracers, explosions, smoke, labels and bubbles). Same simulation, keys and orders as the 3-D page; wheel or +/- to zoom. Decision TAC-J-32.

### Added (Partisan Tactical, levels 2 and 3)
- **Compound assault** (`convoy/levels/compound.js`): a walled farm compound with a gate, a breach, a drain behind the armoury, two corner towers, patrols, a machine-gun post, a radio operator and a radio mast. Steal the cache (hold E), optionally cut the mast (it gates the reinforcements), then everyone and the cache back to the forest. Quiet start, local alarm.
- **Cave hideout defence** (`convoy/levels/cave.js`): night, a cavern with a mouth, a west tunnel to a fallback chamber and an east flanking tunnel. Three waves (rifle squad; machine-gun team plus a flanking party; MRAP with a searchlight), hold until dawn (4 minutes) or break the attack, and keep the army out of the chamber.
- Simulation: destructible `targets` (the mast), scheduled `waves`, loot that must be carried out and drops when its carrier falls, `defend` and hold-or-clear objectives, night sight and lamp lights. Decisions TAC-B-13 and B-14. Tests in `tests/levels.test.mjs`.

### Added · 2026-10-03 (checkpoint)
- Whole-squad control: change the active rebel without copying health, ammunition, reloads or orders;
  the mission fails on all-down rather than the first rebel's death.
- Q/button squad picker with slow-motion framing, keyboard choices, forced death selection and reduced-motion path.
  UI implementation is checkpointed; normal-motion/visual/accessibility verification remains open.
- Recovered original TLOU2 workbench analysis, illustrated HTML, reference board and six screenshots in
  `outbound/tlou2-workbench-study/`, excluded from deployment.

### Documentation · 2026-10-03
- Expanded the Partisan Tactical roadmap from the inspected shooter into staged extraction PvE: finite gear,
  looting, timed exits, permanent equipment loss, transactional saves, recovery runs and repeatable raids.
- Reordered the work queue to prove the convoy extraction loop before compound/cave content; preserved completed
  S1–S4 and added explicit acceptance gates and optional, owner-gated online research.
- Separated campaign equipment ownership from catalogue unlocks and documented browser interruption rules.
- Roadmap reconciled with Claude’s main at 8f30cf1; implementation above is on the working branch, not deployed.

### Added (Generated Recon, WP-CG1)
- Generated Recon joins the Operator Customiser as a separate roster entry, imported from the split inbound model with a fitted 26-bone rig. The 11,253-triangle, 281 KB model supports all 11 poses and three idle styles.
- Eight equipment slots cover chest rigs, radio, neck wrap, back pouches, thigh equipment, knee pads, belt clip and all carried weapons/Workbench builds. Eight independent colour zones and four presets round-trip through look links.
- A repeatable Blender importer closes segmentation cuts, removes the fused source rifle and restores its missing right glove from the mirrored left glove. The hood and face remain one generated mesh.
- Pose changes now blend smoothly; reduced-motion mode keeps poses instant and disables idle movement. Added real-geometry and browser acceptance tests (`npm run test:operator`).

### Added (Sketchfab batch, WP-A2/A3/A5/A9/A12/A13/A15 to A18)
- **Nine new rifles** in the Weapon Modder and the Operator Customiser: HK G3A3, M16A1, Mk 14 EBR, SIG Spear, StG 44, PPSh-41, Bren, Chauchat, and the real RPK 7.62×39 (replaces the kitbash).
- **Real attachment parts** replace the code-built shapes: muzzle brake and suppressor, micro dot, EOTech, ZF-4 and G3 scopes, flip-up sight, vertical, angled and hand-stop grips, weapon light, laser, light and laser combo, drum magazines. New options: bipod, GP-25 grenade launcher, PMAG drum.
- Props, vehicles and environment pieces (MATV, army truck, Humvee, barriers, sandbags, containers, church kit, radio, canister) imported and listed in the Asset Viewer.
- Importer options (`strip`, `tint`, skin baking) and an inspector (`tools/assets/inspect-glb.mjs`) that maps unnamed meshes.

## [0.3.1] · 2026-10-01

### Added (graphics roadmap)
- **Graphics roadmap** (`docs/graphics-roadmap.md`, milestone V, WP-V1 to V20, about 250 budget units): the shooter moves from 3-D to RimWorld-style 2.5-D top-down sprites (outlined, layered paper-doll people, long shadows, 2.5-D structures, lighting, effects) and the campaign gets a retro handheld-RPG island map. The simulation is untouched, so it runs in parallel with the gameplay roadmap. The 27 graphics decisions are in `docs/design-decisions/J-graphics.md`. WP-S7 (level visuals) is retired in favour of it.
- Moodboard: layered 2-D armour sprite sheets, a RimWorld-style top-down map and a retro overworld map.

### Changed (design doc)
- The Game Design Doc opens with the pitch: *Escape from Tarkov meets Mount and Blade with guns*, inspired by the Antistasi mod for Arma 3: a PvE loop where you play a group of units and level your characters and Resistance on a Mount and Blade style overworld, so stealing weapons and attachments levels up different characters, escalating from ambushes and raids to vehicle warfare against the Invader.

### Added (Partisan Tactical, roadmap round 2)
- **Play as the whole squad** (roadmap sections G and H, packets WP-S20 to S26): you control one rebel at a time, swap by button (slow-motion zoom-out, hover the rebel, take control) or automatically when yours falls, and lose only when every rebel is down. Rebels level up on Bannerlord-style upgrade trees whose branches need the right equipment, with perks and abilities.
- **Design decision log** (`docs/design-decisions/`): every decision per build with the reasoning, alternatives, cost and a feedback line, under stable IDs (`TAC-A-07`). A test keeps it complete.

### Added (Partisan Tactical, section A)
- **Partisan Tactical**: the top-down shooter, renamed. It has a mission select (convoy ambush now; compound assault and cave defence listed as coming).
- **Levels are data** (`convoy/levels/`): map, cover, squad, convoy, foot soldiers, items, objectives. The convoy is level 1, and its seeded replays are identical to before.
- **Objectives** (`convoy/objectives.js`):
  - Types: eliminate, reach, destroy, steal (hold E), hold, protect, extract.
  - Objectives can be optional or locked until earlier ones are done.
  - A debrief screen shows the objectives, each partisan's state and kills, and what was taken.
- **Squad orders**:
  - Tab selects teammates; F follow, H hold, G go, T attack, C cover a sector; right-click to go or attack.
  - Space pauses the fight so you can give orders. Order markers show on the ground and the squad list in the HUD.
- **AI behaviours**:
  - Guards on posts that scan; patrols on routes.
  - Local alarm: word travels by shout (30 m), by radio (only while a radio operator lives) and by gunfire.
  - Reinforcements need a radio operator who survives his call.
  - Bounding-overwatch assault groups.

### Added (round 6)
- **Convoy Ambush** (`convoy/`, index entry 5): a top-down shooter and test bed for the enemy AI.
  - Scenario: you and two partisans ambush an eight-man army convoy that a log roadblock stops under your ridge.
  - Beliefs: soldiers act on what they believe (seen, heard, told over the radio), with error and fading confidence.
  - Callouts: they shout what they do, and the callouts share those beliefs with the squad.
  - Behaviour: dismount away from the threat, take cover, suppress where they think you are, get pinned, flank on the sergeant's order, search last-known positions and fall back after heavy losses.
  - The AI view shows each soldier's beliefs, view and state. The enemy awareness setting changes perception and comms, never health or aim.
  - The simulation is pure and seeded (`convoy/sim.js`, `convoy/ai.js`), with unit tests in `tests/convoy.test.mjs`.
- Convoy Ambush, round 2:
  - **MRAP** with a shielded DShK turret gunner. Rifles bounce off it; three RPG rockets destroy it, and any vehicle can burn.
  - **Weapons** (`convoy/weapons.js`): AK-74, PKM, SVD, RPG-7 (direct, splash, anti-vehicle), GP-25 (lobbed over cover) and the mounted DShK. You switch with 1, 2, 3; Mila carries the SVD and Dragan the PKM.
  - **Enemy roles**: squad leader, rifleman, machine gunner, marksman, radio operator (callouts twice as fast; kill him to slow the squad) and grenadier (lobs at believed positions). Each has its own silhouette.
  - Soldiers take a moment to react when the ambush opens. Failed smoke checks now close their pages, so one failure no longer starves the rest.
- Art Style Lab: **Cel shaded** style (two hard tones, bright flat colour, thick outlines).
- **Art Style Lab** (`operator/?lab`, index entry 4). It switches the operator and its rifle between art styles: Lit low-poly, Toon cel, Toon + ink, Clay study, Silhouette test, Nokia LCD, PS1 retro and Night vision. Styles are data in `shared/art-styles.js`: material swaps plus screen-space passes through the new `stage.setRender` hook. The chosen style is kept in the address (`?lab=<id>`).
- **Hands on the rifle**: `operator/grip.js` solves both arms onto the carried rifle each frame (two-bone IK, hand aligned to the grip). Weapon poses place the rifle in body space (`hold`, `muzzle`, `up`). The hero pose follows the moodboard. Also new: *Hero · both hands* and *Port arms* (replaces *Shoulder arms*). Low ready, high ready, crouch and kneel are reworked.
- `outbound/` (files for the owner, starting with the weapon sounds package) and `inbound/` (files from the owner). Neither is deployed.

### Removed (round 6)
- **Chiptune cover on the Nokia index** (deprecated: it did not hold up in use). The index plays the recording like every other page. Removed: the cover's player code (variant crossfade, lockstep sync), the `npm run test:audio` check and its CI step. `duce-chiptune.mp3` moved to `outbound/`, so it no longer ships; the generator `tools/audio/chiptune-duce.py` stays for a later attempt.

### Changed (round 6)
- The Base Operator defaults to plain olive fabric; the pack camo stays selectable as *Original camo*.
- Tool-page sidebars, share cards and the style guide use Nokia greens instead of blue-grey.
- The Pages deploy no longer waits for the browser tests; they run in parallel.
- The Weapon Modder lists the modernised RPK.

### Removed
- **Credits page and licence audit**: the Credits section of the design document, per-demo credit lists, the register audit tools and tests, `assets/REGISTER.md` and packet WP-Q3. Each place now says: credits and licences are in the GitHub documentation, or contact the owner. All agent instruction pages carry an express instruction not to spend tokens on credits or licences.

### Changed (round 5)
- **Chiptune cover of *The Duce Puts On His Uniform*** (`assets/audio/duce-chiptune.mp3`, `tools/audio/chiptune-duce.py`), the same length and beat grid as the recording. The Nokia index switches the player to it with an equal-power crossfade; other pages fade back to the recording; the two never restart (`Music.setVariant`, `sound.variant`). `npm run test:audio` (also in CI) checks sync and the handover.
- Nokia index blips are 50% louder.
- Game design doc: new section **Low poly and loud** (tone: native three.js low-poly look, milsim-inspired animation and sound, loud and chaotic gunfights).

### Changed (round 4)
- **Index**: opens straight on the menu (the "press any key" splash is gone); the camera follows the mouse 60% less; new **1. Weapon Workbench** (the opening scene) and the former 1 is now **2. Weapon Modder**.

### Changed (round 3)
- **Original opening scene and advanced animations restored verbatim** (`intro/`, ADR 0011): the code from vincentdenil-site, with its own operator, hands and bench timeline, wired to the current weapon customiser and the shared top bar and music player. One orange button on the scene: *Customize this weapon*. The rebuilt scene and Bench Lab are removed; the index lists "Advanced animations".

### Changed (round 2)
- **Top bar v2**: thinner (28 px), smaller type, dark-green base with pale-green ink and a little LCD scanline and dithered edge; the game design doc keeps the pale-green version. Left: a plain lambda with "Partisan Project" (tooltip "Return to home", goes to the opening scene). Buttons: INDEX and GAME DESIGN DOC only. The music player is a small drop-down (on/off, three tracks, volume) from one ♪ button.
- **Favicon** is now the lambda (dark green on bright green, 1px border, dithered shadow).
- **Names**: the abbreviation PARP is gone from page titles ("Partisan Project | Subpage"), the interface and every document; it survives only inside file names, storage keys and code identifiers.
- **Index scene** zoomed in on the phone; **interface sounds** (tap, select, back) synthesised in `shared/ui-sounds.js`, silent when the music is off.
- **The earlier operator is back** in the opening scene and in Bench Lab (`shared/legacy-operator/`, `bench/legacy-arms.js`), with its articulated hands; the Operator Customiser keeps the new Base Operator.

### Changed (site structure)
- **Opening scene restored** (`intro/`): the old workbench table, your saved rifle, the old radio tuning in, the FIA flag. One orange button bottom left: Customize this weapon (the index and the game design doc are in the top bar; Bench Lab is on the index). Arms are the Bench Lab IK arms; the code-built operator stays retired.
- **The music plays through the whole site**: `index.html` is now a shell that owns the sound layer and shows every page in one frame (ADR 0010). The radio and camp sound (`shared/bench-audio.js`) plays on the scene and the index, the clean track elsewhere.
- **One top bar on every page** (`shared/topbar.js`): Nokia LCD strip with INDEX and DESIGN DOC buttons and the music player (on/off, three tracks, volume). It replaces the per-page headers and music panels.
- **The Nokia index lies on the workbench table** (`menu/`): a close-up of a phone on the table with the live LCD laid over its screen by a projective transform (`shared/homography.js`). The phone body and keypad are gone from the HTML; the dithered key art is full width.
- Favicon inverted: dark green glyph on a bright green LCD card, 1px dark border and a dithered drop shadow.

### Performance
- **Idle render throttle** (`shared/stage.js`): a still scene renders at 8 fps instead of 60; any input, camera move or `stage.wake()` restores full rate; demos declare self-animation with `stage.setAnimated()`. Big battery and heat win on phones.
- **Half-size HDR environments** (512x256, `tools/assets/downscale-hdr.py`) are loaded on phones and coarse pointers: about a quarter of the bytes and GPU memory (Operator page 1.79 to 1.07 MB).
- Phones also use hard-edged PCF shadows; Data Saver skips the rifle prefetch.
- `Rig.update` skips the 83-bone pass when nothing changed (held pose, no idle, head still, springs settled); spring snaps to rest. Cached eyelid lookup; no per-frame allocations for mount-point labels.

### Added
- **Recorded handling foley restored** (ADR 0009): the 42-take bank from the earlier workbench (`assets/audio/foley/`, about 1.5 MB), owner-cleared and registered take by take. `workbench/mech.js` plays it once loaded and falls back to the synthesised sounds; Workbench, Customiser and Bench Lab all use it.
- **Bench Lab** (`bench/`, WP-X1, ADR 0008): the advanced workbench animations return as an opt-in experiment. Pick a part and two IK arms take the old one off, set it in the tray, fetch the new one and fit it, with Skip, Cancel, Quick changes, a review mode (`?review=1`) and synthesised handling sounds. No firing.

### Changed
- **WP-C3 (props)**: Recon gets a chest carabiner and a back canister ("Hip props" slot); recon pack 388 triangles. Owner sign-off still pending.
- **WP-C10**: bare-head options grow to 4 hairstyles (short crop, buzz, swept fringe, long) and 3 facial-hair styles plus both (moustache, goatee, beard), all in the Hair colour zone; core pack 984 triangles.
- **WP-D5**: `docs/ui-style-guide.md`; shared design tokens extracted to `shared/tokens.css` (imported by `panel-ui.css`).
- **WP-I4**: Operator Customiser "Save share card" (`operator/share-card.js`): operator render, look list, carried weapon and its stat bars, branding and link in one PNG.
- **WP-Q4**: guided first-run tour (`shared/tour.js`, 3 steps, Skip/Esc, remembered per demo) in the Workbench and Operator Customiser.
- Fixed: the Workbench stats panel had no mount point or styles after the migration; `#stats` and its CSS are back.
- **WP-C11**: secondary motion — a damped spring (`Spring` in `operator/rig.js`) makes the neck/scarf bone trail the torso's idle; off under reduced motion; unit-tested for stability and cost.
- **WP-T1**: `workbench/viewer.js` now uses `shared/stage.js` and `shared/music-ui.js`; stats panel, summary and PNG export moved to `stats-panel.js`, `summary.js`, `export.js` (1,109 → ~720 lines). Behaviour unchanged.

### Added
- **Recon, Insurgent, Enforcer** (v1) in the Operator Customiser as roster bases: original extension packs (hood, houndstooth scarf, chest radio; knit beanie, shemagh) bound to the Base Operator skeleton by bone name, plus a shirt torso pack so "Uniform only" no longer shows a hollow chest.
- Generated plaid and Recon camo fabrics; `tools/assets/blender_common.py`, `build-*-pack.py`, `optimize-pack.mjs`.
- `docs/engineering/skeleton-contract.md`, skeleton-contract and per-base tests, Recon/Insurgent/Enforcer browser tests.

- **Pose library to 10**: High ready, Shoulder arms, Crouch, Kneel (legs fold via a pose `lower` offset), Salute; `tools/pose-fit.mjs` can solve a raised elbow (`lowerZ=1`).

- **Idle polish**: eyelids blink on a deterministic schedule, and the head follows the camera (clamped, smoothed, off under reduced motion or with the toggle).
- **A real head**: the purchased character only has an eye strip inside a balaclava, so "bare head" showed floating eyes. The core pack adds a skull with ears and nose, a short-crop hairstyle, moustache and beard, hair colour and new slots (hair, facial hair). Beanie sits above the eyes.

- **Shared loadouts**: the Workbench publishes its build; the Operator Customiser can carry it as "Workbench build" (finishes, wear, rail offsets, rule repair). `shared/loadout.js` adds versioned `P1.` codes (also accepting every legacy link; retired Field/operator keys are ignored) with Copy code / Load code in the Workbench.

- **Rail footprints** (`workbench/rails.js`): parts on one rail can no longer overlap; fitting a long scope slides the back-up sight forward, stepper buttons stop at neighbours, links are repaired on load.
- **New slots**: back-up sight (flip-up), top rail (removable on the AK-74M, with a rule that blocks optics without it), trigger, charging handle, sling swivel and two-point sling.
- Workbench tests (`tests/workbench.test.mjs`, `tests/rails.test.mjs`): stat coverage, rule symmetry, exhaustive rail combinations.

- **Accessibility**: axe-core audit (`npm run test:a11y`, in CI) clean on every page; 3D stages are keyboard-operable; index d-pad targets enlarged, page headings and landmarks fixed.

- **Sleeve patches** (`patches-pack.glb`): six designs (star roundel, mountain shield, MP-O tag, tricolour placeholder, medic cross, chevrons) on either sleeve; Recon wears the shield and the MP-O tag, Insurgent the star.

- **Tooling**: ESLint 9 flat config, Prettier (JS formatted across the legacy modules), `tsc --checkJs` on the typed core modules; all three run in CI before the tests.

### Fixed
- Optimiser no longer merges materials (it had fused the top and trousers camo and two strap materials); packs keep UVs for runtime textures.
- Helmet and other multi-primitive parts now toggle correctly.

## [0.3.0] · 2026-10-01 · "Foundation"

### Added
- **Partisan Project** repository layout: `workbench/`, `operator/`, `viewer/`, `docs/`, `shared/`, `assets/`, `vendor/`, `tools/`, `tests/`.
- **Operator Customiser**: Base Operator from the purchased low-poly soldier (8,646 triangles, 83 bones), 10 equipment slots, 8 colour zones, 5 hero poses (including the character sheet's rifle-up pose), 3 idle animations, optional carried rifle prop, shareable URL looks, photo export, budget readout.
- Data-driven pose system: character-space rotations over the rest pose (`operator/poses.json`, `operator/rig.js`), `tools/pose-fit.mjs`.
- **Asset Viewer** and the **asset register** (`assets/register.json`) with licence audit and import tooling (`tools/assets/*`).
- Nokia-style 1-bit LCD **index browser** with Bayer dither.
- In-universe **design document** (`docs/game-design-master-doc.html`), **master roadmap**, **moodboard** and **art direction**.
- **Agent-ops**: work packets, budget units, handoff protocol and tooling for two $20 subscriptions.
- GitHub Pages workflow with allowlist build, link/import checker and unit + browser smoke tests.

### Changed
- Weapon Workbench moved out of the portfolio site; three.js vendored (no CDN); shared stage, sound layer and music UI.

### Removed
- Test fire, muzzle flash, recoil kick, reload, range drill, the bench scene with articulated hands, the Advanced animations experiment, the code-built procedural operator and Field mode.
- The recorded foley bank (provenance could not be shown): handling sounds are synthesised.
- The previous `partisan-project` contents (AI compendium and premise page) moved to `vincentdenil.com/docs/partisan-ai/`.
