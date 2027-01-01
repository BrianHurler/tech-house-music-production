# Serum bass sound design — mastery curriculum

Added 2027-01-01. Objective: develop the ear and technical understanding to design original, club-ready tech house bass sounds deliberately, rather than rely entirely on presets. The focus is synthesis principles first, then Serum 2 application. All exercises are proposals, not completed results.

## Roadmap

| Phase | Focus | Suggested initial study + practice |
|---|---|---:|
| 1 | Physics of sound: frequency, amplitude, phase, harmonics, waveforms | 5–8 h |
| 2 | Subtractive synthesis: oscillators, filters, envelopes, resonance | 8–12 h |
| 3 | Serum: wavetables, modulation, FM, warp modes, routing | 10–15 h |
| 4 | Tech house bass: sub, pluck, rolling, FM, acid, knock | 15–25 h |
| 5 | Advanced sound design: ear training, harmonic manipulation, distortion, original patches | Ongoing |

Time estimates are planning guidance, not mastery thresholds. Aim for 45–60 minutes per session, roughly 30% studying and 70% experimenting. Use Serum 2 demo for short targeted exercises and Vital for unlimited practice as necessary.

## Ordered video syllabus

- [ ] **1. [Oscillators, Harmonics, and a Way to Think of Synthesized Sound](https://www.youtube.com/watch?v=ggSfJCPf3SY)** — Sound + Voltage. Connect oscillator waveform appearance to harmonic spectra; understand additive synthesis and evolving harmonics. Chapters: 1:45 basic waves; 3:56 harmonics; 9:56 additive synthesis; 13:28 evolving harmonics.
- [ ] **2. [Sound Design and Synth Fundamentals — Using Free Software](https://www.youtube.com/watch?v=cPxE9-Dr3EI)** — In The Mix. Follow in Vital or Serum. Chapters: 1:00 oscillators; 4:00 ADSR; 6:00 unison; 8:05 filters; 11:15 LFOs; 12:55 bass; 14:15 FX.
- [ ] **3. [Serum 2 Tutorial for Beginners](https://www.youtube.com/watch?v=4TBCRK-5L5M)** — Noise Harmony. Ten-minute interface orientation: oscillators, envelopes, modulation, filters, mixer and effects.
- [ ] **4. [Learn Xfer Serum 2 in Under 3 Hours](https://www.youtube.com/watch?v=vNI_cm8Q7gI)** — Bound to Divide. Use as a reference and work through relevant chapters individually (see below).
- [ ] **5. [5 Tech House Basses You Need to Know](https://www.youtube.com/watch?v=llXSRqZQxH0)** — Sam Smyers. Learn the differences between sub bass (0:38), saw pluck (3:48), resonant pluck (5:36), FM bass (7:45), and knock bass (10:45). Build original patches using the concepts, not copies of released music.
- [ ] **6. [Advanced Sound Design and Synths Tutorial](https://www.youtube.com/watch?v=tlygYWeOzTg)** — In The Mix. FM synthesis (0:30), filter/amplitude envelopes (5:20), LFOs and gates (9:30), synths (12:20), effects order (17:20).
- [ ] **7. [The Sound Design Trick Behind Modern Tech House](https://www.youtube.com/watch?v=JaAYNvOhJQ0)** — Zen World / EvoSounds. Harmonic manipulation and clarity in Serum 2; watch after the fundamentals so each change is intelligible.

### Optional deeper theory

- [ ] [But What Is the Fourier Transform?](https://www.youtube.com/watch?v=spUNpyF58BY) — 3Blue1Brown. Visual explanation of decomposition into frequencies; connects synthesis and spectrum analysis. No need to memorize the mathematics.
- [ ] [Synth Secrets: What's In A Sound?](https://www.soundonsound.com/techniques/whats-sound) — Gordon Reid, Sound On Sound. Start of a 63-part synthesis series.
- [ ] [Ableton Learning Synths](https://learningsynths.ableton.com/) — free interactive lessons and pluck/sub-bass exercises.
- [ ] [Syntorial free demo](https://www.syntorial.com/try-for-free/) — first 22 lessons and ear-based patch challenges; no time limit as listed by vendor.
- [Serum 2 official manual](https://xferrecords.com/web-manual/serum-2/exploring-serum) — reference for controls and signal flow.

Video selections and chapters were researched from published descriptions, not full independent viewing.

### Serum 2 deep-dive chapter priorities (video 4)

| Time | Topic | Priority |
|---|---|---|
| [0:00](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=0s) | Wavetable oscillator | Essential |
| [1:02:33](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=3753s) | Sub and noise oscillators | Essential |
| [1:06:05](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=3965s) | Filters | Essential |
| [1:09:56](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=4196s) | Mixer | High |
| [1:16:25](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=4585s) | Effects | High |
| [1:26:10](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=5170s) | Envelopes | Essential |
| [1:27:45](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=5265s) | LFOs | Essential |
| [1:44:42](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=6282s) | Matrix/modulation | High |
| [2:26:59](https://www.youtube.com/watch?v=vNI_cm8Q7gI&t=8819s) | Custom wavetables | Later |

Defer granular synthesis, multisampling, spectral resynthesis, arpeggiator and clips until the core synthesis concepts are comfortable.

## Bass Design Lab

Set up an Ableton project with initialized Serum (or Vital), EQ Eight, SPAN and an oscilloscope. Use a single sustained note with a 55 Hz fundamental. Inspect time-domain waveform, frequency-domain spectrum and perceived sound.

| Ideal waveform | Harmonics | Typical character |
|---|---|---|
| Sine | Fundamental only | Clean sub |
| Triangle | Odd harmonics, amplitudes fall as 1/n² | Soft, slightly richer |
| Sawtooth | Odd and even harmonics, amplitudes fall as 1/n | Bright, buzzy, good filter material |
| Square | Odd harmonics, amplitudes fall as 1/n | Hollow, bold |

All four have the same fundamental pitch but different timbres and spectral profiles.

### Controlled experiments

Keep the note, velocity, other settings and monitoring level constant. Level-match comparisons; record the starting state and change just one variable at a time.

- [ ] Waveform selection — listen and inspect harmonic content.
- [ ] Filter cutoff — hear and observe brightness as harmonics are attenuated.
- [ ] Filter resonance — emphasize frequencies around the cutoff.
- [ ] Amplitude/filter envelope decay — hear punch and pluck length.
- [ ] FM intensity — hear added spectral complexity.
- [ ] Repeat with the main oscillator routed separately from a clean sub, and check mono compatibility.
- [ ] Save **original** patches and compare their roles with drums, percussion, and vocal in an original groove.

## Six-week starter program

| Week | Study | Practice target |
|---|---|---|
| 1 | Waveform physics and harmonics | Identify four basic waves by ear |
| 2 | Filters and envelopes | Build five different plucks |
| 3 | Modulation and LFOs | Build five moving bass patches |
| 4 | FM and wavetable warping | Design five textured basses |
| 5 | Layering and distortion | Build basses with controlled clean sub |
| 6 | Ear training | Design patches from a mental description |

## Experiment log template

- Date / session:
- Target sound (describe in words):
- Synth / patch (original):
- Starting settings and fundamental:
- Single variable changed:
- Prediction:
- Listening result (level-matched):
- Spectrum / waveform observations:
- Result in the mix:
- What was learned vs. what remains a hypothesis:
- Next experiment:

See also [audio and synthesis foundations](../../fundamentals/audio-and-synthesis.md), [bass sound design](../../bass/sound-design.md), and [practice plan](../practice-plan.md).
