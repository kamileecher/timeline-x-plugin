# Right-to-left text: Arabic, Hebrew, Persian and Urdu in a Motion Graphic

Read this when any copy in a graphic is in a right-to-left script, alone or
mixed with Latin words and numbers. Captions already set their direction from
their language; a Motion Graphic does not, so the source has to say it.

## Direction and language

- Put direction and language on the container that holds the RTL copy, not on
  each word: style direction rtl and the lang attribute (ar, he, fa, ur). The
  language picks the right letter forms and line breaking; direction alone is
  not enough.
- A Latin block inside an RTL card (a product name, a URL, a code) gets its own
  container with direction ltr and its language.
- Lay out with start and end, not left and right: textAlign start,
  paddingInlineStart, insetInlineEnd, justifyContent flex-start. The same
  graphic then works for both directions, and a prop can switch it.
- Do not mirror a whole graphic with scaleX(-1): the review reports it as
  mirrored_text.

## Mixed lines: numbers, Latin words, prices

- Keep a number, a price, a date, a phone number or a Latin name in its own
  span with direction ltr, so its digits and signs stay in order inside the
  RTL line (unicodeBidi isolate on that span does the same for unknown text).
- Numerals follow the locale, not the direction: Western digits (123) or
  Arabic-Indic (١٢٣) are a style choice; use one kind throughout a graphic and
  format counters with toLocaleString of the same locale.
- Currency signs and percentages sit where the locale puts them; check one
  real example from the user's material instead of guessing.

## Letters and type

- Never split Arabic, Persian or Urdu by character: the letters join, and a
  per-letter reveal breaks the joins into isolated forms. Reveal by word or
  line (SplitText by word or line), or with a mask wipe that runs from the
  right. Hebrew does not join, but a per-letter reveal still reads oddly; use
  word.
- No letter spacing on Arabic runs (it breaks the joins) and no italic or
  synthetic slant on Arabic or Hebrew: neither script has an italic. Emphasise
  with weight, size or colour.
- Give Arabic text more line height than Latin (about 1.5–1.75 for body) so
  the dots and vowel marks above and below are not clipped (clipped_text).
- Arabic reads larger than Latin at the same size: set it about one step
  smaller in a bilingual card so the two lines look equal.
- Uppercase does not exist in these scripts; caps rules (caps_no_tracking) do
  not apply to them.

## Fonts

- Find a family with search_fonts and script arabic (also for Persian and
  Urdu) or hebrew; tone words work as for Latin. Install it with add_font and
  the same script: it brings the alphabet, plus the family's Latin letters when
  it has them, so a Latin word or a number in the line keeps the same face.
- Name the family first in fontFamily for the RTL copy. The review then checks
  it like any library font and reports a missing letter as missing_glyph.
- Keep a Latin display face for Latin titles if the RTL family has no Turkish
  letters; add_font with no script installs a family's Latin and Turkish set.
- Without an installed RTL family, system-ui draws the copy with the system
  faces, which the review does not check: install a family before delivery.

## Motion

- Reading order starts on the right: lines and words enter from the right, a
  progress line grows leftwards, a list builds from the right column.
- Inside a direction rtl container the first word already sits on the right,
  so SplitText's default order (from start) runs right to left; from end would
  reverse it. Hand-placed absolute positions do not follow direction: compute
  them from the right edge.
- Do not mirror what is not about reading: charts keep their x axis growing to
  the right, clocks and refresh circles turn clockwise, media scrubbers run
  left to right, logos and photos are never flipped.
- Arrows that mean next or back point the reading way: next points left.

## Review

- Look at the sheet for each RTL card: the first word sits at the right edge,
  digits read in order, no letter stands detached.
- Never test with Latin placeholder text standing in for Arabic: word lengths
  and heights differ. Use the real copy or a real sentence in the script.
