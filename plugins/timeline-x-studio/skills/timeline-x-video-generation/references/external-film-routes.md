# External Film routes

Read this when a FilmManifest must be produced outside the built-in provider
routes.

### Produce Film shots through an external MCP connection

When the built-in provider route cannot run (for example the direct Kling API
has no resource pack) and the user has an enabled Kling AI MCP connection,
start the queue with `start_scene_queue` and a provider_route (kind
external-mcp, the connection's server id, adapter kling-omni-ref). Shots must
use a Kling strategy without an explicit seed. The queue uploads the approved
inputs, submits once, reconnects to a submitted task on resume and records an
external receipt; web credits are not priced.

### Produce Film shots on the person's Timeline X API server

When the user wants a FilmManifest produced on their own GPU server, read the
model's inputs with `tx_api_models`, then start the queue with
`start_scene_queue` and a provider_route of kind tx-api with that model. The
server model replaces the approved provider and references, so map its inputs
yourself: shared inputs for every shot, and shots entries with a shot's own
prompt and inputs. File inputs take Library media ids or the tokens @first_frame
and @last_frame for the shot's approved frames. When the approved prompt is
longer than the model's prompt limit, or names references the model cannot
receive, write a short prompt in the model's language for each shot and pass it
in that shot's entry. The queue uploads, submits once, reconnects to a submitted
job on resume and records the output as a Timeline X API substitute, so the shot
becomes fresh with an honest receipt. Its resolution is the model's own; offer
`upscale_local_video` afterwards when the target is larger. Never drive such a
plan shot by shot with `tx_api_run`.

To produce each shot with a chain of models (for example first frame, then
image to video, then upscale), give the route a saved workflow id from
`workflow_list` instead of a model. Read its inputs with `workflow_get`: it
needs a text input named prompt, which receives each shot's prompt; its image
inputs may take @first_frame and @last_frame; a number input named duration_s
left unset gets the shot's length. The first video its output nodes deliver
becomes the shot, with the same receipt, resume and cancel behaviour as a
single model.

### Map the server's reference and frame models

Read each model's inputs from `tx_api_models`; these notes only cover what its
schema cannot say. Length comes from frames or duration_s; when the route sets
frames the queue no longer adds the shot's duration beside it.

- pi-h3 is the fast video-with-sound model (about 2–3 minutes for a short clip).
  Its image and end_image take @first_frame and @last_frame. Write an English
  prompt; spoken lines can stay in Turkish inside it.
- minimax-h3-ref makes video with sound from references and has no first or
  last frame input: give at least one of images (up to 9), videos (up to 3,
  2–15 s each) or audios (up to 3, 2–15 s each). The prompt names them in upload
  order as <Picture 1>, <Video 1>, <Audio 1>. With a reference video use
  640x384 or 384x640 and 3–4 s; a larger size or longer clip can take around
  20 minutes.

