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
