# Imaginarium - Eclipse Phase Generators: limitations and future improvements

This file covers what we ran into while writing the Eclipse Phase generators in
[Imaginarium](https://ianhorswill.github.io/DPGD/Imaginarium.html) (as of
December 2026): what the language can't do yet, how this repository works
around it, and which changes to Imaginarium would let the generators do more.

Each limitation was found by testing in the
[Imaginarium sandbox](https://ianhorswill.github.io/ImaginariumSandbox/).

## Already added at our request

| Feature | What it enabled |
| --- | --- |
| Probabilities on adjectives (`A threat is yellow (0.4), orange (0.3), ...`) | Rarity: common mooks, rare bosses; weighted server philosophies and briefing flaws |
| `using github/owner/repo/path` | Generators split into one file each and shared across files through GitHub |

## Limitations

### Structure and expressiveness

| # | Limitation | Where it hurts | Our workaround |
| --- | --- | --- | --- |
| 1 | **Fixed part counts.** A kind always has exactly the parts it declares. | Every arc has 4 sessions, every case 3 leads, every lead 3 clues, every Eye feed 3 posts. | Several kinds with different shapes (basic arc / hot opening / slow burn). |
| 2 | **Parts can't depend on the owner's adjectives.** `A routine op has a yellow threat` fails. | Anything where a property should pick the part (an op's danger level picking the threat's level). | Turn the property into a kind (`sweep`, `investigation`, `containment`, `last stand`). |
| 3 | **Parts only attach to the exact kind imagined.** `imagine 2 ops` gives ops with no targets, and a part declared as a parent kind gets no parts of its own. | Users have to know which specific kind to ask for. | Instructions in each file's header: imagine `sweeps`, not `ops`. |
| 4 | **Parts can't refer to each other or to their owner's parts.** A complication can't say "the target escapes"; an Eye post can't name the op's actual threat. | Coherence between generators: Eye posts, complications and cases are generated independently of the op's target. | None yet. Mapping tables (threat type → case kind) are in comments for the GM to apply by hand. |
| 5 | **No numbers beyond ranges.** No sums, totals, or arithmetic between values. | A server's total budget, a group's combined Threat pool, scaling rewards to danger. | Separate non-overlapping ranges per level. |
| 6 | **No dice or text templates.** | Stress Values (1d6−2, 1d10/1) and similar rules text. | An adjective (`unnerving`, `harrowing`) with the dice in a comment. |
| 7 | **No ordering or time.** | Session order in arcs, timing of complications. | Order is carried by part names (`first session` … `fourth session`) and adjectives (`early-stage`, `late-stage`). |
| 8 | **No "all different" rule for sibling parts.** | Two leads in one case can come out the same kind. | Each lead slot is declared as a specific kind. |

### Solver and parser quirks

| # | Limitation | Our workaround |
| --- | --- | --- |
| 9 | **A new word can't start with an existing word** (`TITAN-hunting` fails once `TITAN` exists). Collisions hit or designed around: TITAN-hunting, physical trail, digital haunting, psychic contagion, threat-misidentified, proxy-posted, cover-focused, proxy blackout, rival server, morph shortage, ruin-bearing, unknown-built, artifact recovery, colony survey, site map, toxic bloom, gear failure, world hazard, event deck, colony town, hot (vs hot opening), standard (vs standard loadout). | Rename (`anti-TITAN`, `forensic trail`, `mesh haunting`, `misidentified`, ...). |
| 10 | **Adjectives must come before the noun** in rules and tests. | Write `Running X servers are ...`. |
| 11 | **"A or B" rules about an adjective-plus-noun** (`Yellow threats are pack-sized or swarming`) can wrongly rule out valid combinations. | Write them as negatives (`Yellow threats are not solitary`). |
| 12 | **A part's option isn't always exclusive.** A part declared `late-stage` could also be `early-stage`, and an `orange threat` part could also be red where bands overlapped. | Explicit `X are not Y` rules between options, and number bands that don't overlap (red durability starts at 51). |
| 13 | **The property name `pool` breaks `imagine`**, and `threat pool` won't parse. | The Threat pool is called `reserve`. |
| 14 | **Zero-width ranges** (`between 40 and 40`) are unsolvable. | Use a narrow range (40–45). |
| 15 | **Big batches fail** with "maybe there's a contradiction?" when many number ranges are involved, though the rules are consistent. | Imagine at most 3 threats or 2 ops at a time. |
| 16 | **Wrong plural guesses** (e.g. "exhumen") silently create a second noun. | Declare plurals: `The plural of exhuman is exhumans.` |
| 17 | **Adjectives that are always implied don't print** unless declared with `can be`. | Declare them with `can be` when they should show. |

### Loading files

| # | Limitation | Our workaround |
| --- | --- | --- |
| 18 | **Loading the same file twice crashes** (`AddingDuplicateWithKey`). | Shared generators live in `shared/` and are loaded only by `shared/main.gen`. Each campaign splits into `campaign.gen` (its own generators, no shared files) and `main.gen` (shared + campaign.gen), so the root `main.gen` can load shared once plus every campaign.gen. Campaign files never load shared files, so they can't be loaded on their own without `shared` first. |
| 19 | **A bare repo path isn't accepted** (`using github/owner/repo` errors: a path is required). | The root loader is `.../main.gen`. |
| 20 | **GitHub caches raw files for about 5 minutes**, so a push isn't visible right away. (GitHub behavior, not Imaginarium.) | Wait before retesting. |

## Future improvements to Imaginarium

Ordered by how much each would expand what these generators can do.

1. **Load-once `using`.** Skip a file that's already loaded instead of
   crashing. Today shared generators only work through the loader split in
   #18. Load-once `using` would remove that split and let each generator
   load what it needs, so any single file could be loaded on its own. *(Fixes 18.)*
2. **References between parts** (e.g. `its target's level`, `the op's
   region`). Would let Eye posts, complications and cases describe the op's
   actual threat instead of being generated separately. *(Fixes 4.)*
3. **Variable part counts / include with cardinality** (e.g. "has 2 to 4
   sessions", "has between 1 and 3 complications"). Would replace the fixed
   arc and case shapes. *(Fixes 1.)*
4. **Numeric constraints and sums**, possibly solved after the SAT step (as Ian
   suggested), e.g. "the total cost of its gear is at most its budget". *(Fixes 5.)*
5. **Parts conditioned on the owner's adjectives**, e.g. `A routine op has a
   yellow threat`. Would remove the need to turn every such property into a
   kind. *(Fixes 2, and partly 3.)*
6. **Exclusive part options and correct "A or B" rules.** Make a part's
   declared option exclusive with its siblings automatically. *(Fixes 11, 12.)*
7. **Distinct siblings**: a way to say a thing's parts are all different
   kinds. *(Fixes 8.)*
8. **Better contradiction messages** that name the rules in conflict, and a
   solver that handles larger batches with many ranges. *(Fixes 15.)*
9. **Text templates or dice output**, so values like Stress Values can print as
   rules text (`SV 1d6−2`). *(Fixes 6.)*
10. **Parser fixes**: allow words that start with an existing word, reserved
    names (`pool`), zero-width ranges, and a bare `github/owner/repo` defaulting
    to `/main.gen`. *(Fixes 9, 13, 14, 19.)*
