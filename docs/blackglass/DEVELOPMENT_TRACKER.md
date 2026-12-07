# BLACKGLASS — Development tracker
Updated 2026-12-03. Owner direction supersedes prior plans. This is a living production record, not the canonical story Bible. No proprietary asset binaries or confidential story reveals included.
 
| ID | Priority | Work | Status | Acceptance |
|---|---|---|---|---|
| M1-01 | P0 | Expand Mission One through unused gas/pump-room doorway | Assigned to Skippy | Substantial additional playable wing, meaningful exploration, alternative progression; never wall off doorway |
| M1-02 | P0 | Reactor vent / stealth route | Open; duct inspected but reported defect not identified | Entire route playable; verify entry, traversal, exit and collision |
| M1-03 | P0 | Escape gantry | Repair reported; full route QA pending | No visible mesh gaps, broken geometry or traversal issues |
| M1-04 | P0 | Six original Megakit robots in human levels | Six drop-in scenes prepared; swap pending | Locate two biped walkers, two quadruped walkers and two eye drones; use supplied animations; replace demo quad walkers; verify each archetype |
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
Finish the currently assigned Mission One repairs and expansion proposal, and identify the original robots and red weapon variants. Owner to approve expansion layout before building it. Annex construction and robot replacement authorized Dec 3; completion unverified. Next develop shared weapon/inventory foundations and workbench, then skill progression and cloak/hacking. Continue asset conversions separately when the Mac is available. No unapproved changes to story or existing animation work.
 
## Proposed Mission One wing
Retain existing main progression and open the pump-room doorway into a substantial optional facility wing. Candidate gameplay: alternate reactor access or access authorization, exploration reward/upgrade, environmental storytelling. Exact layout and progression choice pending owner approval. Existing reactor vent and extraction gantry must be repaired independently.
 
## QA protocol
One focused test at a time: Nova movement; weapon visuals and transitions; paired animations; enemy animations; damage/death; Rapscallion; Mission One; Mission Two; performance. Record build, scene, reproduction steps, expected/actual, evidence and status. Automated checks do not equal owner acceptance. Keep known defects open until reproduced and verified corrected.
 
## Evidence and update policy
Source: owner instructions and Skippy reports dated Dec 2–3, 2026. Latest asset report: BLACKGLASS Asset Library — Conversion Report & Mission Two Proposal (Dec 2). Update this same file after every assignment or QA session. Do not create dated duplicates. Distinguish reported implementation, automated tests and owner acceptance.

## Dec 3 — Mission One report
Backup: backups/m1_dev_20261203_pre/. Gantry: two stray demo slabs hidden, 14 floating railings lowered, visible east deck replaced with Megakit decking, north railing completed; south bypass opening retained. Full route retest pending. ReactorDataCenter/StealthDuct inspected, exterior bare boxes identified; original defect still unconfirmed. Door_Frame_Square9 opens into empty space; proposed seven-space, two-level Coolant Reclamation Annex, not built. Robot scenes: Raptor, QuadShell, QuadOrb, EyeDrone passed reported acquisition test; Trilobite and GunDrone need retest; no campaign swap yet. Red weapon textures restored; no loadout integration yet. Source: Skippy Dec 3 check-in. No owner QA yet.

## Dec 7 — Owner correction
The owner explicitly disputes the previously reported 20/60 converted count. Do not use it as current progress. Obtain current on-disk pack manifest and reconcile with the 60 entitlements before publishing a count. Skill trees must grant meaningful new actions, not predominantly incremental modifiers. See SKILL_TREE_DESIGN.md for design discussion.
