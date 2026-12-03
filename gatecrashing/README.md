# Gatecrashing campaign generators (B1–B8)

Generators for the *Eclipse Phase* 2e **Gatecrashing** campaign. The players
are a gatecrashing team sent through the Pandora gates to explore unknown
worlds. Teams are kitted out by a finance department, race a check-in
deadline, and may not get home.

**Status:** all eight generators (B1–B8) are done.

## Loading

```
using github/Cogonz/EclipsePhase-Imaginarium-Generators/gatecrashing
```

`main.gen` loads the shared generators (`../shared`) and then `campaign.gen`.
`campaign.gen` loads the Gatecrashing generators listed below, without the
shared ones. The repository's root `main.gen` uses `campaign.gen` too, so the
shared generators are only ever loaded once.

## What to type

| Command | What you get |
| --- | --- |
| `imagine a first-in mission` | A contract: sponsor, length, check-in schedule, issued loadout, a route map of zones from the gate to the objective, and a deck of timed trouble. Also `mapping run`, `relic recovery`, `resource claim`, `habitability survey`. |
| `imagine a full deck` | A timed deck of trouble: hazards, creature attacks, infection, equipment failures, team friction, and at least one gate event. Also `brief deck`, `long deck`. |
| `imagine a mid-range map` | A route map on its own (also `short-range`, `long-range`) |
| `imagine a gate link` | A gate connection: where it's dialed from, opening size, quirks, stability, how far the library entry can be trusted, and the destination world |
| `imagine 3 worlds` | Exoplanets with star, gravity, air, water, temperature, tidal lock, habitability and gate placement |
| `imagine a gas giant`, `imagine a garden world` | A world of a given kind or with a given property |
| `imagine a marine web` | A food web: producer, grazer, predator and apex predator, each creature with a full threat stat block. Also `land web`, `sky web`, `sub-ice web`, `twilight web`. One at a time. |
| `imagine a layered dig` | A ruin site: strata stacked older under newer, each holding an artifact. Also `lone ruin`, `shallow dig`, `deep dig`, `false ruin`. |
| `imagine 3 artifacts` | Artifacts on their own: what each seems to be, what it really is, danger and value |
| `imagine a frontier town` | A colony with population, faction, gate access policy, quarantine and attitude to the team's sponsor. Also `survey camp`, `field station`, `nexus hub`. |
| `test` | Runs every Gatecrashing and shared test |

## Contents

| Folder | ID | What it makes | Loads |
| --- | --- | --- | --- |
| `worlds/` | B2 | **Worlds.** Kind (rocky world, super-earth, ocean world, ice world, desert world, gas giant, ice giant). The star's class (F, G, K or M) and subclass, and the planet count. Gravity, as a band and a percentage of Earth's. Atmosphere, surface water, temperature, whether it's tidally locked, and how usable it is (hostile, marginal, habitable or garden). The rules keep these consistent: an ocean world isn't airless, an ice world isn't temperate, a garden world is breathable and temperate. | — |
| `gates/` | B1 | **Gate links.** The source gate (Pandora, Martian, Vulcanoid, Fissure, Discord or an extrasolar nexus). Opening size, and whether vehicles fit. Connection quirks (busy signal, timed, remote lockout). Whether the address is stable or drifting. Whether the library entry is correct, mislabeled or only partly decoded. A destination world, whose gate placement (surface, orbit, cloud tops, undersea, underground, floating biomass) fits that world. | `worlds` |
| `life/` | B3 | **Xenoecology.** Gives each world a life type that fits its environment: lifeless, microbial, or sea-, land-, sky-, ice- or twilight-teeming. Sea life needs liquid water, sky life needs thick air, under-ice life needs a frozen surface, and twilight life needs a tidally locked world. Then **food webs** for each life type: a producer (plankton bloom, kelp forest, vent bed, planimal herd, gasbag grove, ...) and a chain of grazer → predator → apex. The creatures are shared threats of kind xenofauna with a body plan (swimmer, walker, burrower, flyer, floater), so they get level, numbers, armor, Stress Value and stats. | adds to worlds and shared threats |
| `ruins/` | B4 | **Alien ruins and artifacts.** A ruin is a lone ruin, a shallow, layered or deep dig, or a false ruin (a natural formation that only looks built). Each dig stacks its strata older under newer: recent, old, ancient, primordial. Each stratum has a builder (Iktomi or a mystery), a setting (buried, cave-cut, surface-built, submerged) and a condition, and holds an **artifact**. An artifact has what it *seems* to be and what it *truly* is: honest artifacts match, deceptive ones don't. It also has a danger (harmless, risky, lethal) and the book's appraisal (detritus, research-grade, weapon-grade). High-value finds are rare. Also flags worlds as `relic-bearing`. | adds to worlds |
| `colonies/` | B8 | **Colonies and outposts.** Gives each world a settlement level that fits its gate count and habitability: unsettled, or camp-, station-, town- or hub-settled. Hubs need a multi-gated world; hostile worlds get no towns; garden worlds are never left unsettled. Then **colonies** of each level (survey camp, field station, frontier town, nexus hub) with a population band, a controlling faction (Gatekeeper, Argonauts, Guild, hypercorp, Consortium, anarchist), a gate access policy (strict, permissive like the Guild at Portal, or contested), a quarantine setup, whether it monitors hypercorp staff, and its attitude to the team's sponsor. | adds to worlds; needs `gates` |
| `maps/` | B6 | **Exploration site maps.** A chain of zones from the gate out: the gate clearing (the only known-safe zone), a near zone, a far zone on longer maps, and the objective zone. Each zone has a travel time from the previous one (minutes, hours or days out), a hazard (uncertain, hazardous, deadly), terrain, and possible points of interest (relics, resources, shelter). Short-, mid- and long-range maps differ in how far out the zones are. | — |
| `missions/` | B5 | **First-in missions and contracts.** The objective is the mission kind: first-in mission, mapping run, relic recovery, resource claim, habitability survey. Each has a sponsor (hypercorp, Gatekeeper, Argonauts, Guild, crowdfunded), a length (an hour to open-ended), a check-in schedule that fits the length, a route map whose range fits the length, and a shared loadout (first-in teams get the least). First-in missions are always sol-safe: they carry nothing that could reveal where Sol is. | needs `maps`, shared loadouts |
| `events/` | B7 | **Hazards and gate events.** Events are gate events (shutdown, address drift, transit severance, busy-line delay), environmental hazards (storm front, ground collapse, spore bloom, radiation spike), creature attacks, infection exposure, equipment failure and team friction. Each has a severity (minor, major, lethal), a timing on the mission clock (early-, mid-, late-stage), and whether it can follow the team back through the gate. It follows the book's gate rules: a transit severance is never minor (DV 6d10), and gas, beams and blasts can't cross. **Decks** (brief, full, long) order the events and guarantee at least one gate event and at most one lethal event. Each mission kind gets a deck that fits its length. | adds to missions |

