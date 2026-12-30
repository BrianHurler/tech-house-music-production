# Frequency, pitch, envelopes and transients

## Frequency vs pitch

- Frequency in hertz is cycles per second. A stable fundamental frequency strongly influences perceived pitch.
- A pitched note also has harmonics (multiples of its fundamental). A bass note can have a fundamental around 40–100 Hz while still containing mids and highs.
- Filters change the relative energy of frequencies; a low-pass filter generally reduces high harmonics without changing the note's fundamental. Filtering is not the same as transposition.
- Brightness describes upper-frequency content; darkness describes comparatively less upper-frequency content. Neither is the same as loudness.
- Approximate sub-bass range: 20–60 Hz; bass/body overlaps above that. These are useful descriptors, not hard boundaries.

## Attack has two related uses

- **Envelope attack time:** how long the envelope takes to rise from its initial value to the peak after triggering.
- **Percussive attack/transient:** the initial short burst of energy at the onset of a sound.
- A fast amplitude attack is not enough to guarantee a sharp transient: the initial energy, waveform, and spectrum matter too.
- Punch is the perceived impact, involving onset and body. A dark kick can still have a fast attack. A sustained open hat can have substantial body but a soft onset.
- Westend's demonstration: layer a brief closed hat underneath a more sustained open hat when the latter lacks a sharp initial transient. The closed hat provides the immediate tick, the open hat supplies the body. Balance layers so they sound like one instrument.

## ADSR and modulation

| Control | Function |
|---|---|
| Attack | Rise time |
| Decay | Time from peak to sustain level |
| Sustain | Level held while the note is active |
| Release | Time for the envelope to fall after note-off |

An amplitude envelope changes volume. A filter envelope changes cutoff over a note if it is assigned to the filter. The modulation matrix connects sources (envelopes, LFOs, velocity) to destinations (cutoff, wavetable position, pitch, etc.). An envelope amount is not the same as its decay time.

- Sine: essentially one harmonic; clean sub.
- Triangle: fewer upper harmonics than saw; softer character.
- Saw: rich harmonics; useful when sculpting a pluck with a low-pass filter.
- Square/pulse: distinctive odd-harmonic character; varying duty cycle alters timbre.
- FM / Wavetable FM Warp: modulation of an oscillator creates extra spectral components. It can bring metallic or aggressive brightness; audition small amounts before overdoing it.
- Filter resonance emphasizes frequencies near the cutoff. Too much may create an exaggerated or nasal peak.
- Filter drive adds nonlinear coloration in suitable filter models. Saturation creates harmonics and affects dynamics; do not equate more drive with better sound.

## Stereo

Panning moves a sound toward one side; stereo width changes the difference between left and right. A panned sound can still be heard in both earbuds. Ableton Utility Width at 0% sums to mono; 100% preserves the existing width. Values above 100% exaggerate existing stereo differences; they cannot create meaningful stereo information out of an identical mono signal alone.

Always audition the result in mono, especially after detune, chorus, widening, or a short inter-channel (Haas) delay. Phase cancellation can weaken the mono playback. Keep deep low-end stable and centered unless a deliberate, tested exception makes sense.

## Hearing it in Ableton

Search Spectrum to see frequencies; EQ Eight for filtering; Wavetable or Operator for envelopes and waveforms. Temporarily isolate bands with an EQ to learn their sound, then remove the analysis filter. Listen in context.
