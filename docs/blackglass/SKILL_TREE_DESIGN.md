# BLACKGLASS — Skill tree design
December 7, 2026. Design discussion, not implementation. Owner proposals and assistant recommendations remain distinguishable; exact tiers, costs, names, balance and ultimate mechanics require approval.

## Owner direction
Three trees: Combat, Tech and Stealth. Prioritize substantial new abilities over incremental percentage bonuses. Each should have an exciting signature ability. Nova's capabilities remain technological rather than supernatural. Existing Bible establishes two equipped weapon slots (sidearm: pistol, revolver, SMG; primary: rifle, shotgun, sniper), hacking without mandatory minigames, and critical-path access for all builds. Heavy ordnance slot/loadout rules remain open.

## Combat
Owner proposes heavy ordnance access, including grenade launcher; adrenaline charge and Deadeye-style ultimate. During activation, time slows and selectable eligible enemies appear within range; selecting a target triggers a cinematic precision shot with projectile-follow camera and dramatic impact. 
Proposed tiers: 1 handling/movement; 2 heavy ordnance; 3 specialized ammunition and anti-armor capabilities; 4 adrenaline system; 5 Deadeye. Bosses and protected targets may require distinct balance rather than automatic kills. Cinematic skip/shortened replay and accessibility are open considerations.

## Tech
Owner proposes console and robot hacking, secret routes, temporary hostile robot conversion followed by self-destruction, and a deployable quadcopter whose abilities can grow. Potential drone upgrades: through-wall scanning, suppressive fire, automatic robot hacking. Unreal drone asset reportedly acquired; exact name, license, conversion status, animations and actual functionality unverified. Inspect existing asset before creating or buying another.
Proposed tiers: 1 basic terminals/locks/cameras; 2 deployable recon drone; 3 advanced access and temporary robot control; 4 drone scanner, fire support and remote hack; 5 System Override.
Proposed ultimate: cinematic electronic pulse, temporary area-wide takeover of eligible security machines, turrets and robots; compromised hostile robots self-destruct on expiration. No eligible machines means limited utility; consider an alternate fictional electronic-disruption effect, without making all organic opponents helpless. Friendly deployable drone survives. No permanent companion army.

## Stealth
Owner proposes holographic decoys, heavy-target assassinations and active camouflage.
Proposed tiers: 1 quiet movement/takedowns; 2 decoys; 3 rechargeable cloak; 4 heavy takedowns/advanced cloak; 5 Ghost Protocol.
Proposed ultimate: slow time, select several eligible reachable enemies, enhanced cloak and cinematic chain takedowns using existing animation library. Respect actual traversable paths, line of sight, distance, target restrictions and collision; no supernatural teleportation. Heavy and boss eligibility requires balance.

## Shared design proposals
- All trees should remain useful without specializing; never lock critical mission completion behind a specific build.
- Signature abilities should feel distinct: precision damage, electronic control, silent elimination.
- Consider a shared charge framework with per-tree generation conditions (combat success; successful hacks and electronic actions; undetected traversal and takedowns), preventing repetitive farming and allowing charge through normal gameplay.
- Unlocks should grant new verbs; minor tuning nodes only where meaningful. Currency/XP, respec, simultaneous ultimate equip limits, cooldowns, exact unlock requirements and HUD remain undecided.
- Build persistent inventory, weapon definitions and attachment/workbench foundations first. Then reusable ability, unlock and save-state architecture; prototype one basic ability per tree; test drone and cloak; then cinematic ultimate implementations.
- Do not task Skippy to implement the full trees before owner approval.


## Dec 7 — Owner progression revision (supersedes conflicting earlier tier proposals)
Confirmed direction: money is the sole purchasing/progression currency, including weapons, components and skill upgrades. Progression and loadout preparation take place aboard Rapscallion, not in missions. Armory vs Nova quarters allocation remains open. Only one ultimate equipped at a time and one charge meter displayed; investments across trees remain possible. Unlock ultimates relatively early and improve them through later upgrades, rather than gating them behind final tiers. Mission death/failure returns Nova to the ship before deployment, allowing another loadout and approach. Exact refund/respec and persistence rules remain open; proposed restore pre-deployment money/inventory on failure to prevent loss or farming, with deliberate respec separate.

### Deadeye
Owner direction: longer-range selectable cinematic precision elimination, including targets at different elevations where eligible. Begin with one or possibly two selections; later increase to three or four and improve recharge. Exact counts, range, costs, boss behavior and charge generation undecided.

### Ghost Protocol
Owner direction: shorter-range targeted cinematic takedown inspired by Ash from Warframe, initially one target. Unlike Deadeye, the reward is enhanced active camouflage after the takedown; subsequent stealth takedowns extend its duration. Vertical separation and inaccessible targets constrain eligibility; no actual supernatural teleportation is established. Proposed implementation: rapid concealed movement/cinematic transition along validated reachable space. Proposed cap on accumulated cloak duration. Whether later upgrades allow multiple initial targets remains open. Active camouflage remains a separate normal ability. Exact name, range, duration and charge rules open.

### Tech drone and ultimate
Owner direction: acquired Unreal quadcopter is an early candidate companion; capability and conversion feasibility unverified. Enhanced radar reveals enemies through walls in contrast to existing LOS-limited radar. Drone never initiates combat while Nova is undetected; when Nova is not sneaking and enemies actively attack her, it can return fire. Preserve stealth even during drone deployment. Remote hacking is a candidate upgrade/capability, whereas baseline terminal interaction requires proximity; exact availability and mode rules open. Temporary hacked enemy robots fight for Nova then self-destruct. Area-wide System Override remains a candidate, not approved final ultimate; concern about excessive power and dependence on machines. Proposed alternatives: limited target budget and short duration, or drone-centered temporary sensor/control overclock that remains useful without hostile robots. Inspect acquired asset before committing to drone implementation; no purchase or recreation authorized.

### Next design decisions
Tech ultimate identity and eligibility; drone actual functionality; purchase prices and refund/respec rules; charge generation; ability tuning; exact ship station allocation. No full skill-tree implementation authorized yet.

## Dec 7 — Equipment loadout brainstorming
Owner proposes separating permanent skill-tree unlocks/bonuses from selectable mission equipment, using Destiny's ability loadout as a structural reference. One or two interchangeable equipment slots plus one equipped ultimate, with cross-tree combinations (drone + turret, drone + camouflage, heavy ordnance + camouflage). Each tree could unlock 2–3 signature equipment options. Tech drone and Stealth active camouflage are favored identities; Combat heavy weapons or deployable turret are candidates. Exact slot count and equipment roster are not approved. Assistant recommends two equipment slots alongside existing primary/sidearm slots and single ultimate; candidate equipment: Combat heavy ordnance, turret, kinetic shield; Tech drone, electronic disruption device, sensor probe; Stealth camouflage, holographic decoy, acoustic dampener. Avoid redundant equipment roles; decide whether heavy ordnance occupies an equipment slot or weapon slot before implementation. Purchased unlocks persist; equipment-specific benefits require equipping that equipment. All selection and purchases aboard Rapscallion; money only. No implementation authorization; acquired drone asset still needs inspection. Design inventory schema for future equipment IDs and ultimate ID without implementing speculative mechanics.

