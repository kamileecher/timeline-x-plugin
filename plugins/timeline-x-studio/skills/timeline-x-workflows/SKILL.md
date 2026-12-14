---
name: timeline-x-workflows
description: "Build, save and run Timeline X Workflows: chains of models on the person's own Timeline X API server (text → image → image-to-video → upscale, speech → lip sync and similar), with Library inputs and outputs delivered into the open Project."
---

# Timeline X Workflows

Use this skill when the person asks for a workflow, a pipeline or a chain of
several generation steps on their own Timeline X API server, or to run a saved
one again. One step with one model needs no workflow: use `tx_api_run`.

## What a workflow is

A workflow is a graph of nodes, kept on this computer:

- an input node (`kind: "input"`) is a value each run is given by its `name`:
  text, a number, or an image, video or audio Library item;
- a model node (`kind: "model"`) runs one model of the server; its inputs follow
  that model's schema, and a value from another node is
  `{ "$ref": "<node_id>.outputs[<n>]" }` (an input node has `outputs[0]`);
- an output node (`kind: "output"`) delivers one model output into the Library.

The whole chain runs on the server as one run: files between steps never come
back to this computer, unchanged steps are answered from the server's cache, and
a failed step stops the run.

## Building one

1. Call `workflow_catalog` once. It lists every model with its input schema,
   which file inputs take which media (file_input_media) and its numbered
   outputs. If configured is false, the person connects a server in
   Settings → Timeline X API; offer the cloud generators instead.
   Its starters are ready-made graphs for the installed models (text to
   image, image to video, upscale, text to speech and chains of them): when
   one fits the request, save it with `workflow_save` as it is, or change it
   first, instead of writing a graph from scratch.
2. Pick models by kind and by what their inputs take. Connect an output only to
   an input of the same media; text outputs fit only text inputs.
3. Expose as input nodes what changes from run to run (prompt, reference image,
   voice), and write fixed settings (resolution, steps, seed) straight into the
   model node.
4. Save with `workflow_save`. It checks the graph against the server and lists
   errors by node; fix them and save again. Show the person the saved inputs.
5. `workflow_list` and `workflow_get` read saved workflows; `workflow_delete`
   removes one (its delivered media stays).

## Running one

1. Find the Library items for file inputs with `query_media`; pass their
   `media_id` under the input's name in `workflow_run` inputs.
2. `workflow_run` takes template_id (or an inline graph for a one-off run).
   Use `placement: "timeline"` with `t_start_us` when the result belongs on
   the Timeline; images and videos land on the b-roll lane one after another.
   To work on a clip already on the Timeline, pass source with its layer_id
   instead of a Library item: mode frame sends one picture (a video clip's
   frame at at_us, default its middle, or an image layer) to the first image
   input, mode clip sends the clip's source range to the first video input;
   name another input with source.input. The results then go over the clip
   (placement over_source) on a new track right above it, covering the same
   range, so nothing under them is overwritten.
3. Long chains outlive wait_s. Follow the same run with `workflow_get_run`
   and its run_id; never start the run again. Each node reports its status
   (waiting, queued, running, succeeded, cached, failed, skipped).
4. For another variation of the same recipe, change a model node's seed or set
   variant_nonce; otherwise the server returns the cached result.
5. `workflow_cancel_run` stops a run; nothing is delivered after that.
6. Where it runs: `workflow_run` takes target auto (the person's saved
   default), server or local. `workflow_catalog` lists this_computer's
   models with runs_here, ready and not_ready. Leave target out unless the
   person asks for one place; a run goes wholly to one place, so use local
   only when every model of the chain is ready there. Without a server,
   build the chain from the ready local models and run it with target local.
7. To produce a FilmManifest with a workflow, do not run it shot by shot:
   start `start_scene_queue` with provider_route kind tx-api and the
   workflow's id as workflow_id. Give the workflow a text input named prompt
   for the shot prompt and image inputs for @first_frame / @last_frame.

## Checking the result

Look at what was delivered before reporting: `inspect_generated_image` for an
image, `inspect_timeline_frames` for a placed video, `listen_to_audio` for speech
or music. Name the workflow and run in the report so the person can run it again.
