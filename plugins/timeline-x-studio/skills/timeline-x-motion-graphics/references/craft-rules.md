# Craft rules: flashing, colour shares, contrast, hierarchy and loops

Hard numbers that hold for every Motion Graphic whatever its style pack or
Project design style. The style decides the palette, fonts and personality;
these rules decide how much of each, how fast and how bright. Several of them
are measured by `review_motion_graphic` (codes in brackets); the rest are
yours to check on the contact sheet.

## Flashing (photosensitivity)

The one rule with a legal floor (WCAG 2.3.1, Level A):

- No more than three flashes in any one second. A flash is a pair of opposing
  brightness changes over a large area (roughly a quarter of the frame or
  more): white to black and back, a full-frame colour pop, a strobe.
- Saturated red flashes are worse than white ones: never alternate a large red
  area at all.
- Stamp slams, beat hits and impact frames stay one-shot: one flash capped at
  half strength, then hold. A run of hits on a fast beat alternates position
  or scale, not full-frame brightness.
- When the user asks for a strobe, keep it under three per second or limit it
  to a small area, and say so in the delivery note.

Check a suspect stretch with `trail` over one second: more than six large
brightness reversals among 30 frames is too many.

## Colour shares

Plan the shares before writing a colour:

| Layer | Share of the frame | Holds |
|---|---|---|
| Neutrals | 70–90% | ground, surfaces, body text, rules |
| Accent (one) | 5–10% | the figure, word or mark that matters most |
| Signal | 0–5% | up/down, right/wrong, only when the content has it |
| Effect | under 1% | glow, gradient, grain; needs a reason |

- One accent. A second accent colour is a palette change, not a flourish; take
  it from the Project design style palette when it has one (off_palette_color).
- At most two accent uses visible at once: typically the key figure and one
  underline or chip. Everything else is a neutral.
- Name colours by job in props (`accent`, `surface`), never by hue (`blue`), so
  a restyle can swap them.
- No pure `#000000` ground with pure `#FFFFFF` text on large areas: it vibrates
  on phones. Use near-black (`#0F0F0F`–`#141414`) and off-white
  (`#F0F0F0`–`#FAFAFA`).
- A gradient separates two zones or lights an object; a two-stop
  purple-to-blue "trust" gradient on a ground is a tell (trust_gradient).

## Contrast

Gates, not goals, measured on the rendered pixels behind the text
(low_contrast):

| Text | Minimum |
|---|---|
| Body and captions | 4.5:1 |
| Display, 48 px and up at 1080 tall | 3:1 |
| Chart marks, icons and rules against their neighbours | 3:1 |

When the brand accent is too light for text on the ground, darken it for text
and keep the bright version for fills. Over footage, fix contrast with a scrim
or a solid plate before reaching for a stroke or a shadow.

## Hierarchy

Every settled frame satisfies three things:

1. **One entry point.** One element wins: not two, not three. If the title,
   the figure and the logo all compete, nothing leads.
2. **Contrast between levels.** Neighbouring levels differ clearly, on at least
   two of scale, weight, space, tracking and alignment working the same way for
   the winner. Two sizes 10% apart read as a mistake, not a hierarchy.
3. **Recoverable order.** A viewer who reads once still knows what is
   important, what supports it and what is incidental. A deliberately quiet
   title is fine while this holds.

Motion follows the same order: the entry point arrives first or arrives
biggest; supporting lines follow it, never upstage it.

## Durations on video

Interface timings (150 ms feedback) are too fast for video read at a glance.
At 30 fps:

| Move | Duration |
|---|---|
| A word or chip popping in | 6–10 f (0.2–0.33 s) |
| A line or card entering | 10–18 f (0.33–0.6 s) |
| A panel, chart or camera move between ideas | 18–30 f (0.6–1 s) |
| A full scene transition | 12–24 f |
| A hold to read N words | at least 0.3 s per word plus 1 s (text_too_brief) |

- Exits run about two thirds of their entrance.
- Phones get the shorter end: travel is shorter.
- Move on an axis (position, scale, rotation) with a spring or an ease-out;
  fade opacity and colour with a curve.

## Loops and ambient motion

- Ambient motion (drifting grain, a slow parallax, a breathing glow) stays
  small and slow: it should never be the entry point.
- A celebration (confetti, sparkle, burst) fires once and clears; it does not
  loop under the next line.
- A looping graphic placed under speech for more than a few seconds needs a
  reason; prefer a settle and hold.
- Motion is never the only signal: a change of state also changes colour,
  position or a label, so a still frame or a thumbnail still says it.