## Equipment differentiation revision
Owner rejects acoustic dampener as a signature equipment candidate because its function overlaps active camouflage. Owner suggests tranquilizer and frenzy darts inspired by Assassin's Creed IV: Black Flag. Assistant proposes moving quiet movement/sound suppression to permanent Stealth upgrades, and a fictional dart launcher with selectable tranquilizer, frenzy or hallucination effects as a third Stealth equipment candidate alongside camouflage and holographic decoy. Effects, costs, eligibility and roster remain proposals. Tech should emphasize machine manipulation, Stealth organic-enemy manipulation. Spider bot is an additional speculative Tech candidate for inaccessible system interactions; avoid redundancy with support drone, verify existing assets first. No implementation authorized.

## Dec 8 — Legion Protocol and skill-based Ghost Protocol sustain
Owner favors Legion Protocol as Tech's cinematic ultimate: initially summon one dedicated Terminator-like combat robot, eventually three through upgrades; cinematic camera rotation as unit rises, eyes illuminate, then camera returns behind Nova as Legion advances. Damage, durability and functionality upgrades are candidates. Legion itself does not convert hostile robots; ordinary hacking remains separate. Possible later Legion upgrade: automatically interact with/hack compatible doors or equipment. Delivery mechanism unresolved: compact carried package, airdrop (interior limitation), or point-to-point transport with Nova as receiving beacon. Assistant proposes equipment-only transport, physical receiving beacon and energy limitations; these are not canon and need lore approval. Tech must complement stealth and combat while retaining machine-command identity. Owner specifically favors quietly approaching and converting multiple enemy robots, sneaking away and assembling a temporary allied army (necromancer-like playstyle); preserve existing temporary conversion/self-destruct direction unless explicitly revised. No arbitrary simultaneous ally cap approved; balance via availability, duration, resistance and progression. Ensure ordinary drone and Legion can complement other equipment/ultimate builds. Ghost Protocol revision: owner explicitly wants potentially indefinite enhanced camouflage sustained by skilled successive takedowns; supersedes prior proposed duration cap. Balance through enemy spacing, reachability, timing and level design rather than hard maximum duration. Multiple one-off/roaming ultimates per tree discussed as future possibility, not approved launch scope; retain single equipped ultimate. Legion is favored first Tech ultimate; Overclock and Swarm remain alternatives/future candidates. No implementation authorized: current assignment is weapon workbench, followed by shared equipment/ability architecture, skill framework and mission loop before gadget/ultimate implementation.

## Dec 8 — Economy reconsideration, failure refunds and next framework assignment
Owner reopens earlier money-only progression decision: consider a separate XP/perk-point resource for skill trees so weapon and attachment purchases do not compete with perks. No final economy or numerical balance approved. Assistant recommends direct skill points from contracts and meaningful optional objectives, without traditional XP levels or kill grinding; credits for weapons, attachments and physical equipment; points for skill unlocks. Reward stealth and combat equitably. Owner confirms Legion Follow, Engage and Defend Position command concepts. Owner favors mission failure returning to Rapscallion and refunding money/points spent preparing for failed mission, with clear player notification and ability to try different build. Proposed transactional snapshot at start of preparation, rollback failed attempt spending/unlocks/items and resources consistently, preserve prior successful mission progress; exact snapshot boundaries, voluntary abort, quit/reload and repeated retry semantics to decide and test. Do not retain failed-attempt rewards or duplicate items. Owner authorizes next assignment after weapon workbench to cover shared equipment/ability architecture (two interchangeable equipment slots, one equipped ultimate, HUD/input) and skill tree framework/implementation. Develop framework in dependency order, use test definitions before real signature equipment; exact costs, XP model and final tree roster pending. Mission Two branching brainstorm: briefing choices, decision about extracting core or amount of information, exploration rewards, downstream consequences. Not approved mission rewrite; preserve campaign until design clarified. Mission-specific objectives and story consequences must be based on actual mission and Bible. No exact reward amounts approved.

## Dec 8 — Direct skill points, black market respec and first hub tutorial
Owner agrees with direct skill points rather than XP grinding: fixed mission-completion skill-point rewards, beginning after Mission One; aim for roughly 1–3 meaningful unlocks per mission. Final budget must be calculated after tree node counts, costs and campaign length are known. Endgame options discussed: all trees fully unlocked or roughly 2–2.5 trees; assistant recommends 2.5 equivalent trees for normal campaign. All three ultimates and basic signature equipment should be accessible early enough to experiment. No numerical balance locked; illustrative 36 unlocks/30 earned assumes equal cost only. Owner directs full skill-tree respec service exclusively at the previously discussed black market hub, paid with credits, refunding all spent skill points for reallocation. Distinct from free failed-attempt preparation refund aboard Rapscallion. Proposed keep unrelated purchased items, unequip items/ultimates with lost prerequisites, prevent duplicate rewards. Price and exact presentation open. After immediate Mission One opening and first return to Rapscallion, introduce contextual tutorial instructions guiding player to armory for weapons and customization, then loadout/progression station to spend points and equip gadgets and one ultimate. Proposed tutorial should be persistent one-time flags, skippable and nonintrusive, using real stations rather than mandatory pre-mission tutorial. Reasons to revisit completed levels deferred by owner; no replay economy changes authorized. Current workbench assignment remains unchanged. Next framework assignment should support configurable mission skill-point rewards, unlock costs, prerequisite validation, two equipment slots and one ultimate, respec transaction API, and tutorial flags; no actual black-market construction or mission branching authorized yet.

