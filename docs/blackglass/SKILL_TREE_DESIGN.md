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
