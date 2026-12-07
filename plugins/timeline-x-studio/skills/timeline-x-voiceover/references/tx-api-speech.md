# Speech on the person's own Timeline X API server

- When the user asks for their own server, or for directed or performed speech
  (crying, whispering, shouting, a dramatic read) that it covers, call
  `tx_api_models` and use an audio model whose input is text, through
  `tx_api_run`. It returns a WAV in the Library, not a placed layer: place it on
  a Voiceover track yourself and check it with `verify_narration`.
- The drama-3 model takes directions in square brackets before a line and
  paired tags such as whisper, emphasis or soft around words, up to 4,000
  characters per job. An optional voice recording of 10–30 s clones that voice;
  pass what it says as voice_text. Without a voice each seed is a different
  voice, so fix the seed once a take is approved and keep it for every line of
  that character.
- drama-3 is licensed for the server owner's own use only: use it for the
  person's own projects, never offer its output as a service to others, and
  say so when the user plans a client or commercial delivery.
