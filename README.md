# Eclipse Phase Imaginarium Generators
Content Generators for _Eclipse Phase 2nd Edition_ written for and using, Professor Ian Horswill's [Imaginarium](https://ianhorswill.github.io/DPGD/Imaginarium.html).

Written for the Firewall and Gatecrashing Campaign

# Quick Start
Open the [Imaginarium Sandbox](https://ianhorswill.github.io/ImaginariumSandbox/), and enter in one of the following **programs**:

for the **Firewall** Campaign
```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall
```

for the **Gatecrashing** Campaign:
```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/gatecrashing
```

for the **shared** generators only (threats, sites, loadouts, encounter balancing):
```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/shared
```

or, for every campaign in this repository:
```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/main.gen
```

Ensure that you are loading only one of these, as loading a file twice can crash Imaginarium.

then type a command and press Enter, examples of commands below:

| Command | What you get |
| --- | --- |
| `imagine a containment` | An op with its target threat, site, issued loadout, story arc, Eye feed and complications |
| `imagine 2 sweeps` / `investigations` / `containments`, `imagine a last stand` | Ops by danger level (yellow / orange / red / ultraviolet threat) |
| `imagine 3 servers` | Firewall servers with their proxy rosters |
| `imagine a psi contagion` | An investigation (three leads, three clues each) |
| `imagine 3 threats` | Threats with level, stats, armor and Stress Value |
| `imagine 3 sites` | Habitats, colonies and gate outposts with faction, size, mesh and security |
| `imagine a standard loadout` | A morph and gear within a budget (`shoestring` / `standard` / `lavish`) |
| `imagine a trio matchup` | A threat adjusted for a team of 3 (`duo` through `sextet`) |
| `imagine a gate link` | Gatecrashing: a gate connection and the world on the far side |
| `imagine 3 worlds` | Gatecrashing: exoplanets with star, gravity, air, water, temperature, habitability and life |
| `imagine a marine web` | Gatecrashing: a food web of alien creatures (also `land`, `sky`, `sub-ice`, `twilight` web) |
| `imagine a layered dig` | Gatecrashing: alien ruins with layered strata and artifacts |
| `imagine a first-in mission` | Gatecrashing: a contract with sponsor, length, check-ins, gear and route map (also `mapping run`, `relic recovery`, `resource claim`, `habitability survey`) |
| `imagine a full deck` | Gatecrashing: timed trouble with at least one gate event (also `brief deck`, `long deck`) |
| `imagine a frontier town` | Gatecrashing: a colony with faction, gate policy and quarantine (also `survey camp`, `field station`, `nexus hub`) |
| `test` | Runs every generator's tests |
 
Ensure that you are only imagining at most 2 ops or 3 threats at a time; as larger batches can fail with the 
"maybe there's a contradiction?" even though rules are appearing consistent.

## Repository Layout

Generators used by more than one campaign live in `shared/`. Loading a file
twice crashes Imaginarium, so shared files are loaded in exactly one place:

- `shared/main.gen` loads the four shared generators.
- Each campaign's `campaign.gen` loads that campaign's own generators, **without** `shared/`.
- Each campaign's `main.gen` = `shared` + its `campaign.gen`.
- The root `main.gen` = `shared` + every campaign's `campaign.gen`.

Campaign generators never `using` a shared file themselves.

Each folder has its own README describing its generators: [shared/](shared/README.md), [firewall/](firewall/README.md), [gatecrashing/](gatecrashing/README.md).

```
main.gen           <- everything: using github/Cogonz/EclipsePhase-Imaginarium-Generators/main.gen
shared/
  main.gen         <- using github/Cogonz/EclipsePhase-Imaginarium-Generators/shared
  x-threat/        S1  Threats: type, level, stats, group size, armor, Stress Value, what's known
  sites/           S2  Habitats, colonies and gate outposts: region, faction, size, mesh, security
  loadouts/        S3  Morphs and gear kits by price tier; shoestring / standard / lavish loadouts
  encounters/      S4  Matchups: a threat adjusted for teams of 2-6 PCs     (needs x-threat)
firewall/
  main.gen         <- load this: using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall
  campaign.gen     the Firewall generators without shared/ (used by the two loaders above)
  servers/         A1  Firewall servers: region, philosophy, focus, operation, ally, enemy
  proxies/         A2  Router, vector, register and specialist for each server   (loads servers)
  ops/             A3  Op briefings: target threat, site, issued loadout, flawed briefing
  arcs/            A6  A four-session story arc for every op                       (loads ops)
  eye/             A7  Three Eye posts per op: one accurate, one red herring, one either
  complications/   A8  Complications and loyalty tests scaled to the op
  cases/           A5  Investigations: three leads, three clues each
gatecrashing/
  main.gen         <- load this: using github/Cogonz/EclipsePhase-Imaginarium-Generators/gatecrashing
  campaign.gen     the Gatecrashing generators without shared/
  worlds/          B2  Exoplanets: star, gravity, atmosphere, water, temperature, tidal lock, habitability
  gates/           B1  Gate links: source gate, opening, quirks, stability, library entry, destination world  (loads worlds)
  life/            B3  Life type for each world; food webs of producer, grazer, predator, apex (xenofauna)
  ruins/           B4  Ruin sites with strata stacked older under newer; artifacts that seem one thing and are another
  colonies/        B8  Settlement level for each world; colonies with population, faction, gate policy, quarantine
  maps/            B6  Route maps: a chain of zones from the gate to the objective, with travel time, hazard, terrain
  missions/        B5  Contracts: sponsor, length, check-ins, issued loadout, route map that fits the length  (needs maps)
  events/          B7  Timed decks of hazards and gate events; every mission gets one
```

To try a single generator, load `shared` first and then that generator, e.g.

```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/shared
using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall/ops
```

`servers`, `proxies` and `cases` don't need `shared`. `eye` and `complications`
add to ops without loading it, so load them through `firewall`.

## Limitations and future improvements

Imaginarium can't yet express everything the campaigns need: parts have fixed
counts, parts can't refer to each other, there's no arithmetic, and loading a
file twice crashes. See [LIMITATIONS.md](LIMITATIONS.md) for the full list,
how each generator works around it, and the Imaginarium changes that would
expand what these generators can do.

Quick rules when writing new generators:

- A new word can't start with an existing word (`TITAN-hunting` fails once `TITAN` exists).
- Adjectives come before the noun in rules and tests (`Running X servers are ...`).
- Write "A or B" rules about an adjective-plus-noun as negatives (`Yellow threats are not armored`).
- When a part picks one option from a list, add explicit "not" rules between the options.
- Number ranges for different levels must not overlap.
- Never load a file twice.