## Dec 8 — Fun-first buildcraft, first equipment unlocks, suit economy and persistent revisits
Owner design philosophy: prioritize fun, satisfying abilities and powerful earned synergies in this single-player game; preserve challenge through encounter design rather than flattening builds. Destiny ability-spam and defensive synergy are references, not mechanics to copy wholesale. Mission One completion provisionally grants two direct skill points; first node in each of three trees grants signature equipment, proposed cost one point each. Stealth: active camouflage; Tech: companion drone; Combat: heavy ordnance or deployable barricade (assistant favors ordnance first; owner has not finalized). Two interchangeable equipment slots plus one ultimate. Heavy ordnance concept: materialize selected heavy weapon via same proposed matter transmission as Legion; ammunition-limited, not timer-limited; dematerialize on depletion; ability to stow and switch back to normal weapons remains owner-open (assistant recommends yes), possible voluntary dismissal and recharge after depletion/dismissal. Multiple future heavy weapon choices. Matter transmission lore still requires canon approval. Owner leans rechargeable equipment over fixed deployment counts; duration, cooldown, recharge rules and numbers not locked. Encourage ability-centric builds and cross-tree interactions; avoid arbitrary caps that undermine fun. Permanent skill nodes should unlock substantial capabilities; consider smaller, simplified trees with recharge/duration/stat tuning primarily purchased as specialized suit upgrades for credits at black market. Earlier suggestion of perk-based recharge upgrades remains open; avoid duplicating modifier systems. Credits purchase many weapons, components, equipment/suit upgrades and paid full respec; skill points unlock meaningful capabilities. Side contracts on revisited locations proposed to award credits only, enabling additional purchases and respec without grinding skill points. Persistent location consequences: prior loud combat could produce higher security/alert; disabled cameras may stay disabled or technicians may be repairing them; hacking may trigger counter-hacker sensors/units; stealth intrusion may trigger specialist patrols where evidence exists. These are candidates, not approved mission rewrites. Proposed record observable mission outcomes (alarm/evidence, casualties, disabled systems, discovered intrusion, completed objectives) rather than moral scores or rigid playstyle labels; use data-driven revisit variants and avoid automatically punishing successful undetected stealth. No fixed prices, rates, reward totals, mission count, final node roster or new mission content authorized. Current workbench unchanged; next framework should accommodate timed and ammo-limited equipment, configurable recharge, permanent unlocks, suit modifier hooks and cross-equipment events without implementing unapproved gadgets.


## Dec 9 — Current design and implementation checkpoint (supersedes earlier conflicting proposals)
Current roster: Combat = Heavy Ordnance / Deadeye; Tech = Companion Drone / Legion Protocol; Stealth = Active Camouflage / Ghost Protocol. Two interchangeable equipment slots, one equipped ultimate. Direct skill points for meaningful contract unlocks; credits for weapons, attachments, physical/suit upgrades and paid black-market-only respec. Mission failure refund transaction is implemented. M1 awards two points once; signature nodes cost one, ultimate nodes two with signature prerequisite; M2 currently awards zero. Intended pacing is first equipment after M1 and first ultimate opportunity after M2; reconcile M2 reward before finalizing. All costs/recharge values provisional.

Active Camouflage: functional, owner-approved visuals (preserve), 8 s active/25 s recharge, unlimited rechargeable uses. Companion Drone: functional Aeris, 40 s/35 s, 25 m enhanced radar, defensive return fire only, 50% unused duration recall credit; future upgrades off. Heavy Ordnance: functional Thumper prototype, six rounds, stow retains ammo, 45 s recharge after depletion; visual hold rejected. See tracker for test details.

Ghost Protocol: Dec 9 implementation orders specify short-range fictional teleport and silent takedown, initially one eligible target, enhanced camouflage reward and uncapped duration extensions from successive stealth takedowns. Supersedes earlier proposed no-teleport method and duration cap. Additional selectable targets and recharge improvements are future upgrades. Skippy reports 27/27 isolated checks; production implemented=false. Provisional prototype settings: 6.1 m, 10 s base enhanced cloak, +5 s per takedown, 0.6 m contact radius, firing breaks; unaware targets on same level with clear LOS, civilians currently eligible (not explicitly approved), camera-center selection. No eligible target retains meter; aborted strike refunds full meter. Meter 100, takedown +20/hack +10/kill +6. Overlap with Active Camouflage reported verified in isolation; full camo regression and campaign testing remain outstanding. Temporary teleport FX, approved regular cloak visual reused; art/animation review pending. Do not treat prototype defaults as settled balance.

Deadeye remains longer-range cinematic selectable elimination with slow-time concept and later multi-target upgrades; not implemented. Legion remains dedicated summoned robot (one initially, eventually up to three), Follow/Engage/Defend Position, distinct from ordinary temporary hostile robot conversion; not implemented. Point-to-point technological delivery favored; exact lore and upgrade details remain open. No new mechanics approved by this checkpoint.

Sunday Dec 13: resume existing Ghost Protocol implementation conversation when Skippy's allowance resets. Riggs continues character deformation separately. Headquarters provides gameplay specs directly and maintains Bible/tracker; do not assume developers can access GitHub. Source: Dec 9 orders and developer reports; see BLACKGLASS_Design_Bible.md and DEVELOPMENT_TRACKER.md.


## Dec 9 — Owner revision: city commerce and illegal ultimate modifications
Supersedes earlier unlimited-from-start Ghost Protocol proposal. City hub unlocks after M3, persistent between contracts; legitimate dealers, alien weapons, attachments, black market mods, intelligence, bars, factions and cosmetic ship decorations. Cosmetic purchases have no gameplay advantage. Workbench acquisition/unlock vs installation remains open; preserve fitting/preview. Paid full respec remains black-market-only.
Ghost Protocol initial short-range single-target fictional teleport/takedown grants longer enhanced camouflage; subsequent stealth takedowns extend/refresh with a finite cap. Illegal purchasable modification removes cap and permits indefinitely sustained effect through successful actions. Existing uncapped isolated prototype is a preserved milestone; configurable cap/modifier integration pending. Exact durations, limits and firing break remain undecided.
Deadeye Protocol grants temporary damage bonus after successful ultimate; subsequent precision kills refresh/extend it with a cap, removable by illegal modification. Whether magnitude stacks remains open; headquarters recommends duration sustain rather than unbounded magnitude. Tech illegal modification candidate allows allied robots to automatically hack other robots; applicable units and chain rules undecided; not baseline Legion behavior. Preserve separate ordinary hacking and Legion systems. No exact prices or numerical balance approved. See Design Bible city/reactive campaign revision. No interruption to current assignments.


## December 14, 2026 — Equipment roster and skill-tree progression

Captain approves the following nine-equipment roster and the latest revisions to Aegis, Shockwave and Singularity. This is design approval, not production implementation.

| Combat | Stealth | Tech |
| --- | --- | --- |
| Thumper (signature equipment) | Active Camouflage (signature equipment) | Aeris (signature equipment) |
| Aegis | Mirage | Sentinel |
| Shockwave | Blink | Singularity |
| Deadeye Protocol (ultimate) | Ghost Protocol (ultimate) | Legion Protocol (ultimate) |

### Progression architecture

Each tree begins with its signature equipment, followed by its ultimate, then branches into additional equipment unlocks and dedicated upgrade paths for each equipment item and the ultimate. All three trees should offer early access to their equipment and ultimate experiences, so players can experiment before specializing. Preserve two interchangeable equipment slots and one equipped ultimate, allowing cross-tree builds. Black market ultimate modifications are purchased through commerce rather than ordinary skill points.

