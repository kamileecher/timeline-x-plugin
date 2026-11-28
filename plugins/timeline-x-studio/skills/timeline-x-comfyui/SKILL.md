---
name: timeline-x-comfyui
description: "Run the person's own ComfyUI workflows from Timeline X Studio: connect to ComfyUI on this computer, save API-format workflows with their inputs, report missing custom nodes and model files, run a workflow on prompts, Library files or a timeline clip's frame or footage, and verify the outputs it adds to the Library or over the clip."
---

# Timeline X Studio ComfyUI workflows

Use this skill when the person mentions ComfyUI, wants to run a Stable
Diffusion, Flux, upscaling or other node workflow on their own computer, or
asks to process a timeline clip or frame "with ComfyUI". Do not use it for the
hosted image or video models (those have their own skills) or for Comfy Cloud:
only a ComfyUI server on this computer (127.0.0.1, localhost or [::1]) is
supported. Local runs spend no credits.

Read [Workflows, inputs and outputs](references/workflows-and-inputs.md) before
saving a workflow, changing its inputs or reading an unexpected result.

## 1. Connect

Call `comfyui_connect`. Without an address it looks on the usual ports and
keeps the first ComfyUI that answers. If reachable is false, ask the person to
start ComfyUI or ComfyUI Desktop, or to tell you the address ComfyUI shows;
never guess a remote host. The answer lists the GPU or Apple device and the
saved workflows.

## 2. Choose or save a workflow

Call `comfyui_list_workflows`. It returns the saved workflows with their inputs
and defaults, and the built-in starter workflows. Prefer a saved workflow; when
none fits, offer a starter one or ask the person to export theirs from ComfyUI
with Workflow → Export (API).

Save with `comfyui_save_workflow`, inline (the exported JSON) or, on this
computer only, from the .json file path. Then read the answer before running:

- missing_node_classes: custom nodes the person must install in ComfyUI.
- unavailable_options: chosen files ComfyUI does not have; model true means a
  model file to put in ComfyUI's models folder.

Name each missing item to the person and stop. Do not run a workflow with
missing nodes or model files, download models, install custom nodes or edit
ComfyUI's folders yourself.

Check the detected inputs against the graph. Add or correct them with
extra_bindings or bindings when the prompt, size or an image input was missed,
for example a custom sampler or a second text encoder.

## 3. Run

Call `comfyui_run_workflow` with the inputs by name:

- text for prompts, numbers for steps, cfg, width, denoise and the like;
- a seed left out is randomized and reported; pass one to reproduce a result;
- a Library media id for an image, audio or video input; find it with
  `query_media`.

To work on the edit itself, pass source with the clip's layer id: a frame
(the frame at at_us, by default the middle of the clip) goes to the image
input, or the whole clip's footage goes to the video input. The result is then
placed over that clip on a new track right above it, without touching the clip.
Take the layer id and time from `get_editor_context` when the person says
"this clip" or "here". Without source, outputs only enter the Library unless a
timeline placement is asked for.

Runs of a few seconds return delivered at once. A longer run returns its job
id: follow it with `comfyui_get_job` and a wait, and stop it with
`comfyui_cancel_job` when the person asks. A run nobody collected is added
when `comfyui_get_job` is called again; Settings → ComfyUI also offers
"Add to Project".

## 4. Verify

Read the answer: state, media (kind, Library id, layer id) and any note. An
animated WEBP comes in as a still image; say so and suggest ending the graph
in Save Video. Look at the result before calling it done: `query_media` for
size and length, `read_media_artifact` or `inspect_timeline_frames` for the
picture, and over a clip compare the result with the source frame. Report
failures with ComfyUI's own message (node and reason); "stopped in ComfyUI"
means someone stopped it there, unknown means ComfyUI restarted.

## Boundaries

- The hosted Timeline X connection (Claude chat) can use these tools when the
  person granted provider and import access, but it cannot read a local file:
  pass the workflow JSON inline there.
- Never point ComfyUI at another computer or a cloud address; only this
  computer's ComfyUI is supported.
- A workflow's models and custom nodes are the person's. Explain what is
  missing; do not substitute another model or silently change the graph.
