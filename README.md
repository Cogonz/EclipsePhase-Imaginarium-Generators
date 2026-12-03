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

or, for every campaign in this repository:
```angular2html
using github/Cogonz/EclipsePhase-Imaginarium-Generators/main.gen
```

Ensure that you are loading only one of these, as loading a file twice can crash Imaginarium.

then type a command and press Enter, examples of commands below:

| Command | What you get |
| --- | --- |
| `imagine a containment` | An op with its target threat, story arc, Eye feed and complications |
| `imagine 2 sweeps` / `investigations` / `containments`, `imagine a last stand` | Ops by danger level (yellow / orange / red / ultraviolet threat) |
| `imagine 3 servers` | Firewall servers with their proxy rosters |
| `imagine a psi contagion` | An investigation (three leads, three clues each) |
| `test` | Runs every generator's tests |
 
Ensure that you are only imagining at most 2 ops or 3 threats at a time; as larger batches can fail with the 
"maybe there's a contradiction?" even though rules are appearing consistent.

## Repository Layout

`main.gen` at the top loads every campaign. Each campaign has its own folder. Its `main.gen` loads every generator in that
campaign exactly once, and each generator lives in its own subfolder.

```
main.gen           <- everything: using github/Cogonz/EclipsePhase-Imaginarium-Generators/main.gen
firewall/
  main.gen         <- load this: using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall
  servers/         A1  Firewall servers: region, philosophy, focus, operation, ally, enemy
  proxies/         A2  Router, vector, register and specialist for each server   (loads servers)
  x-threat/        A4  Threats: type, level, stats, group size, armor, Stress Value, Firewall's knowledge
  ops/             A3  Op briefings by danger level, with a flawed briefing        (loads x-threat)
  arcs/            A6  A four-session story arc for every op                       (loads ops)
  eye/             A7  Three Eye posts per op: one accurate, one red herring, one either
  complications/   A8  Complications and loyalty tests scaled to the op
  cases/           A5  Investigations: three leads, three clues each
```

You can also load a single generator, e.g.
`using github/Cogonz/EclipsePhase-Imaginarium-Generators/firewall/servers`.
`eye` and `complications` add to ops without loading it (loading a file twice
crashes Imaginarium), so load them through `firewall`.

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