Target normal campaign completion at approximately 1.5–2 fully unlocked trees' worth of skill-point investment. This supersedes the earlier 2–2.5-tree discussion. Establish the complete node roster and total costs before calculating mission skill-point awards; distribute rewards according to final campaign mission count and desired pacing. Continue direct mission-completion skill points rather than XP grinding. Retain existing provisional implementation values until balancing is authorized. Similarly, defer final credit payouts and item prices until the weapon, attachment, equipment and upgrade inventory and mission count are established. No fixed new costs or payouts approved. Preserve paid black-market respec and existing failure/refund rules.

### Combat equipment

- **Thumper:** retain existing ammunition-limited, stowable heavy ordnance. Candidate upgrades: capacity, recharge and energy effects; detailed node roster remains open.
- **Aegis:** directional forearm-projected energy riot shield, mobile with Nova rather than a stationary barricade or omnidirectional health buffer. Proposed handling allows pistol use but not two-handed weapons while deployed; retracts on depletion or manual deactivation. Upgrade concepts: Reinforced Barrier (durability), Deflection (reflect a portion of incoming game damage), Overcharge (shield regeneration), Bulwark (wider protective coverage).
- **Shockwave:** Nova punches the ground, creating an expanding energy pulse that ragdolls nearby enemies and deals minor damage. Crowd control is its primary purpose, with the satisfying knockback feel of Skyrim's Unrelenting Force. Upgrade concepts: Seismic Expansion (radius), Concussion (damage), Aftershock (secondary pulse), Rapid Recovery (cooldown). Shockwave Aftershock is distinct from Deadeye's modification of the same name; use distinct internal IDs.

### Stealth equipment

- **Active Camouflage:** preserve approved visual appearance and existing baseline gameplay. Upgrade concepts: duration, recharge and movement efficiency.
- **Mirage:** deploy a temporary holographic projection that attracts enemy NPC attention. Upgrade concepts: projection duration, additional illusions and configurable behavior. Distinguish ordinary Mirage from Ghost's Poltergeist ultimate modification and Legion Phantom's support effects.
- **Blink:** short-range teleport to valid environmental destinations without requiring a selected enemy. Upgrade concepts: range, recharge and additional charges. Respect authored traversal and mission progression.

### Tech equipment

- **Aeris:** retain existing companion drone, enhanced radar and defensive assistance behavior. Upgrade concepts: sensor capabilities, durability and support functions.
- **Sentinel:** deployable stationary robotic support platform. Upgrade concepts: deployment duration, durability and interchangeable support modules.
- **Singularity:** temporary gravity vortex that draws nearby enemies and movable objects toward its center; complements Shockwave's outward crowd-control effect and permits cross-tree combinations. Upgrade concepts: Event Horizon (radius), Gravity Well (duration), Compression (damage while active), Collapse (energy burst on expiration). Replaces the rejected Override equipment proposal; ordinary hacking remains a separate existing system.

All upgrade names and concepts above are the current working roster. Final prerequisite graph, exact node count, numerical tuning, cooldowns, effect limits, animation and VFX requirements remain to be specified. Do not lock the earlier illustrative 54-node count: some equipment branches now contain four proposed upgrades, and Legion frame progression requires separate accounting. Existing ultimate rosters are unchanged. No additional developer assignment or production changes are authorized by this entry.


## December 14, 2026 — Reconciled standard skill nodes and black market equipment modifications

Captain approves the expanded roster subject to retaining previously documented abilities. This entry consolidates the preceding equipment and ultimate designs, rather than replacing their baseline mechanics. Standard skill points improve equipment and unlock capabilities; credit-purchased black market modifications add exceptional effects. Preserve earlier named upgrades when their effects are retained.

| Equipment | Four standard upgrade nodes |
| --- | --- |
| Thumper | Ammunition capacity; recharge; damage; expanded heavy ordnance selection |
| Aegis | Reinforced Barrier (durability); Overcharge (regeneration); Bulwark (coverage); movement efficiency |
| Shockwave | Seismic Expansion (radius); Concussion (damage); Rapid Recovery (cooldown); stagger duration |
| Active Camouflage | Duration; recharge; movement efficiency; activation cost/energy efficiency (exact resource model open) |
| Mirage | Projection duration; additional projections; deployment range; recharge |
| Blink | Range; recharge; additional charge; recovery delay |
| Aeris | Radar coverage; durability; deployment duration; recharge |
| Sentinel | Durability; deployment duration; recharge; selectable support configurations |
| Singularity | Event Horizon (radius); Gravity Well (duration); recharge; gravitational strength |

| Equipment | Credit-purchased black market modifications |
| --- | --- |
| Thumper | Overload (energy discharge effect); Bottomless (conditional ammunition restoration) |
| Aegis | Reversal (previously named Deflection, reflects incoming game damage); Guardian (surrounding protective field) |
| Shockwave | Aftershock (second pulse); Earthshatter (temporary gravitational disruption) |
| Active Camouflage | Adaptive Veil (conditional automatic reactivation); Shadow Runner (movement bonus while cloaked) |
| Mirage | Doppelgänger (animated Nova duplicates); Haunting (multiplying projections) |
| Blink | Echo (holographic copy); Rewind (return to previous valid position within a limited window) |
| Aeris | Replication (temporary secondary support drone); Lifeline (emergency health recovery) |
| Sentinel | Awakening (mobile companion mode); Network (second Sentinel) |
| Singularity | Compression (damage while active); Collapse (energy burst on expiration) |

Aegis Deflection/Reversal, Shockwave Aftershock, and Singularity Compression and Collapse are relocated from earlier general upgrade proposals into the black market, not removed. Existing baseline functions, visuals, and all nine equipment identities remain intact. Earlier candidate drone remote hacking, automatic robot hacking and expanded fire support are not silently promoted to standard nodes; ordinary hacking remains separate and Legion Overseer retains its machine-control identity. Exact overlap among Mirage, Ghost Poltergeist and Legion Phantom, and among emergency recovery effects, requires balance and compatibility review.

| Ultimate | Standard nodes beyond initial unlock | Black market options (unchanged) |
| --- | --- | --- |
| Deadeye | II; III; Adrenaline; Overdrive; Rapid Recharge | Bloodlust; Timebreaker; Aftershock; Second Chance; Overkill |
| Ghost | II; III; Extended Veil; Phase Shift; Rapid Recharge | Eternal Ghost; Phantom; Spectral Surge; Vanishing Act; Poltergeist |
| Legion | Second unit; third unit; Medic; Engineer; Bastion; Rapid Recharge | Bruiser; Specter; Overseer; Phantom; Revenant (mechanics tentative) |

