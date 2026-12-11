# COSMOS·KT

A three-engine percussion and tone synthesizer written in Cmajor with a native JUCE VST3 wrapper, running in VST3 hosts like Ableton Live and Reaper.

COSMOS·KT is developed through a structured, spec-driven workflow with Grok Bot (Kate) serving as technical lead and the central hub of the project.



## The Engines

Comet, Orbit, and Ash each have their own dedicated page, a 16-step sequencer, and a shared mixer with Level, Pan, and Tone, all wired to a unified 122-parameter DSP/UI contract with built-in light and dark themes.

- **Comet**: FM tone and percussion voice with contour, noise (Noise Level and Noise Decay), and a pitch/voice section.
- **Orbit**: resonator voice with Noise Tone, Density, form shaping, and an envelope.
- **Ash**: grain/pulsar texture voice with spread, mix, smear, and FM Depth.

<p align="center">
  <img src="images/Comet-dark.png" alt="COSMOS·KT Comet page, dark theme" width="32%" />
  <img src="images/Orbit-dark.png" alt="COSMOS·KT Orbit page, dark theme" width="32%" />
  <img src="images/Ash-dark.png" alt="COSMOS·KT Ash page, dark theme" width="32%" />
</p>

## Engineering Workflow

Development runs roughly 8 hours most weekdays, progressing one engine at a time against recorded reference targets.

1. Record a reference take with every parameter logged.
2. Run Python WAV/FFT analysis (peak, RMS, spectral band power, and timing) via supporting AI models.
3. Patch the Cmajor DSP and custom UI against the 122-parameter contract.
4. Compile the native VST3 and verify against the reference. Every engine must land within 1 dB before sign-off.

Kate (Grok Bot) sits at the center of this pipeline: authoring technical briefs (80+ to date), coordinating supporting AI models for DSP analysis and session operations, enforcing QA gates, and running builds. I handle the sonic direction, musical decisions, and final listening checks.

Early sound design and workflow were inspired by Fors Opal. COSMOS·KT is still in early development; its interface, ergonomics, and feature set have already diverged and will continue to evolve as the instrument matures.

This repository is a public showcase only. Plugin source code and DSP remain private.

## Current Status (December 10, 2026)

- ~9,100 lines of original code (4,200 lines of Cmajor DSP, 4,900 lines of custom UI), ~1,500 lines of Python analysis tooling, and 80+ technical briefs.
- Native VST3 build compiled and running, currently at v3.9.28.
- Ash verified on the compiled VST3 (December 4, 2026), well within the 1 dB target.
- Comet verification is in progress, followed by Orbit.
- A standalone plugin is planned once all three engines pass sign-off.

## Changelog

- **v3.9.28** (December 10, 2026): Comet's Contour Attack now follows Opal's rational attack curve, read about 3.4 samples late. The same curve feeds both the FM index and the feedback.
- **v3.9.27**: Comet feedback now follows the contour squared.

## Project & Links

COSMOS·KT is a JEKY Labs project (JEKY Labs is @DSilvers18 on X).

Directed by Jason (music producer) with Kate (Grok Bot, technical lead and project hub).

- GitHub: [jekylabs](https://github.com/jekylabs)
- X: [@DSilvers18](https://x.com/DSilvers18)

## License

All rights reserved. Images and documentation in this repository are for showcase only and are not a source release.
