# Insert plan

The division of the fifteen boxes of height class 120 on levels L2 to L6.
Every dimension below comes from `design/rack.json` → `inserts`; every price
and product property cites `docs/sources.md`. Prices include 19 % VAT and
were read on 2026-12-01.

## System: NextGen Einsatzkästen x-100

aidB sells NextGen "Einsatzkästen" (insert boxes) 100 mm high in three
footprints, made for the Eurobox NextGen 400 × 300 × 120 ([aidB set 1+2][aidb-mixed],
[aidB set 1/2][aidb-half], [aidB set 1/4][aidb-quarter]):

| Insert   | Outer L × W × H    | Used here            | Status    |
| -------- | ------------------ | -------------------- | --------- |
| 3613-100 | 365 × 133 × 100 mm | 1 per box, left row  | VERIFIED  |
| 1813-100 | 182 × 133 × 100 mm | 2 per box, right row | VERIFIED  |
| 0906-100 | 91 × 67 × 100 mm   | not used             | SECONDARY |

They fit only the NextGen 400 × 300 × 120 box. Two rows of 133 mm give
266 mm across the 300 side; one 3613 or two 1813 give 365 or 364 mm along the
400 side. The block of 266 × 365 mm fills the inner top of 265 × 365 mm within
the box's ±5 mm tolerance (`DERIVED`).

**Height.** The 120 box has 115 mm inside; the 100 mm insert stays 15 mm below
the rim and leaves the 105 mm usable height of a stacked box free, so the box
above or the support angle does not touch it (`DERIVED`).

**Bought as sets.** Set 1+2 (EES43-05-100-04) holds 1 × 3613-100 and
2 × 1813-100 for 11.22 € (`VERIFIED` 2026-12-01). Six sets 1/2 and six sets
1/4 (EES43-01-100-04, EES43-02-100-04) hold the same 12 × 3613 and 24 × 1813
for twelve boxes at the same 134.64 €, but leave three boxes short and two
article numbers to split; one set per box is simpler.

## Layout

Top view, the handle ("Griff") on the short 300 sides, the front handle
facing the aisle. The two rows of `rack.json` lie side by side across the
300 side, the first on the left seen from the front; the cells of a row run
along the 400 side from the front.

```
                 back of the rack
          +---------------+---------------+
          |               |     1813      |
          |               |               |
          |     3613      +---------------+
          |               |     1813      |
          |               |               |
          +---------------+---------------+
                 front, Griff
```

| Layout | Set             | Inserts                     | Compartments | Price per box | Per compartment | Status   |
| ------ | --------------- | --------------------------- | ------------ | ------------- | --------------- | -------- |
| mixed  | EES43-05-100-04 | 1 × 3613-100 + 2 × 1813-100 | 3            | 11.22 €       | 3.74 €          | VERIFIED |

The price per box is read on aidB's page; the price per compartment is
`DERIVED`.

## Mix for the fifteen 120 boxes

Front view of levels L2 to L6 (`rack.json` → `inserts.boxes`): every 120 box
alike, the user's choice of 2026-12-01 (roadmap 0025).

```
           C1            C2            C3
      +-------------+-------------+-------------+
  L6  |  1+2        |  1+2        |  1+2        |
      +-------------+-------------+-------------+
  L5  |  1+2        |  1+2        |  1+2        |
      +-------------+-------------+-------------+
  L4  |  1+2        |  1+2        |  1+2        |
      +-------------+-------------+-------------+
  L3  |  1+2        |  1+2        |  1+2        |
      +-------------+-------------+-------------+
  L2  |  1+2        |  1+2        |  1+2        |
      +-------------+-------------+-------------+
```

| Layout | Boxes | Sets | Inserts                       | Compartments |
| ------ | ----- | ---- | ----------------------------- | ------------ |
| mixed  | 15    | 15   | 15 × 3613-100, 30 × 1813-100  | 45           |

