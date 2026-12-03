# Firewall campaign generators (A1–A8)

Generators for the *Eclipse Phase* 2e **Firewall** campaign. The players are
sentinels in Firewall, a secret network fighting existential threats. A server
runs ops through its proxies. Each op has a threat to deal with, a place, a
cover, gear, a briefing that may be wrong, and things that go wrong along the way.

## Loading

```
using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall
```

`main.gen` loads the shared generators (`../shared`) and then `campaign.gen`.
`campaign.gen` loads the Firewall generators listed below, without the shared
ones. The repository's root `main.gen` uses `campaign.gen` too, so the shared
generators are only ever loaded once.

## What to type

| Command | What you get |
| --- | --- |
| `imagine a sweep` | Routine op against a yellow threat |
| `imagine an investigation` | Urgent op against an orange threat |
| `imagine a containment` | Critical op against a red threat |
| `imagine a last stand` | Extinction-level op against an ultraviolet threat |
| `imagine 3 servers` | Firewall servers with their proxy rosters |
| `imagine a psi contagion` | An investigation: three leads, three clues each |
| `test` | Runs every Firewall and shared test |

Each op comes with its target threat, venue, issued loadout, cover story,
briefing flaw, story arc, Eye feed and complications. Imagine a specific kind
(`sweep`), not `op`, because parts only attach to the kind that declares them.
Imagine at most 2 ops at a time.

## Contents

| Folder | ID | What it makes | Loads |
| --- | --- | --- | --- |
| `servers/` | A1 | **Firewall servers.** Region, philosophy (pragmatist, conservative, and so on), focus, whether it's divided or psi-staffed, the operation it's running, an ally and an enemy. | — |
| `proxies/` | A2 | **Proxy rosters.** Every server gets a router, a vector, a register and one specialist (scanner, crow, filter or eraser). Each proxy has a priority, a stance toward sentinels and a background. | `servers` |
| `ops/` | A3 | **Op briefings.** The op's kind sets the threat level and the loadout budget. Also a venue (a shared site), how much support the team gets, how local authorities react, a cover story, and how the briefing is wrong (misidentified, level underestimated, outdated, missing a player). | — (needs `shared`) |
| `arcs/` | A6 | **Story arcs.** Four sessions per op, each with tension, whether it reveals or conceals the threat, what the antagonist is doing, and an encounter count. Sweeps and containments get a basic arc, investigations a slow burn, and last stands a hot opening. | `ops` |
| `eye/` | A7 | **Eye feed.** Three posts from Firewall's internal network for each op: one accurate, one misleading, and one either way. Each post has a kind, a topic, a poster and a reputation. | adds to ops |
| `complications/` | A8 | **Complications.** Mid-op problems scaled to the op, such as a sleeve shortage, an intel leak, an Ozma mole or a blown cover. Each is minor or major, has a timing, and may cut support or be a staged loyalty test. | adds to ops |
| `cases/` | A5 | **Investigations.** Four case kinds, each with three leads and three clues per lead. A lead's first clue is always obvious, so no case can dead-end. | — |

A4 (threats) lives in [`../shared/x-threat`](../shared/x-threat), because Gatecrashing uses it too.

## Loading a single generator

Load `shared` first if the generator needs it:

```
using github/Cogonz/EclipsePhase-Imaginarium-Generators/shared
using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall/arcs
```

- `servers`, `proxies` and `cases` work on their own.
- `ops` and `arcs` need `shared`.
- `eye` and `complications` add to ops without loading it, so load them
  through `firewall`.

## Matching a case to an op

Imaginarium can't link one generated thing to another (see LIMITATIONS #4), so
pick the case kind by hand from the op's target. The table is in
`cases/main.gen`.

See [LIMITATIONS.md](../LIMITATIONS.md) for the full list of Imaginarium limits.
