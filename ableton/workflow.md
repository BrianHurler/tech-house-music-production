# Ableton workflow and stock devices

Settings below are learning references, not guaranteed across editions/versions. Our discussions assumed a Mac and Live 12-style interface; availability varies by edition. Search inside the Browser by device name.

## Navigation and actions

| Task | Mac workflow |
|---|---|
| Switch Session/Arrangement | Tab |
| Switch Clip/Device detail view | Shift+Tab |
| Open audio clip pitch controls | Double-click the actual audio clip; find Pitch in Clip View |
| Create audio track | Cmd+T |
| Create MIDI track | Cmd+Shift+T |
| Split selected clip at playhead/selection boundary | Cmd+E |
| Consolidate clips/selection | Cmd+J |
| Group selected tracks | Cmd+G |
| Duplicate selection | Cmd+D |
| Automation view | A (when computer MIDI keyboard is not intercepting it); or automation button |

An audio clip is not a MIDI note. Clip pitch is transposition of audio; MIDI note pitch changes the instrument's trigger. Clip gain, velocity, and channel fader are distinct.

Track Delay: expose the mixer/track delay controls via the View/mixer options appropriate to the Live version, then enter millisecond offsets. Clip fades and nudge operations in Arrangement are alternatives.

## Device search reference

| Purpose | Search |
|---|---|
| View frequency spectrum | Spectrum |
| Check pitch | Tuner |
| Filter/EQ | EQ Eight, Auto Filter |
| Control amplitude and stereo | Utility |
| Compression and kick-triggered ducking | Compressor, Glue Compressor |
| Drum punch/saturation | Drum Buss, Saturator, Erosion |
| Wetness and space | Reverb, Hybrid Reverb, Echo, Delay |
| Stereo modulation | Chorus-Ensemble, Auto Pan |
| Sample triggered by MIDI | Simpler |
| Bass/synth design | Wavetable, Operator, Drift |
| Pitch/formant processing | Auto Shift (if available in edition/version) |
| Final peak control | Limiter |

## Production template to build as we learn

- Kick on its own track.
- DRUMS: primary clap/snare, main hat, optional transient layer, supplemental hats, percussion, top loops, shaker, ride.
- BASS: main bass and optional supporting layer. Group sidechain can duck the layers together.
- SYNTHS: atmosphere, lead, one-shots.
- VOCALS: main vocal; optional parallel effect rack/returns.
- FX: risers, fills, downlifters.

Preload useful but bypassed devices (EQ, Utility, Filter, etc.) and add processing intentionally. Use group tracks for common effects without losing individual controls. Save custom presets and racks after testing; use Ableton's template save workflow for the current edition.

Audio effect racks can split the signal into parallel chains, dry and wet. Blend the wet chain and use true wet settings when needed to avoid duplicate dry paths or phase artifacts.

## Automation

Automating a parameter means drawing its values across time. Open Arrangement automation, choose the device and parameter (or interact with a control to reveal its envelope), add/edit breakpoints. The red rising line in the supplied Max Styler screenshot is SH-101 VCF FREQ automation: cutoff rises, then resets, likely increasing brightness. The displayed parameter number is plugin-specific; do not assume it is Hz. It is not audio volume automation.

Automation lock controls whether envelopes move with edits; verify after duplicating sections. Clip envelopes can automate/modulate clip behavior (e.g., MIDI pitch bend); distinguish this from Arrangement automation.

## Sampling and project management

A bounce is a rendered audio recording of a source, often with its processing. It can simplify playback and edits but loses individual editable parameters. Keep the original track when needed. Use Collect All and Save when moving a project, and check external plugin compatibility. Do not publish bought samples or projects in this repository.

Ableton Live Lite has track/device limitations; check official edition comparison before choosing a license. Ableton Note had a bundled Lite offer in earlier discussion; verify current offer and terms: https://help.ableton.com/hc/en-us/articles/6240279343772-Note-FAQ