The count matches the part `insert.set_mixed` (15). Total: 15 × 11.22 =
**168.30 € incl. 19 % VAT** (`DERIVED`), in the aidB order with the boxes,
which ships free (`docs/prices.md`).

The three 220 boxes on L1 have no inserts.

## Handles

The boxes have closed handles (C2G43-12, C2G43-22): a grip pocket 116 × 24 mm,
12 mm deep, 28 to 52 mm below the rim, in a tray 145 × 50 mm whose top is
15 mm below the rim. There is no opening, so the end walls of the inserts stand
behind a closed wall and the handle is gripped from outside. The pocket
geometry is read from the product photo and `UNVERIFIED` until a box is
measured (`docs/sources.md`).

## ColorClips

One ColorClip set (2 rings, R200-00-xx-SET) per box, on both handles, one
colour per pair of levels (`rack.json` → `color_clips`): neighbouring cool
hues, lighter towards the top, the user's choice of 2026-12-01. With the same
inserts in every 120 box, the colour marks the height band. The sRGB values
are the median ring colour in aidB's photos and drive the model
(`UNVERIFIED`).

| Level | Boxes           | Colour      | Article        | sRGB      | Part              | Packs |
| ----- | --------------- | ----------- | -------------- | --------- | ----------------- | ----- |
| L6    | 120, set 1+2    | light green | R200-00-13-SET | `#B7E686` | `clip.lightgreen` | 3     |
| L5    | 120, set 1+2    | light green | R200-00-13-SET | `#B7E686` | `clip.lightgreen` | 3     |
| L4    | 120, set 1+2    | turquoise   | R200-00-12-SET | `#00A8A8` | `clip.turquoise`  | 3     |
| L3    | 120, set 1+2    | turquoise   | R200-00-12-SET | `#00A8A8` | `clip.turquoise`  | 3     |
| L2    | 120, set 1+2    | blue        | R200-00-02-SET | `#055FE9` | `clip.blue`       | 3     |
| L1    | 220, no inserts | blue        | R200-00-02-SET | `#055FE9` | `clip.blue`       | 3     |

## What goes where

**Suggestion only.** Brick Architect's LEGO Storage Guide advises sorting by
category rather than by colour, starting with broad groups such as bricks,
plates and "other" and splitting a category once it grows; shallow containers
make a part easier to find, and every drawer keeps an "everything else"
compartment for parts of which there are only a few
([Brick Architect, chapter 2][ba], [chapter 4][ba-medium]). The guide estimates
about 250 pieces per litre ([chapter 4][ba-medium]); a 1813 holds roughly
2.4 l and a 3613 roughly 4.8 l (`UNVERIFIED`, from the outer size), so a few
hundred and about a thousand parts.

| Compartment       | Where       | Suggested contents                                        |
| ----------------- | ----------- | --------------------------------------------------------- |
| 3613 (365 × 133)  | every box   | the box's main category: bricks 1 × n and 2 × n, long     |
|                   |             | plates, Technic beams and axles                           |
| 1813 (182 × 133)  | front, each | small parts of the same group: tiles, 1 × 1 rounds,       |
|                   |             | cheese slopes, clips and bars, Technic pins               |
| 1813 (182 × 133)  | back, each  | a category that is still small; "everything else"         |

Large plates and baseplates go into the 220 boxes without inserts.

[aidb-mixed]: https://www.ab-in-die-box.de/b2cde/einsatzkaesten-set-1-2-kaesten-fuer-400x300x120.html
[aidb-half]: https://www.ab-in-die-box.de/b2cde/einsatzkaesten-set-1-2-unterteilung-fuer-400x300x120.html
[aidb-quarter]: https://www.ab-in-die-box.de/b2cde/einsatzkaesten-set-1-4-unterteilung-fuer-400x300x120.html
[ba]: https://brickarchitect.com/guide/bricks/organization/
[ba-medium]: https://brickarchitect.com/guide/bricks/medium/