Operator is included with the initial Legion unlock, not counted again. Maintain all earlier ultimate mechanics and frame descriptions. Distinct IDs for same-name upgrades across abilities. Counts: Combat 21, Stealth 21, Tech 22 = 64 standard nodes (each tree includes three equipment unlocks, twelve equipment upgrades, and one initial ultimate unlock). Black market: eighteen equipment modifications plus fifteen ultimate modifications/frame options = 33, including tentative Revenant. Total 97 progression and purchase entries, excluding ordinary weapons, attachments and cosmetics. At equal node weights only, the target of 1.5–2 trees is approximately 32–43 nodes; actual skill-point budget depends on final weighted costs. No new prices, mission rewards, prerequisite graph beyond the established early-unlock structure, modification slot counts, or numerical tuning are locked. No production changes authorized.


## December 14, 2026 — Legion source downloads and roster revision

Captain confirms eight Legion GLB models downloaded into the new Legion folder in the main source asset area. Finder screenshot shows these exact filenames:

| Frame | Downloaded filename | Classification |
| --- | --- | --- |
| Operator | Legion A.glb | Standard |
| Bastion | Legion Bastion.glb | Standard |
| Engineer | Legion engineer.glb | Standard |
| Medic | Legion Medic.glb | Standard |
| Overseer | Legion Overseer.glb | Black market |
| Phantom | Legion Phantom.glb | Black market |
| Revenant | Legion Revenant.glb | Black market; mechanics deferred |
| Wraith | Legion Wraith.glb | Black market; formerly Specter / Concept C |

Captain adopts Wraith as the name for Concept C. Distinguish Wraith's covert operative role from Phantom's holographic deception and allied concealment. Captain confirms the bulky Bruiser (Concept B) was never made and elects to proceed without it. Archive its concept artwork and historical design; remove it from the active roster and planned purchases. Active Legion roster: four standard and four black market frames. Standard skill nodes remain 64; black market options decrease from 33 to 32 including tentative Revenant; combined entries 96. Earlier nine-frame generation/download statements and counts are superseded.

Recommended source location from earlier discussion: /Volumes/BLACKGLASS/Nova Game/assets/models/Legion/ . Captain confirms a Legion folder in the main asset area, but the screenshot does not establish its absolute path. Exact location to confirm at handoff. Separate Bastion shield download is not established by this screenshot. Rig, mesh, texture and animation validation remain pending; do not equate downloaded GLB with production readiness.

Captain is downloading an upgraded Vesper model, Major Bunny and other crew assets into a new Crew folder in the same source asset area, and syndicate leaders into a new Syndicate folder. These are in-progress owner plans, not confirmed downloads. Preserve prior approved Vesper assets. Await filenames/photos before recording completion. Riggs continues 018A; no shared Godot reassignment authorized.


## December 14, 2026 — Ultimate Protocol Expansion: Warpath and Ghost

**Owner-directed design revision — implementation pending.** This dated entry supersedes conflicting earlier ultimate architecture. Preserve all historical Deadeye and Ghost designs, approved assets and implementation milestones. Do not interrupt active assignments or install changes without separate authorization.

### Shared architecture
Combat: Warpath Protocol; Stealth: Ghost Protocol; Tech: Legion Protocol. Each signature ultimate has selectable configurations with transformative gameplay, distinct visuals, brief satisfying activation sequences and meaningful progression. One equipped ultimate at a time; configuration selection and loadout preparation aboard Rapscallion. Standard configuration unlocks through skill-tree progression; exceptional enhancements through black market commerce. Support interior and exterior gameplay; return full player control after cinematic activation. No forced numerical symmetry, unnecessary restrictions, new final statistics, prices, cooldowns, costs or prerequisite graphs.

### Warpath Protocol — Combat
Experimental powered armor; black armor with crimson energy channels, Nova wristblade design language, prominent Bunny insignia on back, distinct silhouettes, powerful materialization and deactivation. Shared activation: holster conventional weapons, slam fist into opposite palm, cinematic camera rotation, materialize armor, illuminate crimson systems, manifest configuration equipment, return to normal third-person gameplay.

