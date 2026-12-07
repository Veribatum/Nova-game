# BLACKGLASS — Development tracker
Updated 2026-12-07. Owner direction supersedes prior plans. This is a living production record, not the canonical story Bible. No proprietary asset binaries or confidential story reveals included.
 
| ID | Priority | Work | Status | Acceptance |
|---|---|---|---|---|
| M1-01 | P0 | Expand Mission One through unused gas/pump-room doorway | Built; annex encounter QA pending | Substantial additional playable wing, meaningful exploration, alternative progression; never wall off doorway |
| M1-02 | P0 | Reactor vent / stealth route | Exterior cladding installed; original defect still unidentified | Entire route playable; verify entry, traversal, exit and collision |
| M1-03 | P0 | Escape gantry | Repaired; both scripted routes passed; owner visual QA pending | No visible mesh gaps, broken geometry or traversal issues |
| M1-04 | P0 | Six original Megakit robots in human levels | All six integrated; GunDrone and annex encounter QA pending | Locate two biped walkers, two quadruped walkers and two eye drones; use supplied animations; replace demo quad walkers; verify each archetype |
| WPN-01 | P1 | Red variants from upgraded sci-fi add-on kit | Six guns and two ammo items cataloged; red textures restored; integration pending | Verify exact asset paths and game compatibility |
| WPN-02 | P1 | Multiple weapons and inventory | Backlog | Selection, ownership, persistence, animation compatibility |
| WPN-03 | P1 | Visual workbench customization | Backlog | 3D preview, visible interchangeable fictional attachments, inventory requirements, persistent loadout |
| PROG-01 | P1 | Combat, Tech, Stealth trees | Design pending | Meaningful unlocks, progression and persistence; owner approval before final design |
| PROG-02 | P1 | Cloaking device | Backlog | Visual effect, energy/cooldown and consistent game detection behavior |
| PROG-03 | P1 | Fictional robot and terminal hacking | Backlog | Tiered game interactions and unlocks; no external systems |
| QA-01 | P2 | Nova animation rounds 1–3 | Implemented, Mac QA pending | Locomotion, weapon transitions, grip, reload, takedown, damage and death |
| QA-02 | P2 | Human/Kharuun animations | Implemented, Mac QA pending | Remaining limb overlap, Heavy fall, rifle support fingers |
| QA-03 | P2 | Rapscallion | First pass, Mac QA pending | 74 pieces added; 15 pre-existing route failures; bridge/shuttle bay limited improvement |
| QA-04 | P2 | Mission Two | First pass, Mac QA pending | 51 pieces; canyon visibility and sanctum renderer issue; complete playthrough |
| QA-05 | P2 | Five custom drones | Standalone test scenes, Mac QA pending | Mantis foot clipping, Eye Drone variable-height death, joint stretching, FX/audio, performance |
| ASSET-01 | Parallel | 60-pack Fab conversion | Conversion count disputed by owner Dec 7; audit required | Catalog, visual QA, collision wrappers, material repair, performance |
| AUDIO-01 | Parallel | Free Sonniss audio | Download not confirmed | Preserve license, catalog and assess gaps |
 
## Execution order
Finish focused annex combat/stealth and performance QA, including GunDrone and eye drones on main stealth route. Original vent requires owner identification. Next develop shared weapon/inventory foundations and visual workbench, then progression, cloak and hacking. Continue asset conversions independently after current manifest audit. No unapproved story changes.
 
## Proposed Mission One wing
Retain existing main progression and open the pump-room doorway into a substantial optional facility wing. Candidate gameplay: alternate reactor access or access authorization, exploration reward/upgrade, environmental storytelling. Annex now built; terminal text and upgrade reward details pending owner approval. Existing reactor vent and extraction gantry must be repaired independently.
 
## QA protocol
One focused test at a time: Nova movement; weapon visuals and transitions; paired animations; enemy animations; damage/death; Rapscallion; Mission One; Mission Two; performance. Record build, scene, reproduction steps, expected/actual, evidence and status. Automated checks do not equal owner acceptance. Keep known defects open until reproduced and verified corrected.
 
