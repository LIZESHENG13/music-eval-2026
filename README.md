# Symbolic Music Listening Study (2026 · v2)

Double-blind subjective listening evaluation web application for multi-track symbolic music generation.

## Evaluation Protocol
- **Part 1 (Track A — Unconditional Orchestral Composition)**: 12 excerpts per listener (48-clip pool across 6 systems, stratified 2 per system), rated on 4 perceptual dimensions (Overall Musicality, Harmonic & Polyphonic Coherence, Melodic & Structural Flow, Orchestration & Realism) using 5-point Likert MOS scales.
- **Part 2 (Track B — Text-to-Music Prompt Alignment)**: 3 music-prompt cards × 5 randomized candidates per listener (12 prompts × 5 systems = 60-clip pool), rated on Text Alignment & Overall Quality plus per-prompt Top Pick.
- **Part 3 (Track C — Bass-to-Arrangement Harmonization)**: 4 synchronized A/B pairs per listener (8 pairs × 2 systems = 16-clip pool), equipped with instant same-timestamp A ↔ B switching for direct harmonic & contrapuntal comparison.

## Studio Fairness & Privacy
- All 124 excerpts are rendered with identical studio SoundFont synthesis (`44.1 kHz`) and EBU R128 loudness normalization (`-16 LUFS`, true peak `-1.5 dB`, uniform `22 s` excerpts with fade-in/out).
- Each clip includes precomputed 64-bar amplitude waveforms for interactive scrubbing and instant playback.
- Strict double-blind isolation: all clip filenames and manifest entries are anonymized hashes; no model, baseline, or paper identities are stored in this repository.