## Design notes

- **Gate placement is a property of the world, not the link.** A rule can only
  compare properties of the same thing, so "no undersea gate on a dry world"
  has to be a rule about worlds. `gates` adds the placement adjectives to
  `world`.
- **The star is described on the world.** Parts can't refer to each other, so
  a separate star couldn't constrain the world (an F star can't make its world
  tidally locked). The world carries `F-star` … `M-star` plus a `star subclass`
  number: `G-star, star subclass: 2` means a G2 star.
- **Truth vs. library entry.** The destination world is the truth.
  `mislabeled` and `partially-decoded` say how the gate library's entry differs
  from it. Drifting links are never correctly indexed.
- **Names avoid collisions** with Firewall and shared words: `warm`, not `hot`
  (`hot opening` is a Firewall arc); `medium-width`, not `standard`
  (`standard loadout` is shared).
- **Matching a food web to a world is done by hand.** A part can't depend on
  its owner's adjectives, so a world can't grow its own web. The world says
  `sea-teeming`; you imagine a `marine web`. The table is in `life/main.gen`.
- **Food webs have no dead ends by construction.** Each web is a fixed chain
  (producer → grazer → predator → apex), so every creature eats the level
  below it. Sub-ice webs have no apex predator, because there's too little
  energy without sunlight.
- **Matching a colony to a world is done by hand**, like food webs: the world
  says `town-settled`; you imagine a `frontier town`. Colonies on exoplanets
  are their own noun rather than shared sites, because shared sites carry
  Solar-system rules (sunward/rimward) that don't apply beyond a gate. They
  use the same faction words.
- **Missions are doable by construction.** Imaginarium can't add up travel
  times or check reachability, so feasibility is built into the structure:
  each map is a fixed chain from the gate to the objective (always reachable,
  same way back), each mission kind gets a map range that fits its length (a
  first-in mission's objective is minutes from the gate; a habitability
  survey's is days out), and the check-in schedule fits the length (an
  hour-long mission checks in hourly, a month-long one never does).
- **Decks cap lethality and guarantee gate tension by structure.** Each deck
  fixes its earlier events as minor or major and leaves only the last one
  open, so at most one event per deck can be lethal, and every deck has a
  gate event part. For a creature attack, pick a food web or matchup by hand.
- **Layer order comes from the dig kind.** Imaginarium has no time or
  ordering, so each dig kind fixes the ages of its strata (a deep dig is
  always old over ancient over primordial), and the part names (top, middle,
  bottom) carry the order.
- **Seems vs truly.** An artifact's apparent and true functions are separate
  properties. `honest-looking` forces them to match and `deceptive` forces
  them to differ, so the GM always knows the truth while the players only see
  the `seems-` part.
- Weights like `garden (0.05)` set how likely each option is, but other rules
  can push results away from them, so small batches won't match the
  percentages exactly.

See [LIMITATIONS.md](../LIMITATIONS.md) for the full list of Imaginarium limits.
