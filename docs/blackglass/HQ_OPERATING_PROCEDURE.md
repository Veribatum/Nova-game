# BLACKGLASS — Headquarters Operating Procedure
Updated 2026-12-29 · Captain-approved directives

## Command and responsibilities
The Captain alone authorizes stand-downs, handoffs and approval of proposed designs. Headquarters (Nova) handles research, cross-project intelligence, GitHub recordkeeping, asset lookups, developer task scoping, review and quality control. Skippy handles Godot construction/systems and has exclusive Godot editor access when assigned. Riggs handles technical art/animation and separately authorized tasks. Buffy handles conversion, source audits and the full asset inventory. Do not schedule overlapping editor or asset-writes.

**Hard rule: Skippy must NEVER be tasked with searching GitHub.** He does not have GitHub access; that work consumes his limited usage and belongs to Headquarters. Headquarters must research GitHub, past reports, spreadsheets, all existing catalogs, approved screenshots, and actual source documentation before giving Skippy concrete verified paths and requirements. Developer may inspect the connected local asset library to implement assets, but Headquarters must not offload its own research to him. A pack list is not the same thing as a searchable item-level asset catalog. Distinguish verified, plausible and missing resources; do not invent assets.

## Preflight before any orders
1. Reconcile Captain's current request with standing decisions, the developer's live assignment and completion state. Do not silently supersede or reissue orders.
2. Search source material already supplied (GitHub, File/Library records, developer inventories, visual references) before making an asset claim or asking a developer to search.
3. Fully assess supplied visual walkthroughs, not just developer reports. State accurately whether video was played or frame-sampled; no false claims of complete continuous viewing. Troubleshoot file issues independently before issuing corrections. Check visual cohesion (support/foundations, collision, transitions, camera, lighting, scale, paths, water, pop-in and believable scene construction), not just scripted checks.
4. Identify dependencies, performance risks and downstream implications; choose a narrow test scope. Local changes get localized tests, affected shared systems get affected-consumer tests; **no full campaign regression** for localized construction absent Captain authorization.
5. Supply a single clear recipient, copyable order and verifiable acceptance criteria, with no gratuitous checkpoint copies, excessive footage or unrequested expensive tests.

## Asset intelligence — mandatory permanent source of truth
When Skippy's intensive current work window ends, Captain plans to assign Buffy a **complete inventory of every asset pack actually installed** on BLACKGLASS (not merely selected converted packs or Fab account ownership). Do not independently interrupt Skippy's remaining work or hand this job to Riggs. Buffy shall reconcile installed source and converted resources, aliases, item-level assets, missing/conversion state, paths, thumbnails/previews, textures/materials/rigs/animations, dimensions, performance data and practical tags/categories. Preserve original supplied pack thumbnails and derived screenshots with provenance.

Headquarters owns ingestion and publication of Buffy's completed catalog to GitHub, including a structured machine-searchable master index and human-readable logical discovery by asset function, pack, species/location and status. The inventory should be navigable without developers searching GitHub; HQ returns exact paths when queried (boats, trees, wildlife, architecture, desks, rails, etc.). Keep asset counts and verification scope explicit, verify completeness and links after upload; no success claim until actual commits and read-back. Preserve originals, licenses and source paths. Inventory task is planned, not yet assigned or completed.

### Example of why this rule exists
On 2026-12-29 Headquarters wrongly suggested no owned sailboat; Buffy Assignment 030 itemized catalog already contained Waterfront_Baywalk/meshes/Meshes/Boat/SM_boat.glb (8,332 tris, wooden sailboat). HQ found it only after Captain insisted. Future asset recommendations require checking existing catalogs first.

## Usage conservation and schedules
The current double-usage benefit ends **2027-01-03** per Captain. Prioritize Skippy's substantial construction efforts during this finite window, with carefully researched high-value orders and minimal redundant testing, interruption, and usage. Once Skippy's current weekly usage is exhausted, prefer Buffy for full installed-asset catalog; do not assign Riggs new work in that window unless Captain changes the plan.

## Environmental quality
Automated traversal or a report asserting success does not replace manual visual review. Inspect for water floating, walls/railings unsupported or obstructive, tree collisions, streaming pop-in, integrated paths, closed architecture, broken lighting, natural materials, empty travel and coherent design. Proactively identify corner-cut geometry before Captain must find it. First-party scenery and performance remain important, but world quality outranks arbitrary map size.

## Documentation and succession
Document reasoning-relevant decisions, exact verified paths, unfinished issues, open assignments and mistakes as permanent GitHub records. Every HQ successor must consult this SOP, tracker, Bible and asset index before directing developers. Never claim memory or a saved file substitutes for verifying source.