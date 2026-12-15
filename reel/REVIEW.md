# REVIEW: Instagram Reel, Hebrew intro (IMG_6722.mov)

Output: `../output/reel-he-captions.mp4`. 1080×1920, 30 fps, H.264 + AAC 48 kHz, 9.77 s, -14.3 LUFS, -4.2 dBTP peak.

## Edit
- Source: 14.6 s of iPhone HEVC footage (1440×1920 after rotation), a selfie in a car.
- Three jump cuts remove the dead air (1.4 s at the start, a 3 s pause mid-clip):
  - A: source 1.25–3.10, "קוראים לי יהודה אלישה"
  - B: source 3.92–7.08, "אני בן 28 תכף, גר בעמוקה". Ends on the camera whip.
  - C: source 9.82–14.55, "אני מתעסק בסולארי, מטפל בתת מודע"
- Punch-ins on untimed wrappers, origin at chin height (50% 68%) so the face grows upward, away from the captions.
  - A starts tight at 1.10 (he sits farther from the lens). B lands at 1.0 (he's close), with a snap punch on "28".
  - B pans x -190 to follow him as the phone drifts. C comes in at 1.2 and settles to 1.0, then punches to 1.12 on "מטפל".
- A white flash plus a whoosh on the B to C whip cut.

## Audio
- Steady fan or engine drone under 1 kHz, about as loud as the voice.
- Fixed with RNNoise (`arnndn`, GregorR "sh" model, mix 0.94), then high-pass, a light EQ and compressor, and a fixed gain to -14 LUFS on the kept sections, plus a limiter. The loudness normalizer was dropped because it pumped the noise back up in the pauses.
- The cleaned track is muxed into `assets/footage.mp4`; the original is the uploaded .mov.
- Measured, not heard: about 22 dB of separation between voice and background after RNNoise. Rendered audio cross-correlates with the source at 0 ms lag in all three cuts.

## Captions and graphics
- Words: Whisper large-v3-turbo (Hebrew), with timings re-measured on the cleaned audio's speech-band envelope plus DTW. Saved in `assets/transcript.json` (source time).
- Fixed by hand: "מודה" → "מודע". **Unverified: the surname "אלישה"**, which could be "אלישע". It appears once, in `compositions/captions.html` (#w3).
- Captions: Rubik 900, white with a black outline. The active word gets a yellow box swept in from the right, with dark text and no outline. Groups of 2–4 words, 1 line.
- Stickers: the hook "נעים להכיר" (on screen at frame 0), a "28 / כמעט" badge, and chips for "עמוקה", "סולארי" and "תת מודע". Icons are Lucide (ISC). Texts are variables in `compositions/stickers.html`.

## Warnings kept on purpose
- `outside_safe_zone` (Reels, bottom edge) on the captions, marked `data-layout-allow-safe-zone`.
  - His face fills the whole 14–65% clear band, so any caption inside it would sit on his mouth or beard.
  - The captions sit at y 1352–1470, under the beard. That is above Instagram's username and caption text, and inside x 120–960, clear of the action rail.
- `timeline_track_too_dense`: the captions file holds 6 groups and the stickers file 5 stickers. One layer each reads fine.
- `nested_media_start_basis_ambiguous`: every scene host starts at 0, so local time equals global time.

## Weakest shot
- B's last 0.5 s: he drifts to the right edge as the phone moves. The pan follows only partway, because the source has just 180 px of spare width per side.
- With more time: no music bed (most creators add trending audio in the Instagram app); a follow CTA was left out.