**Ravager:** athletic, aggressive melee berserker armor; conventional firearms holstered; oversized crimson energy forearm blades, responsive melee, rapid movement, assisted in-game melee targeting, impactful ragdoll reactions, energy trails and continuous control. Substantial damage resistance (owner's provisional 75–80% reduction is not final). Candidate progression: duration, resistance, responsiveness, movement, blade effects and recharge. Conditional duration extensions and exceptional black market enhancements open. Must feel like a different playable version of Nova, not a damage buff.

**Devastator:** heavier mobile armored game platform, retaining player movement and aiming; two independently operating shoulder-mounted fictional systems, materialized heavy weapon (minigun candidate), substantial protection, distinctive animation and effects, limited duration. Heavy weapon choice, duration and resource model undecided. Keep human-scale compatibility with corridors, facilities, arenas, exterior environments and standard traversal; no flight or oversized transformation. Candidate progression: duration, heavy weapon performance, shoulder-system capabilities, resilience, movement efficiency and recharge. Black market enhancements open.

**Third configuration:** reserved, not approved. Chronos, Cataclysm, Dreadnought, Reactor, Titan and Vengeance were explored but not selected. Deadeye historical design remains recoverable; possible future relationship to Warpath undecided.

### Ghost Protocol — Stealth

**Current equipment progression (December 15 owner revision):** Active Camouflage → Specter or Huntress → Mirage (holographic decoy) → Doppelgänger (holographic disguise). Blink retired; Tech third equipment slot open. Equipment and standard upgrades cost 1 SP; ultimates cost 2 SP. Purchased nodes expand/collapse optional upgrade branches. See latest Stealth skill tree entry for details.
Retains experimental enhanced camouflage and approved visual appearance. Two distinct configurations.

**Specter:** original Ghost concept, close-range stealth gameplay. Select eligible NPC; enhanced cloak activates; scripted cinematic elimination; return to normal gameplay under enhanced cloak; subsequent qualifying in-game stealth eliminations extend duration up to a finite standard cap. **Eternal Ghost** black market enhancement removes that cap but still requires maintaining the gameplay loop; not unconditional permanent invisibility. Preserve Nova wristblade identity and approved camouflage visuals. Reconcile existing progression (additional eligible cinematic targets, duration, recharge) and prior black market modifications rather than silently removing them.

**Huntress:** ranged precision gameplay using enhanced camouflage and materialized energy bow. Successful headshots are the owner's proposed qualifying game event for maintaining cloak; exact eligibility, extension and whether elimination is required remain open. Distinct dark mechanical BLACKGLASS bow with illuminated materializing components, draw/release/deactivation effects, brief cloak-and-bow activation cinematic and prompt return of control. Exact choreography undecided; do not copy Destiny Nightstalker presentation. Candidate progression: cloak duration, bow responsiveness, precision reward conditions, recharge and energy effects. Exceptional Huntress-specific black market enhancement remains open, not a simple duplicate of Eternal Ghost.

**Third configuration:** reserved. Wraith, Eclipse, Nightmare, Paradox, Puppeteer, Chameleon and Blackout were explored but not selected. Future design must be genuinely distinct and work in interior and exterior environments.

### Legion Protocol — Tech
Preserve existing design, one to three summoned units and individually selectable squad configurations. The submitted expansion memo repeats an older nine-frame roster (Operator, Medic, Engineer, Bastion; Bruiser, Specter, Overseer, Phantom, Revenant). **Roster conflict explicitly flagged:** Captain's later asset-download decision in this project removed unmade Bruiser and renamed Legion Specter to Wraith, with eight downloaded frames and separate Bastion shield confirmed in Finder screenshots. Because the memo explicitly requests no Legion redesign, retain the last confirmed eight-frame active asset roster pending Captain clarification; archive Bruiser, do not assign new generation or restore it silently. Revenant mechanics remain deferred. Ghost Specter is distinct from Legion Wraith (formerly Specter); use distinct internal IDs and preserve legacy references.

| Combat — Warpath | Stealth — Ghost | Tech — Legion (last confirmed roster) |
| --- | --- | --- |
| Ravager | Specter | Operator |
| Devastator | Huntress | Medic |
| Reserved | Reserved | Engineer |
| | | Bastion |
| | | Wraith |
| | | Overseer |
| | | Phantom |
| | | Revenant |

### Progression and implementation boundaries
Earlier totals of 64 standard nodes and 33 black market options (subsequently 32 after Bruiser removal, before this redesign) are historical planning figures, not current finalized totals. Reconcile after configuration-specific progression and black market enhancements are designed. Preserve existing nine ordinary equipment items, their upgrade branches, two interchangeable equipment slots, and campaign target of 1.5–2 equivalent skill trees unless separately revised. No final numerical tuning or third configuration is authorized. No immediate production implementation or developer reassignment authorized.


## December 14, 2026 — Ultimate configuration trade-offs and competing concept art

**Owner directive:** each configuration must offer meaningful advantages and disadvantages; choosing one should be difficult. No artwork winner, final balance, new upgrade or implementation is approved. Compare both HQ and Rum Island concept sets, eight boards total. Red Warpath and purple Ghost are the shared visual direction.

### Candidate gameplay trade-offs — review only

| Configuration | Player advantage | Opportunity cost / downside | Ideal game experience |
| --- | --- | --- | --- |
| Warpath Ravager | Responsive melee, mobility, resilience, dramatic impacts | No conventional firearms during active state; distant or inaccessible NPCs reduce opportunities; finite active window | Fast, physical, close-range action |
| Warpath Devastator | Sustained ranged pressure, heavy armor, independent fictional shoulder systems | Heavier handling and slower movement are candidate trade-offs; no Ravager mobility or melee kit; conspicuous transformation; finite active window | Heavy, deliberate action spectacle |
| Ghost Specter | Enhanced camouflage, cinematic opening, qualifying stealth eliminations sustain duration | Requires eligible NPCs for the initial cinematic and subsequent sustain; no Warpath protection or Huntress bow; sparse encounters limit extension | Stealth timing and flow |
| Ghost Huntress | Enhanced camouflage, materialized energy bow, precision-based sustain | Missed qualifying game events consume the active window; no Specter cinematic opening or Warpath protection; precision requirement imposes player skill demand | Precision-oriented ranged stealth |
| Legion | Flexible autonomous allied squad composition, support and persistent battlefield presence during active state | No personal transformation, enhanced cloak or Warpath armor; allied AI/pathfinding and squad survival affect value | Squad management and support |

The trade-offs are proposals, not implementation orders. No arbitrary penalties merely for symmetry. Each should have situations where it feels like the best choice and situations where another is more attractive. Upgrades should amplify identity without erasing all opportunity costs; exceptional black market effects can bend rules through earned progression. Keep one equipped ultimate and Rapscallion loadout selection. Test all configurations across varied encounter types, interiors/exteriors, traversal, boss encounters and different player skill levels before finalizing. Avoid mandatory mission-specific ultimate choices. No numerical balance changes yet.

### Art review — eight supplied boards, in upload order

1. HQ Huntress: purple hood, enclosed angular visor, weathered armor, long cloak, glowing bow, turnaround and activation strip. Header incorrectly includes “1”; use Ghost Protocol — Huntress. Physical quiver/arrow presentation and cloak material are concept choices only.
2. Rum Island Huntress: sleek purple helmet and ponytail, compact silhouette, purple bow, materialization storyboard. Shadow Archer, adaptive arrows and additional arrow types are unapproved proposals.
3. Rum Island Specter: matching purple helmet and ponytail, compact armor, optical distortion states, wristblade, Eternal Ghost and targeted cinematic. Deep cloak state and additional armor presentation are not approved changes to existing camouflage.
4. Rum Island Devastator: red helmet and ponytail, pronounced shoulder equipment, heavier armor, progression imagery and combat illustration. Duration extensions and pictured equipment tiers are proposals.
5. HQ Specter: visible canonical red-haired Nova, lightweight armor, refractive camouflage, wristblade and cinematic storyboard. Strong continuity with existing Nova; compare with helmeted alternative.
6. Rum Island Ravager: red helmet and ponytail, paired energy blades, heavier segmented armor, staged progression imagery. 75–80% reduction remains provisional; duration extensions not finalized.
7. HQ Ravager: fierce enclosed red visor, red ponytail, aggressive armor silhouette, twin energy blades, bunny-and-crossbones and materialization storyboard. Compare helmet and silhouette with Rum Island.
8. HQ Devastator: angular red visor, bulky armor and heavy fictional equipment, bunny-and-crossbones, activation strip. Compare weight, silhouette and visual differentiation with Rum Island.

Review direction: HQ Warpath has more angular aggressive helmets; Rum Island's common armor language is more consistent across all four boards. HQ Huntress hood provides a more distinct silhouette from Specter, but its cloak and physical quiver are not required. Rum Island's Ghost boards better visualize a shared purple technological family; HQ Specter better preserves ordinary Nova's visible identity. Keep both options open. No new armor transformation requirement for Ghost; preserve existing approved camouflage. Art labels and illustrations do not authorize gameplay additions. All eight source boards supplied in chat; image binary archival in repository pending (text-only GitHub write interface). 

### Open decisions
Select final silhouettes, helmet/hood treatment, insignia variants, bow materialization and cloak presentation; choose sustain rules and meaningful strengths/weaknesses through prototyping. Shadow Archer is a candidate name only. Deadeye archive and eight-frame Legion continuity retained. No third Warpath or Ghost configuration forced. No final node counts, stats, prices, costs or cooldowns; no disruption to Riggs or Skippy.


## December 15, 2026 — Huntress redesign: ammunition-based tactical archer

Captain's current design direction supersedes the earlier timed precision-cloak Huntress concept. Specter remains the foundational Ghost configuration and is Skippy's next assignment after Level Two; do not change or delay it.

Huntress summons a signature violet energy bow with six selectable fictional game ability types and a shared finite ammunition pool rather than an ultimate duration timer. Captain favors 12 total arrows (provisional; 10 also discussed), not 12 per type. Player chooses how to allocate the pool. Preserve concept board's black/violet hooded visual identity as a candidate, not final asset approval.

| Arrow | In-game ability concept |
| --- | --- |
| Marionette | Temporary player control of an eligible NPC; bosses immune per concept board. |
| Frenzy | Temporary NPC faction-hostility status effect. |
| Demolition | Fictional high-damage area effect. |
| Gravity | Temporary localized zero-gravity field affecting NPCs and movable game objects. |
| Grapple | Rapid movement to valid game traversal anchors; cinematic NPC interaction candidate. |
| Zipline | Temporary traversable connection between valid game anchors. |

Candidate rules discussed by HQ: radial selector; one charge per use; bow dematerializes when pool exhausted; recharge begins after deactivation; ordinary Active Camouflage compatibility rather than unlimited enhanced invisibility. These are proposals, not settled implementation rules. Huntress emphasizes resource management, traversal and versatile game interactions; Specter retains superior enhanced camouflage and chain-based sustain. Optional exploration opportunities must not make Huntress mandatory for campaign completion. No Warpath armor protection assumed.

Candidate progression for later review: 12/15/18 shared charges, Energy Efficiency, Rapid Recharge; black market ideas Bottomless Quiver (conditional charge recovery), Quantum Quiver (enhanced effects), Second Wind (one-time reserve). No approval of these upgrades, exact values, recharge, costs or prerequisites. Final pool size, ability eligibility, interactions with ordinary equipment and implementation details remain open. Preserve historical Huntress precision-cloak concept for reference, but it is no longer the leading design. No implementation authorization or interruption of active assignments. Source: Captain's supplied Huntress tactical archer concept board and accompanying discussion; image itself not uploaded to repository by text-only interface.


## December 15, 2026 — Doppelgänger replaces Singularity

Captain directs replacement of Singularity with Doppelgänger in the Tech equipment roster. Doppelgänger is a fictional holographic disguise ability: targeted activation adopts the visual identity of a selected NPC, including officer/specialist archetypes; untargeted activation adopts a common unit appearance. Social stealth is its gameplay identity, distinct from Active Camouflage. Preserve historical Singularity documentation; its existing upgrade branch is retired from active planning pending replacement design. Tech equipment roster: Aeris, Sentinel, Doppelgänger. Duration, eligibility, NPC recognition rules, progression, black market upgrades and balancing remain undecided. No implementation authorization or change to active developer assignments.


## December 15, 2026 — Huntress arrow roster revision

Captain replaces Zipline with Blackout because Grapple already provides traversal. Current six fictional game arrow abilities: standard Grapple (valid surface traversal or automatic assassination animation on an eligible NPC), Frenzy (NPC faction-hostility status), Demolition (area damage); black market unlocks Gravity (localized zero-gravity game field), Marionette (temporary eligible NPC possession), Blackout (EMP-style electronic/robotic game status effect). Preserve shared finite ammunition pool, provisional 12 total, no ultimate duration timer. Exact eligibility, effect durations, prices, progression and balance remain open. Zipline archived, not active. This supersedes earlier arrow roster; Specter and developer assignment priorities unchanged. No implementation authorization.


## December 15, 2026 — Huntress Phantom Arrow approval

Captain approves adding Phantom Arrow, the basic silent energy arrow for fictional precision gameplay, with no exotic secondary effect. Current Huntress roster: four standard types (Phantom, Grapple, Frenzy, Demolition) and three black market unlocks (Gravity, Marionette, Blackout). All seven draw from the same provisional 12-arrow pool, not separate pools; no ultimate duration timer. Zipline remains retired. Specter remains unchanged. This supersedes earlier six-type counts. Final balance, costs, recharge and progression remain open; no production implementation authorization.


## December 15, 2026 — Huntress final base capacity and Captain's cinematic direction

**Approved:** 12 shared arrows at base, no duration timer; seven types (Phantom, Grapple, Frenzy, Demolition standard; Gravity, Marionette, Blackout black market). The supplied updated Trickster Archer board is the selected visual reference: hooded, helmetless Nova, recognizable face and auburn hair, violet accents, lightweight black armor, cloak and Bunny insignia. Its printed 10-arrow and six-type labels are obsolete; written design governs.

Captain's description, verbatim: "The animation would spin around her while she pulls the hood over her head as it materializes and flicks the bow out and the quiver materializes". Interpret the spin as the cinematic camera orbit, then return to player control. No helmet. No additional choreography or balance changes approved.

Original artwork attachment: 64F735D5-F42E-4D48-AD04-622458DAB4BA.webp (Captain's December 15 upload). Repository binary upload pending; do not substitute an earlier helmeted concept.


## December 15, 2026 — Legion activation and Huntress artwork confirmation

Captain-directed Legion cinematic: the camera pans around Nova while she types into her wrist computer; a selected Legion frame steps forward while materializing, facing the camera; the camera pans back behind Nova and returns control. Adaptation for two or three frames remains a presentation task; no new armor requirement or gameplay change is approved. Warpath retains shared fist-to-palm activation with configuration-specific ending; Ghost shared hood gesture for Specter is a candidate pending explicit approval, Huntress hood animation already approved. Preserve existing mechanics and assignments.

Captain uploaded the approved helmetless Huntress concept to GitHub (PNG, not WEBP). Written seven-arrow roster and 12 base shared charges override outdated artwork labels.

![Approved Huntress visual reference](64F735D5-F42E-4D48-AD04-622458DAB4BA.png)

## December 15, 2026 — Stealth skill tree and expandable upgrade architecture

Captain approves moving Doppelgänger from Tech to Stealth in place of Blink, whose traversal role overlaps Huntress Grapple. Current Stealth progression: Active Camouflage (1 SP) -> choose Specter or Huntress (2 SP each, either unlock permits progression; both can be purchased) -> Mirage (1 SP) -> Doppelgänger (1 SP). Tech retains Aeris and Sentinel; third equipment slot undecided. Singularity and Blink are historical, not active. No automatic replacement of Tech slot.

Purchased equipment and ultimate nodes retain their identity and can independently expand/collapse optional upgrade side branches. Side branches do not reconverge or gate main progression. Each standard upgrade costs 1 SP. Black market purchases are separate and not displayed in this tree. Preserve one equipped ultimate and two interchangeable equipment slots; no free reset button (existing paid black-market respec remains). Use the approved Warpath three-panel UI layout, violet Ghost accents and helmetless, hooded Nova artwork for both Ghost configurations.

| Node | Standard upgrade design (existing or proposed for concept review) |
| --- | --- |
| Active Camouflage | Duration; recharge; movement efficiency; energy efficiency (existing roster) |
| Specter | Extended cloak duration; qualifying sustain extension; additional cinematic target capacity; faster recharge (proposed presentation roster, final tuning open) |
| Huntress | Shared quiver capacity; bow draw speed; arrow effectiveness; faster recharge (proposed presentation roster, final tuning open) |
| Mirage | Projection duration; additional projections; deployment range; recharge (existing roster) |
| Doppelgänger | Disguise duration; recharge; disguise stability; expanded eligible identities (proposed, not approved mechanics) |

Doppelgänger is targeted holographic NPC disguise or default common-unit disguise when untargeted; social stealth distinct from Mirage decoys and camouflage. Earlier same-name Mirage black market modification is historical naming conflict to resolve separately. Huntress retains 12 shared base arrows, no duration timer, four standard arrow types and three black market types. Specter retains capped sustain and manual hotkey targeting. Both hooded and unhelmeted, with hood materializing during pull-up. Proposed four upgrades per node yield 27 SP to complete Stealth (3 equipment + 4 ultimate + 20 upgrades), subject to approval of detailed upgrade roster. No production change or developer orders authorized.

## December 15, 2026 — Tech equipment: Regeneration Field approval

Captain approves Regeneration Field as the third Tech equipment alongside Aeris and Sentinel. It deploys a nanotechnology field that restores Nova's health, reconstructs ammunition and accelerates equipment regeneration. Exact rates, radius, duration, ultimate recharge exclusion and individual standard upgrades remain design proposals pending confirmation. Hive and other alternatives are not active equipment. Legion is the sole Tech ultimate (2 SP), including Operator at initial unlock; Medic, Engineer, Bastion, two-unit capacity and three-unit capacity are separate standard upgrades (1 SP each); previously documented recharge upgrade remains subject to final roster reconciliation. Black-market frames remain separate. **Approved black-market modifications:** Mobile Nexus — the regeneration field follows Nova instead of remaining stationary; Phoenix Protocol — fatal damage within the active field triggers a revival and consumes its remaining field energy. Overclock, Infinite Magazine and Network Synchronization are archived alternatives, not selected upgrades. Revival health, cooldown, stacking and balance remain open. Standard field is stationary; Mobile Nexus removes this limitation. Black-market upgrades are excluded from the standard skill tree. No production implementation or developer reassignment authorized.

## December 15, 2026 — Combat skill tree UI reference

### Warpath — collapsed view

![Approved Warpath collapsed skill-tree UI](3182572C-29FF-4EEF-B68A-1CDCCA5EC283.png)

Captain-selected visual layout: three specialization tabs, left portrait and point legend, central progression nodes with expandable upgrade branches, right selected-ability artwork and details. Warpath progression: Thumper (Heavy Ordnance, 1 SP), Ravager or Devastator (2 SP each), Aegis (Riot Shield, 1 SP), Shockwave (1 SP). Ordinary upgrades cost 1 SP. The artwork is authoritative for interface styling, not final upgrade counts, names or mechanics. The pictured Unrelenting Force label refers to Shockwave; the pictured reset control does not supersede the existing paid black-market respec design. Purchased abilities expand independently into optional horizontal upgrade bars; these do not reconnect into or gate the main progression. No production implementation authorized.

### Warpath — expanded view

![Approved Warpath expanded skill-tree UI](B7D6CB8E-885B-47DA-A56B-260F413B41F6.png)

Captain-selected expanded interface reference. Retain the same portrait, tabs, progression layout and selected-ultimate detail panel as the collapsed view. Upgrade labels and counts pictured are illustrative; written mechanics and final balancing govern.

## December 15, 2026 — Stealth skill tree UI reference

### Ghost — collapsed view

![Approved Ghost collapsed skill-tree UI](234E36F9-FB72-4F19-97E3-E67AB29A130D.png)

Captain-selected interface reference. Preserve the established three-panel augmentation matrix, violet Ghost identity, helmetless hooded Nova, and Specter detail artwork. Progression: Active Camouflage (1 SP) → Specter or Huntress (2 SP each) → Mirage (1 SP) → Doppelgänger (1 SP). Standard upgrades cost 1 SP and expand independently after purchase. Artwork is the interface reference; written mechanics govern. No production implementation authorized.

### Ghost — expanded view

![Approved Ghost expanded skill-tree UI](../ADB07BC4-B53B-40BC-B623-D6E6BD6F7097.png)

Captain-selected expanded interface reference. Preserve the same three-panel layout, violet accents, helmetless Nova artwork, and Specter detail panel as the collapsed view. Upgrades expand as optional side branches and do not gate the main progression. Pictured upgrade counts, values and reset controls are illustrative; written design and paid black-market respec rules govern. No production implementation authorized.

## December 15, 2026 — Tech skill tree UI reference

### Legion — collapsed view

![Approved Legion collapsed skill-tree UI](ACDABAD7-7736-4601-998C-043BEB004D20.png)

Captain-selected interface reference: cyan Tech identity, established three-panel layout and Legion Protocol artwork in the selected-ability panel. Main progression: Aeris (1 SP) → Legion Protocol (2 SP) → branching Sentinel and Regeneration Field (1 SP each). Operator is included with Legion; additional frame and capacity unlocks are separate standard upgrades. Purchased nodes expand independently into optional upgrade bars, each costing 1 SP; black-market modifications remain separate. Artwork is authoritative for interface styling, not final upgrade counts or mechanics. No production implementation authorized.

### Legion — expanded view

![Approved Legion expanded skill-tree UI](254DF60A-ECAE-4FE0-BFB0-9113CABDF176.png)

Captain-selected expanded interface reference. Preserve cyan styling, Legion detail artwork, and Aeris → Legion Protocol → Sentinel and Regeneration Field progression. Optional upgrade bars do not gate main progression. Operator is included at initial Legion unlock; Medic, Engineer, Bastion, two-unit capacity and three-unit capacity are separate unlocks; recharge remains subject to final roster reconciliation. Pictured upgrade labels, counts and reset control are illustrative and do not override written mechanics or paid black-market respec. No production implementation authorized.

