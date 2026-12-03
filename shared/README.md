# Shared generators (S1–S4)

Generators that more than one campaign uses: both Firewall and Gatecrashing
use them. Building them once keeps the two campaigns from ending
up with two different copies of the same rules.

## Loading

```
using github/Cogonz/EclipsePhase-Imaginarium-Generators/shared
```

`main.gen` here loads all four generators. Each campaign's `main.gen` and the
repository's root `main.gen` load this folder once. Campaign generators never
load shared files themselves, because loading a file twice crashes Imaginarium.
So don't load `shared` together with `firewall` or the root `main.gen`: they
already include it.

## Contents

| Folder | ID | What it makes | Try |
| --- | --- | --- | --- |
| `x-threat/` | S1 | **Threats.** Type (AI, alien, exhuman, exsurgent, neogenetic, tech, TITAN, transhuman, xenofauna) and level (yellow, orange, red, ultraviolet). Also digital or physical, niche, group size, armor, Stress Value, how much Firewall knows about it, and skill, durability and Threat pool (`reserve`) within each level's band. | `imagine 3 threats` |
| `sites/` | S2 | **Places.** Cluster, cylinder, torus and asteroid habitats, tin cans, moon and surface colonies, aerostats and gate outposts. Each has a region (sunward or rimward), a controlling faction, a size, mesh coverage and a security level. | `imagine 3 sites`, `imagine a gate outpost` |
| `loadouts/` | S3 | **Morphs and gear.** 13 morphs (biological, pod-grown, robotic, digital) and 7 gear kits, each with a price tier. Morphs are also marked vacuum-ready or combat-built. They're grouped into `shoestring`, `standard` and `lavish` loadouts. | `imagine a standard loadout`, `imagine 4 morphs` |
| `encounters/` | S4 | **Encounter balancing.** A `matchup` pairs a threat with adjustments for a team of 2 to 6 players. The skill shift runs from eased (−20) through as-written to brutal (+20), and numbers can be thinned, kept at full strength or reinforced. | `imagine a trio matchup` |

Load order matters: `encounters` uses threats, so it comes after `x-threat`.

## Who uses what

| Shared | Firewall | Gatecrashing (planned) |
| --- | --- | --- |
| S1 threats | A3 op targets, A4 | B3 food-web creatures, B7 creature-attack events (pick a web) |
| S2 sites | A3 op venue | (B8 colonies use the same faction words, but are their own noun) |
| S3 loadouts | A3 issued gear | B5 issued gear per mission kind |
| S4 encounters | any op encounter | B3 creatures, B7 creature attacks |

## Design notes

- **No arithmetic.** A budget can't be a sum of item costs, so every morph and
  kit has a price tier and each loadout only takes items from its tier. The
  tiers are our grouping of the core book's costs, not exact Morph Point values.
- **Fit to the mission is left to the campaign.** A campaign can ask for a
  specific kind of morph, e.g. `A first-in mission has a vacuum-ready morph called its morph.`
- **Names avoid collisions.** A new word can't start with an existing one, so
  some names are roundabout: `site`, not `habitat` (`habitat-based` is a threat
  niche); `matchup`, not `encounter` (`encounter count` is in Firewall's arcs);
  `robotic`, not `synthetic` (`synth` is a morph).
- **Batch limits.** Imagine at most 3 threats or matchups at a time. Bigger
  batches can fail with "maybe there's a contradiction?".

See [LIMITATIONS.md](../LIMITATIONS.md) for the full list of Imaginarium limits.
