# sadda

*Sadda* (Pali: सद्द) — *sound, voice*.

An open-source toolkit for phonetic, articulatory, and clinical voice analysis.

## Scope (v1, planned)

- Acoustic analysis: pitch, formants, spectrograms, MFCC, STFT, intensity
- Tier-based annotation across interval, point, numeric, categorical, and embedding-vector tiers
- Articulatory channels (EGG, EMA, ultrasound) with a plugin model for vendor formats
- Clinical voice metrics (AVQI, ABI, CPP, jitter, shimmer, HNR) with validation
- Reference-distribution registry for normative data
- Experiment runner for research protocols

## Architecture

Rust engine, Python as the primary API at v1, egui desktop GUI from 0.2, iOS + Android via UniFFI from 0.6, plugin system from 0.4.

## Status

Design phase. No code yet. The decision log and roadmap will be published when the main repository goes public. v1 is planned across seven phases at solo part-time pace.

## License

Apache-2.0 or MIT (final pick before 0.1).