## Evidence and update policy
Source: owner instructions and Skippy reports dated Dec 2–3, 2026. Latest asset report: BLACKGLASS Asset Library — Conversion Report & Mission Two Proposal (Dec 2). Update this same file after every assignment or QA session. Do not create dated duplicates. Distinguish reported implementation, automated tests and owner acceptance.

## Dec 3 — Mission One report
Backup: backups/m1_dev_20261203_pre/. Gantry: two stray demo slabs hidden, 14 floating railings lowered, visible east deck replaced with Megakit decking, north railing completed; south bypass opening retained. Full route retest pending. ReactorDataCenter/StealthDuct inspected, exterior bare boxes identified; original defect still unconfirmed. Door_Frame_Square9 opens into empty space; proposed seven-space, two-level Coolant Reclamation Annex, not built. Robot scenes: Raptor, QuadShell, QuadOrb, EyeDrone passed reported acquisition test; Trilobite and GunDrone need retest; no campaign swap yet. Red weapon textures restored; no loadout integration yet. Source: Skippy Dec 3 check-in. No owner QA yet.

## Dec 7 — Owner correction
The owner explicitly disputes the previously reported 20/60 converted count. Do not use it as current progress. Obtain current on-disk pack manifest and reconcile with the 60 entitlements before publishing a count. Skill trees must grant meaningful new actions, not predominantly incremental modifiers. See SKILL_TREE_DESIGN.md for design discussion.

## Dec 7 — Mission One annex delivery (built/tested Dec 3)
Source: supplied Mission One Dev Pass Report and Mission One Annex report. Scene blackglass_cargo_bay_opening.tscn. Backup backups/m1_annex_20261203_pre/. Seven spaces: W1 transfer gantry, W5 foreman office, W2 filtration hall, W3 tank gallery, W4 maintenance crawlway, W6 drained reservoir, W7 coolant return gallery (37 m culvert to lower reactor walkway). 775 nodes, two levels. Generated coolant_annex.tscn/.gd via tools/m1_annex/build_annex.py; uses Megakit, Bunker and Modular Sewer Kit. Tool cage unlocks via foreman terminal; WeaponUpgradeSlot in weapon_upgrade_slot group, upgrade_slots() accessor; display Gun_Rifle_Red. Three terminal logs provisional, no INTEL or objective changes. All six Megakit variants deployed; four original spawns replaced in blackglass_demo_level.gd; use_megakit_robots=false rollback. Raptor, QuadShell, Trilobite, QuadOrb engaged in combat run. GunDrone in W2 catwalk not combat-tested; two EyeDrones in annex only. AnnexNavRegion 625 polygons; culvert navmesh not connected to hall. Player capsule traverses all routes, cage lock/keycard and culvert pass; stalls from robots in doorways. Both main scripted runs pass but neither enters annex: rr_stealth 0 kills, HP100, CALM, 582.5s, 43.2 FPS vs 50.4 baseline; rr_combat 17 kills, HP97, 458.9s, 39.1 FPS vs 46.5. Gantry traversal and gate bypass pass. Duct exterior visual-only cladding, crawl 57.7s; original reported vent defect still open. Fixed-camera cost roughly 0.5–1 ms annex, 0.5 ms robots; full-run slowdown unexplained, clean benchmark required. Open: GunDrone engagement, annex end-to-end live stealth/combat, eye drone main-route placement, doorway obstruction, culvert pursuit design, office east corner gap, riser seams, duct cap overhang, dark crawlway/cage, placeholder logs approval. Nova, Mission Two and Rapscallion unchanged per report. Owner manual QA remains pending. Red weapon catalog confirmed: pistol, revolver, SMG, rifle, shotgun, sniper; SMG/sniper ammo, weapons/Human Guns/. Textures restored; loadout integration not done.
