# SectionLift

Next-level full arrangement desk. Break the 8-bar loop trap by generating complete Verse / Chorus / Bridge forms from your 4-chord progression, BPM, and key.

Live acoustic drum kit (kick, snare, hi-hat, tom), electric bass, and piano using pinned multi-sample FluidR3 chairs (closest sample ±4 semitones, chord-aware root+3rd+5th voicing).

Exports seamless 48 kHz 24-bit stereo WAV (folded ring-out tail, peak ≤ −1 dBFS) + matching multi-track MIDI (one chair per track, tempo + 4/4). Files named `sectionlift-full-<bpm>bpm-<key>.wav` / `.mid`.

Free.

Distinct from general step-grid desks and previous finishers.

## Audio Engine Compliance

Full WorkinWithAI rules 1–10:

1. Lookahead scheduler on AudioContext clock (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12). Playhead from requestAnimationFrame.
2. Live mutable state (BPM, chords, mutes, gains). Changes apply on next step. Stop silences all active sources immediately.
3. OfflineAudioContext export: first downbeat at sample 0, exact length `Math.round(bars * 4 * 60 / bpm * sampleRate)`, folded tail for seamless loop, no Math.random in export path. Reuses loaded ArrayBuffers.
4. User BPM (60–180) and 4-chord entry first. Persisted in localStorage. Used in playback and export.
5. Samples pinned to commit SHA of PreEight (`@d58301e4a494555f411a2afbc448b724136eee76`). Voice names match instruments. Multi-sample every ~4 semitones. Never pitch > ±4.
6. Melodic notes hold with attack/release envelopes (≥10 ms release). Drums short release.
7. Per-chair gain → master DynamicsCompressorNode (safety limiter) → destination.
8. AudioContext on first interaction. visibilitychange to hidden stops cleanly. No hardware MIDI required (not a free-play instrument).
9. Acceptance: at 92 BPM, 16 bars, 48 kHz → exactly `Math.round(16*4*60/92*48000)` samples. First transient at sample 0. No clicks at seams when looped. Background tab stops cleanly. Live changes within one bar. Missing samples named in UI. Pads sustain full note. No @main/@gh-pages, no Math.random in export.
10. No unused auth/database. README states free.

## Demo

Play your chords → hear full 16-bar form (Verse sparse → Chorus full → Bridge contrast with toms → Chorus) → export WAV+MIDI → drop on bar 1 of any DAW session at matching BPM. Seamless loop.
