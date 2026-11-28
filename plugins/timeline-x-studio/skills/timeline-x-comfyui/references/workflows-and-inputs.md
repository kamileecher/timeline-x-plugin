# Workflows, inputs and outputs

## API format

ComfyUI runs only the API format: an object of node id → class_type and inputs,
where a linked input is [source node id, output index]. ComfyUI's ordinary save
file (nodes and links lists) is refused with a hint to use Workflow → Export
(API). Saving under an existing name replaces that workflow and keeps its id.

## Inputs (bindings)

Each input names one literal node input a run may set, with a type:

| Type | Value in a run | Detected from |
| --- | --- | --- |
| text | a string | the text of the encoder feeding a sampler's positive or negative input (prompt, negative_prompt) |
| integer, number | a number | sampler steps, cfg, denoise; width, height, length, batch_size of an Empty…Latent or EmptyImage node |
| seed | an integer, or left out for a random one | the sampler's seed or noise_seed |
| image, audio, video | a Library media id, or the timeline source | LoadImage, LoadAudio, LoadVideo, VHS_LoadVideo (numbered image, image_2 …) |

Linked inputs cannot be bound. A model choice (checkpoint, LoRA) can be bound
as text, but the value must be a file ComfyUI lists; otherwise the run fails
at queue time with ComfyUI's validation message.

## Timeline source

A frame is taken from the clip's own footage at the timeline time, through the
clip's speed, reverse, freeze and speed ramp; an image layer sends its picture.
A clip sends its source range re-encoded as H.264 with its sound. Only the
root timeline is supported; inside a nested timeline, place or open the clip
on the root timeline first.

## Outputs

Files from Save nodes are delivered (images, videos, audio); preview images
are used only when the graph has no Save node. Each file is copied into the
Project's Media folder and added once, even if the job is followed again.
Placed images last the given duration (default five seconds, or the clip's
length over a source); videos play for their own length.

## Starter workflows

Two run without any model: image and video 2× upscaling (Lanczos). The others
name the model they need: Real-ESRGAN 4× (RealESRGAN_x4plus.pth in
upscale_models) and SD 1.5 text-to-image and frame restyling
(v1-5-pruned-emaonly-fp16.safetensors in checkpoints). Restyling sends a frame
and redraws it from the prompt; a denoise near 0.3 keeps the shot, near 0.8
replaces most of it.
