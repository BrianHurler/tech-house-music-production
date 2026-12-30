# Claps, snares, hats and percussion

## Direction and diagnosis

We want groove, warmth and space rather than a mechanically repeated large clap that evokes a stadium clap machine. The existing E-minor sketch had a snare, 808 clap, and 909 clap on separate audio tracks. The next step is to decide which is the primary transient and which layers genuinely add useful texture.

Test a stripped-down original sketch before adding percussion: one kick on each beat, a clap on 2 and 4, one offbeat hat. Mute unnecessary rimshots/slaps/extra hats, then introduce a single layer at a time. The denser version can be reserved for high-energy sections.

## Layering

- One main clap supplies impact; a second quieter clap can supply brightness, vinyl/noise texture or room character.
- A quieter acoustic snare layer can add body, not necessarily a second loud hit. Try 8–12 dB below the main layer as a starting comparison.
- Trim long tails and use subtle fades. Westend favors concise, punchy drums and creates layers during writing.
- Layer a closed hat with a soft-onset open hat for a stronger transient. Match their timing and adjust relative gain.
- Alternate shorter/longer open-hat hits to add variation. Length, volume and timing are different dimensions of groove.

## Timing versus velocity

Velocity changes the performance strength; microtiming changes when the hit occurs. For audio clips, use clip gain/track volume or automation rather than MIDI velocity.

Illustrative layer offsets (not artist settings):

| Track | Track Delay |
|---|---:|
| Main snare | 0 ms |
| Clap A | -5 ms |
| Clap B | +8 ms |

Subtle 1–3 ms offsets can alter texture and phase; roughly 4–10 ms can feel less rigid; larger offsets may create audible flams. A static delay is not variation from hit to hit. Use occasional manual timing changes, small gain changes, different samples or MIDI velocity for humanization. Check the layers together and in mono. Slightly pan supporting layers left/right if useful and retain a central anchor.

## Width and fullness: Ableton starting points

| Goal | Search in Ableton | Starting point (audition) |
|---|---|---|
| Existing stereo image wider | Utility | 130–150% width; mono check |
| Short space | Hybrid Reverb or Reverb | 0.4–0.7 s decay, ~15 ms pre-delay, 10–18% wet; filter excess lows |
| Movement | Chorus-Ensemble | 10–20% wet if it helps |
| More body | EQ Eight | Try a gentle boost around 180–200 Hz only if the sample benefits |
| Texture | Drum Buss | Soft drive around 10%, Crunch 5%, Boom off/0, Damp around 10 kHz, 40% wet as an experiment |

Do not stack all these effects by default. Width is not a substitute for a good mono sample; a stereo reverb or distinct stereo layers can create actual side information.

## Groove Pool and swing

Groove moves selected subdivisions off a perfectly straight grid and can optionally add random timing/velocity changes. Swing 16ths generally delays alternating 16th subdivisions; the exact result depends on the groove template and settings. A straight quarter-note kick usually does not need the same swing as hats or percussion.

- Pick a groove in the clip's Groove menu; open Groove Pool.
- Base chooses grid division; Quantize brings events toward that grid before the groove; Timing scales the template's timing; Random adds timing variation; Velocity scales velocity differences (MIDI only); Global Amount scales groove intensity.
- Audio clips need Warp/transient information for groove to affect their timing. Listen before committing.
- Commit applies the timing to the clip, useful when inspecting moved notes. Keep a version before committing.
- Max Styler's supplied screenshot shows Swing 16ths 57, 54, 66, and Swing Logic Sub Up 16ths 55, with differing settings. This does not prove every percussion channel uses every groove.

## Top loops

Loops can quickly provide texture and a human feel. Use legal samples; make choices that support the original track. Westend's technique: Warp in Beats mode, Preserve Transients, choose the forward/off transient loop option (single right-arrow) and lower the transient envelope value to shorten hits. Compare the resulting more gated feel with the full loop. High-pass unnecessary lows, trim and rearrange for variation. Consolidating creates an editable audio clip of the result; keep source files separately. Reverse only if the transition actually improves.
