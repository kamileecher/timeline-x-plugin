# Several agents on one timeline

Use this when one edit is big enough to split between agents working at the
same time (a long interview cut in parts, picture and captions and music in
parallel), or when the person asks for a team of agents.

## Sharing one track

The work board decides who may write where. A write outside what you hold is
refused while another agent holds it, and claims itself when nobody does.

- Hold a whole track with `timeline/track/<track_id>`.
- Hold only part of a long track with a time range:
  `timeline/track/<track_id>/range/<start_us>-<end_us>` (microseconds, the end
  is excluded). Two ranges of one track collide only when their times
  intersect, so one agent can cut 0:00–0:30 while another cuts 0:30–1:30.
- A clip edit needs the range that covers the clip before and after the edit:
  a trim to 0:35 needs the range up to 0:35. Ripple edits, gap inserts and
  track pushes move everything after them and need the whole timeline.

Claim with `work_board_claim`, release with `work_board_release` when done.

## A planned build

For a planned split, the planner (you, when the person asks for it):

1. Reads the timeline (`query_edit_targets`) and splits the work into
   sections that do not overlap: tracks, time ranges of tracks, or
   `library/media/<media_id>`. Put work that needs another section first in
   its dependencies (captions after the cut).
2. Starts it with `timeline_build_start` and a brief every worker receives.
3. Gets workers: `timeline_build_dispatch` starts built-in Agent workers on
   this computer (Settings → Agent, orchestration on), or external agents
   claim sections themselves.
4. Follows progress with `timeline_build_wait` and answers messages with
   `timeline_build_message`.
5. Reviews each done section (`inspect_timeline_frames`) and sends it back
   with `timeline_build_feedback` and a precise note when it needs work.
6. Hands a stalled or failed section to another worker with
   `timeline_build_assign`, and ends with `timeline_build_finish`. Completed
   is refused while a section is not done; its report lists every section's
   result, the open issues and any section done without observed checks.

A worker:

1. Takes its section with `timeline_build_claim`. That claims the section's
   resources on the board; if someone else holds one, the reply names them.
2. Edits only inside the section with the ordinary timeline tools.
3. Reports working with `timeline_build_report` at least every few minutes
   (a section silent for five minutes counts as stalled and may be taken
   over), then done with a result (summary, changes, open issues), or failed
   with the reason.
4. Looks at its own part of the timeline after the last edit, for example
   with `inspect_timeline_frames` over a range inside the section,
   `verify_edit_result` with a focus range, or `inspect_cut_audio`. Done is
   refused while an edit is newer than the last check of the section, and
   when nothing was edited without a reason why nothing needed changing.
   `check_project_health` looks at no frame and does not count.
5. Review comments and markers need no claim, so the review loop runs as
   usual while other workers hold the rest of the timeline.
