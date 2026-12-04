---
name: timeline-x-talking-head
description: "Edit speech-led videos in Timeline X Studio: remove retakes and verbal clutter, tighten pauses, preserve natural delivery, add purposeful B-roll and captions, and verify the finished cut."
---

# Timeline X Studio Talking-Head Editing

Use this workflow for single-speaker videos, interviews, podcasts, lessons,
product demos, and any edit whose structure is led by speech.

## Read the reference that matches the edit

- Read [speech selection](references/speech-selection.md) for retakes,
  target-script alignment, highlights, or a shorter version. It defines what
  must survive before any cut is proposed.
- Read [cut candidates](references/cut-candidates.md) before proposing pause
  trims, stutter, retake, or false-start removals, or a tighter story. It turns
  word timing into sentence-aware pause ranges and an approval list.
- Read [finishing examples](references/finishing-examples.md) only when adding
  B-roll, a Motif, music, or captions. It connects each addition to a speech beat
  and the actual frame rather than prescribing decoration, and sets graphic
  density and spacing.

Follow the transcription skill for word-timing capability and cut guards, and
the multicam skill when editing synchronized angles. Neither reference creates
a second script-editing or Project-state path.

## Order of operations

1. Read `project://current`, `project://tracks`, and `project://media`. Identify
   the A-roll and any linked dialogue audio. Create a `checkpoint` before the
   first mutation.
2. Call `transcribe_clip` on the speech layer. Treat its timeline-absolute word
   spans, `revision`, and `expected_layer` as the edit source of truth.
   Word cuts require finite, positive word spans. If word timing is absent or
   any required span is incomplete, retain the text for review but do not apply
   a word cut. Captions still require valid cue timing; follow the transcription
   skill's timing rules.
3. Unless the cut only tightens pauses and removes filler words, show the
   user the edit plan from the base skill's Working rhythm (what survives, in
   what order, target length, pace and finishing) and wait for approval
   before the first cut.
4. Build the speech cut before adding B-roll, Motion Graphics, captions, or
   music. Preview every batch with `preview_transcript_cut`; apply the accepted
   ranges once with `apply_transcript_cut`, normally using the default
   `linked_av` ripple scope.
5. Re-read `project://tracks` and transcribe again if the layer was trimmed,
   moved, split, or retimed. Never apply stale word ids or stale guards.
6. After speech timing is stable, write or update `project://scene-plan` with
   ordered narrative beats. Add only B-roll and overlays that support a named
   beat. Mark speaker footage as A-roll and cutaways as B-roll with
   `set_clip_role`; use `set_shot_treatment` for punch-ins, picture-in-picture,
   or split layouts. For B-roll that follows the narration sentence by
   sentence, `assemble_from_script` with the narration layer and one picture
   description per sentence proposes a whole cutaway track; stage it in an
   edit session (`begin_edit_session`) so the user reviews it before it lands.
7. Create captions last: use the final transcript `srt` with
   `apply_subtitles`, then `list_caption_templates` and
   `apply_caption_template`. Use `update_caption` for factual or timing fixes.
8. Verify the timeline state and call `capture_canvas_frame` at the opening, a
   typical middle beat, every layout change, and the final beat.
9. Run `audit_timeline_quality` over the finished range. Treat missing cached
   transcript/waveform evidence as incomplete QA, fix every blocking caption,
   layer, A/V or audio issue, and inspect all returned composed frames before
   calling the talking-head edit complete. Put each overlay edge it reports as
   off a cut onto that cut with the `trim_layer` arguments it gives, and after
   a full-screen cutaway return in the framing that follows or hold the
   returning framing through the next beat. Then run `review_content_draft` and
   fix its P0 and P1 findings (static stretches, uncaptioned speech, music on
   the voice) before delivery.

## Editorial rules

- Remove a retake only when another complete, better attempt remains. Keep the
  useful setup and the best complete delivery; do not splice sentence
  fragments into unnatural grammar.
- Remove fixed verbal noise such as isolated “um/uh/er” when it carries no
  meaning. Words such as “like”, “so”, or “you know” are contextual; keep them
  when they express comparison, causality, emphasis, or character.
- Preserve connective words, breaths that sell emotion, laughter, and pauses
  that separate ideas. Tighten long dead air instead of reducing every pause
  to zero. If the user gives no pacing target, retain roughly 200–350 ms at a
  normal sentence boundary.
- Do not cover an important gesture, screen demonstration, product reveal, or
  emotional reaction with B-roll.
- Keep one visual idea per narrative beat. Repeated decorative cutaways make a
  speech edit feel less deliberate, not more polished.
- Do not replace original recorded dialogue with synthetic speech unless the
  user explicitly asks for replacement or dubbing.
- When the user asks to fix a few spoken words (a wrong day, name or number),
  use `replace_spoken_words` with the word span from `transcribe_clip` and a
  voice clone of that same speaker. Pass speaker consent only when the person
  confirmed the speaker allowed it; the speech generation is paid. Afterwards
  listen to both joins with `inspect_cut_audio`.
- When a recording's voice seems out of time with the mouth (a phone or
  screen recorder, a separately recorded voice), measure it with
  `measure_lip_sync` before moving anything, and move the sound only on a
  clear sound_early or sound_late verdict.

If transcription returns no usable speech, stop and report that condition;
do not invent a transcript or semantic cut.
