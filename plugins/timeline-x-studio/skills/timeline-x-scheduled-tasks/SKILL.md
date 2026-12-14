---
name: timeline-x-scheduled-tasks
description: "Set up and run Timeline X Studio's Scheduled Tasks: recurring or later Agent work that produces a video, post, article or message and publishes it to the chosen social accounts — on a schedule, when new footage lands in a folder, when media is added, after another task, on news in a feed or when a post underperforms — plus series, content calendars, pausing, running now and weekly reports with post statistics."
---

# Timeline X Scheduled Tasks

Use this skill when the person asks for work that repeats or happens later
("post a tip video every Monday at 10", "every evening turn the new footage in
my Desktop folder into a reel", "write a weekly report", "plan next month's
posts"), or asks about, changes, pauses or runs their scheduled tasks.

A Scheduled Task is a brief plus a trigger. Each run starts its own Agent chat,
usually in a new Project, makes the content, hands it in with
`submit_scheduled_run` (a quality check runs), and then publishes it to the
task's accounts. By default it publishes automatically after a short review
window. The person can switch a task to ask for approval first, or to leave
the result as a draft.

## Setting one up

1. Call `manage_scheduled_tasks` with action list first. Update a task that
   already does the job instead of making a second one.
2. For publishing, call `list_social_targets` and use the account keys it
   returns as targets (kind social, ref = the key). Never guess an account.
3. Build task_input:
   - name: short, the person's words;
   - brief: everything a fresh Agent needs on its own, such as topic, audience,
     tone, length, language, call to action, what to avoid and the assets to use;
   - template and output_format for what is made, once (a vertical video is
     reels, a set of stills is carousel, one still is post, a blog post is
     seo_article with article);
   - per Instagram account, formats for how that piece goes out, one
     publication each: video (Reels) and/or story for a vertical video, image
     and/or story for a still. "Reels and Story" is reels with formats
     [video, story]. Give each social target the platform from
     `list_social_targets`;
   - trigger:
     - once at a time;
     - repeat with first_at and every daily, weekly or monthly;
     - folder for new files in a folder;
     - import for media the person adds;
     - task_done after another task;
     - feed for news on a page or feed;
     - performance to rework a task's underperforming posts.
4. Say back the plan in one or two lines: what is made, when, where it is
   published and whether it publishes on its own. Wait for the person's yes
   before creating a task that publishes automatically. A task that only makes
   drafts can be created right away.
5. Create it with action create, then tell the person when the first run is
   (next_run_at) and that the Scheduled Tasks panel shows and edits it.

## Series and calendars

- A series (task_input series with topics in order, or empty topics for fresh
  ones each time) numbers episodes and never repeats a recent topic.
- To plan many separate posts for a period, use `plan_scheduled_tasks`: it
  creates drafts that stay off until the person switches them on in the
  calendar.

## Running, changing and reporting

- run_now starts a run immediately; skip or unskip one occurrence; pause and
  resume a task; update changes only the fields given.
- runs shows recent runs with their summary, post links and statistics (views,
  likes, comments, and a score where 1 means the account's usual engagement).
  Use it to answer "how did my posts do".
- A weekly report is a task with template report; its runs receive the past
  week of every task with numbers. Repeat it weekly and make it a draft so
  nothing is published.
- Deleting a task cannot be undone; confirm before action delete.

## Inside a scheduled run

When a prompt says it is a scheduled run, do the work the brief asks for, then
hand in with `submit_scheduled_run` exactly as the prompt explains. Do not
publish yourself. Fix whatever the quality check reports and hand in again.
