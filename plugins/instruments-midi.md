# Instruments, samplers and MIDI tools

A MIDI generator creates note events, an instrument turns MIDI into sound, and a sampler plays back recorded audio. These can appear in the same rack but solve different problems.

| Tool | Type | What it does / tech-house use | Artist usage in our studies | Starting point / alternative |
|---|---|---|---|---|
| Operator (Ableton) | Native FM/subtractive-capable synth | Generates sound from oscillators; useful for simple sine subs or saw-based plucks shaped with a filter and envelopes. | [John Summit](../artist-studies/john-summit.md): demonstrated for bass. | Learn now; build small original patches and compare sine vs saw. |
| Wavetable (Ableton) | Native wavetable synth | Morphs through wave shapes and uses filters/modulation for movement, bass and leads. | None documented; used in our own experiments. | Learn now. See [bass troubleshooting](../bass/sound-design.md). |
| Drift (Ableton) | Native synth | A compact subtractive instrument for bass, leads and evolving textures. | None documented. | Try if available; simpler alternative to elaborate wavetable patches. |
| Serum (Xfer Records) | Third-party wavetable synth | Extensive control over wavetable tone, modulation, filters and effects; familiar preset ecosystem. | [Westend](../artist-studies/westend.md): used familiar lead presets, including references to Deceiver packs. | Wavetable for similar broad synthesis concepts; presets are not interchangeable. |
| Sylenth1 (LennarDigital) | Third-party virtual-analog synth | Classic oscillator/filter synthesis useful for plucky basses, leads and chords. | [Westend](../artist-studies/westend.md): bass rack with a familiar patch. | Operator, Drift or Wavetable for overlapping tasks, not identical tone. |
| [Acid V](https://www.arturia.com/products/software-instruments/acid-v/overview) (Arturia) | Third-party TB-303-style synth and sequencer | Creates resonant, squelchy acid lines with filter motion, accents, slides, distortion and optional sub oscillator. | Westend: user-reported usage (Dec 29, 2026); precise tutorial, part and settings pending verification. | Try a resonant low-pass filter with envelope modulation, glide and saturation in a native mono synth for overlapping techniques, not exact emulation. |
| SH-101 emulation | Third-party synth family | Emulates a classic monophonic analog synth architecture; useful for short bass/lead tones and cutoff sweeps. | [Max Styler](../artist-studies/max-styler.md): branded SH-101 plugin visible, exact developer/version unverified. | Learn comparable oscillator/filter/envelope controls in Drift or Operator. |
| STING!64 / STING | MIDI generator / Max for Live device family | Generates editable rhythmic/pitched MIDI ideas; no bass timbre of its own. Route to a synth, audition, capture and edit the results. | [Westend](../artist-studies/westend.md): STING!64 feeding Sylenth1; [Max Styler](../artist-studies/max-styler.md): STING!64 visible. | Manually write MIDI as a baseline. Verify exact device version and Max for Live requirements. |
| [MIDI GROOVR v1](https://crackdrecords.com/products/crackd-free-dl-pack) (CRACKD Records) | Third-party Max for Live MIDI generator | Generates scale-constrained house/techno MIDI grooves for rapid rhythmic and bassline ideas; use an instrument for tone. | Westend: user-reported usage (Dec 29, 2026); exact session and settings unverified. | Compare original patterns against STING or manually edited Live MIDI. Demo available; verify Live/Max requirements and full v1 price. |
| Simpler (Ableton) | Native sampler | Plays back/transposes audio in response to MIDI; useful for one-shot drums, bass samples and vocal chops. | None documented specifically. | Learn now; use original or appropriately licensed samples. |

### Acid V: acid bass synthesis

[Arturia product overview](https://www.arturia.com/products/software-instruments/acid-v/overview) (consulted December 29, 2026). Acid V models the classic Roland TB-303 bass synth and extends it with a step sequencer, sub oscillator, distortion and modulation tools. Its defining sound comes from resonant low-pass filter movement, short envelope sweeps, accented notes and slides between pitches.

For an original tech-house track, consider it a characterful bass/lead instrument or contrasting upper bass layer. It can make a section feel tense and animated even with few notes. Try a simple new MIDI pattern, automate cutoff gradually, compare resonance at matched volume, and keep the main sub/kick interaction controlled. Unlike STING!64, Acid V is an instrument that produces audio as well as having its own sequencing capabilities. Status: discussed; purchase or testing not confirmed.

### MIDI GROOVR v1: rhythmic MIDI inspiration

[Developer walkthrough](https://www.youtube.com/watch?v=bGauDQSKHwA) and [CRACKD free demo pack](https://crackdrecords.com/products/crackd-free-dl-pack) (consulted December 29, 2026). The developer describes MIDI GROOVR as a house/techno groove generator with scale constraints. It generates note ideas, not the bass sound itself. Route to an original bass patch, audition patterns, capture/adjust MIDI, and compare the groove against our kick and percussion. Preserve deliberate note placement and negative space. The vendor's current demo bundle lists Live Suite 12.2+ and Serum 2 for the bundle; verify the specific device's requirements separately. The free demo is confirmed, but standalone full v1 price and availability are not. Do not confuse v1 with the separate CRACKD Groove Generator instrument. Status: discussed; installation/testing not confirmed.

## What to practice

- Use the same original bass MIDI pattern and kick while comparing Operator, Wavetable, or any new synth. Match perceived loudness.
- Judge attack, body, harmonics, note definition and how much the bass masks the kick. Change one parameter at a time.
- Oscillator warp/FM warp changes timbre through modulation; it is distinct from MIDI pitch and the filter's cutoff.
- Separate investigating a MIDI pattern from investigating the sound it triggers. A better pattern generator will not fix an unsuitable synth tone.
- Save an original patch when it solves a repeatable need; do not buy a synth simply because a producer uses it.

Related: [synthesis fundamentals](../fundamentals/audio-and-synthesis.md), [bass sound design](../bass/sound-design.md), [Ableton workflow](../ableton/workflow.md).
