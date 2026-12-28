# Reuse a saved film script

A film script keeps a story outside any Project, so one story can start many
films. Use `save_film_script` when the user asks to keep a story ready; without
a document it saves the open Project's story and shot plan and leaves out Library
media, frames and approvals. Mark it with `update_film_script`; ready is a
library label, never production approval. Use `add_film_script_reference` when
the user wants a Library file kept with the script, and
`remove_film_script_reference` with a reference id from `get_film_script` when
the user wants one dropped; media already copied into a Project stays there.

To reuse one, find it with `list_film_scripts`, read it with `get_film_script`,
open a new Project with the wanted canvas, then call `apply_film_script` once.
Pass in reference_ids only the references the user wants to keep; omit it to
keep all, or pass an empty list when all visuals are being renewed. Set
use_shot_plan to false only if the user wants new coverage, and pick an episode
when the story exceeds one manifest. Recasting goes in subject_overrides, which
stays in this Project and never changes the script.

Follow the returned rules. The story, dialogue and shot plan stay as saved
unless the user asks to change them. visual_briefs lists subjects without an
image: generate only what the user asked to renew, bind the results through
`set_film_manifest`, and leave the rest pending. Applying grants no approval and
starts no generation, and video output will differ between runs even from the
same script. Then continue through the usual gates.
