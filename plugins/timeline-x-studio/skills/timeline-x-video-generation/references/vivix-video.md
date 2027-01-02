# Vivix A1 Avatar

Use `generate_video` with model vivix-a1, one Library image in reference_image_media_ids and exactly one audio in reference_audio_media_ids (1–15 seconds). Alternatively pass vivix_options with dialogue and voiceId and omit the audio. Choose 720p or 480p and 16:9 or 9:16 to match the image. Speech drives duration. For Film use motion-reference with one portrait and one recording covering the shot. No last frame, video, seed or prompt enhancement. A1 video pricing is unknown. Do not bypass spending limits.

## Live controls

Only on an explicit paid live-session request use `manage_vivix_live`. Pass request.model vivix-a1-stream (persona, Library portrait in image_media_id or Vivix upload URL in image, optional voice) or vivix-w1-stream (private beta, story and optional opening image). Use action start with text and seconds (4–120, default 30). Use send with text, status for replies or the finished World video URL, and stop to close. There is one session per model per account. World playback is available in Settings after a status refresh. A1 live replies are text only. No timeline clip is created. Never retry an uncertain start automatically.

# Direct Vivix W1.2

Select `vivix-w1-2`, `vivix-w1-2-auto`, `vivix-w1-2-fast` or
`vivix-w1-2-ultrafast` explicitly. They use the user's Vivix API key from
Settings → API Keys, held in Vault and leased only to main. Vivix bills each
output second by resolution, plus a charge per reference image, audio and video
second (ADR 0489).

## Models

- W1.2: lowest price, best when quality matters more than speed.
- W1.2 Auto: Vivix chooses the speed/quality balance.
- W1.2 Fast and Ultra Fast: quicker drafts at a higher per-second price.

## Inputs

- 5–15 whole seconds; 720p, 1080p or 2k (sent to Vivix as 1440p); 16:9, 9:16,
  1:1, 4:3 or 3:4.
- Text only; a first frame with an optional last frame; or references — up to
  eight images, four audio files and four Library videos (each at most 15
  seconds, 20 seconds of footage in total). Do not mix boundary frames with
  references; Vivix refuses the mix.
- The host sends references in authored order. Describe what each one is for
  in words (who it shows, which motion or voice to follow) instead of relying
  on tags.
- Images: JPEG, PNG, WebP or HEIC up to 10 MB. Audio: WAV, MP3, M4A, OGG or
  WebM up to 10 MB. Video: MP4, MOV or WebM up to 20 MB.

## Prompt planning

- Vivix rewrites every prompt before generating. Leave vivix_options out for
  its default single-pass rewrite. Pass vivix_options with peMode set to enhanced
  when several reference images, videos or audio files must each be read
  closely: Vivix then analyses them separately and plans the prompt. The price,
  length and resolution stay the same.
- Enhanced planning reads the prompt more freely. In a live test it followed
  the requested action better but added a spoken line to a shot that asked for
  quiet room tone. When a shot must stay silent or wordless, say no speech and
  no dialogue in the prompt, or keep the default.
- Clips are whole 5–15 seconds. For a shorter shot, generate 5 seconds and trim
  the layer on the Timeline.

## Sound and output

- Vivix decides the sound itself; there is no audio switch. Say `no music` in
  the prompt when no music bed is wanted.
- A fixed seed repeats the same output for the same request.
- No watermark option. Output is MP4; the host checks length and shape before
  delivery.

## Failures

- A content rejection is final for that request: change the prompt or inputs
  before trying again.
- An interrupted job resumes from the same Vivix job id; never submit a new
  paid request to recover one.
