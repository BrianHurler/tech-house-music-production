# Bass sound design and tone selection

## Goal

A darker, bouncy, smooth but plucky bass. The current Wavetable experiment sounded rippy/farty rather than full and professional. We are prioritizing reliable tone identification over writing more complicated MIDI phrases.

Established producers often work with familiar instruments, presets and personal libraries rather than auditioning every synth on each track. John Summit demonstrated stock Operator; Westend used a prefabricated bass rack with a familiar Sylenth1 sound; Max Styler showed an SH-101 plugin setup. These are examples, not requirements.

## Diagnose the existing Wavetable patch

Screenshot observations: Osc 1 Basic Shapes at 66%, saw-like waveform; Osc 2 off; Filter 1 clean 12 dB low-pass, frequency about 91.4 Hz, resonance 18%; Amp attack 1 ms, decay 20 s, sustain -8.6 dB, release 600 ms; Env 2 attack 0 ms, decay 20 s, sustain 14%, release 600 ms; Poly 8, Unison None. These were observed initial values, not a confirmed finished patch.

Potential reasons for roughness or lack of pluck: waveform/harmonics, filter resonance, envelope modulation amount, overlap of notes due to long release, polyphony, external drive/distortion. Check the modulation Matrix before assuming Env 2 controls the filter.

Try changing one variable at a time, using an original test pattern:

1. Duplicate the patch and turn off external saturation/processing for diagnosis.
2. Compare sine, triangle, and saw-like positions; an intermediate waveform may be a good compromise.
3. Try Amp attack 2–5 ms, decay 100–250 ms, sustain lower, release around 40–100 ms, adjusting for note length. These are starting points, not artist settings.
4. If useful, route Env 2 to filter cutoff, set a short decay (roughly 80–200 ms) and low sustain, and adjust amount for a quick brighter pluck that closes to a darker body.
5. Reduce resonance if the low-pass peak is honky or nasal. Try moving the cutoff with the kick playing rather than judging the bass in isolation.
6. Compare mono mode to poly; check note overlap. Keep the fundamental stable, use extra upper layers only if they improve articulation.
7. Add gentle saturation last if the bass needs audibility on smaller speakers. Recheck gain and sidechain.

## Tools

| Device | Why learn it |
|---|---|
| Operator | Waveforms, simple subtractive/FM bass and envelopes |
| Wavetable | Shape blending, modulation matrix and oscillator warp |
| Drift | Compact subtractive synthesis |
| Serum | Third-party wavetable synth with a large preset ecosystem |
| Sylenth1 | Third-party virtual analog instrument used in Westend's example |
| SH-101 emulation | Familiar Roland-style monophonic synthesis |
| STING / STING!64 | Pattern generator, not the bass tone itself |

A sample is rendered audio; a synth preset holds editable settings and requires the compatible instrument. A preset may also reference samples or external resources. Splice may offer both depending on product, filter and membership; confirm the format before spending credits. Audio one-shots can be used immediately in Simpler and transposed, but are less editable than a compatible synth patch. Avoid buying Serum solely because many tutorials feature it.

## Practice: tone audition laboratory

Keep kick, original MIDI, BPM and monitoring level constant. Compare 20–30 bass candidates over sessions. Categorize by attack, body, smoothness, harmonics, note definition and kick compatibility. Match loudness and do not mistake brighter/louder for better. Save a few useful favorites and note the key parameters behind them. Revisit dry, wet, solo and full-mix comparisons.

This is deliberate ear training, analogous to evaluating guitar tone with the same playing performance on different amp/pedal settings.
