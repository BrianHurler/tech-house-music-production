# Mixing, sidechaining and mastering

## Mix in context

Mixing balances and shapes individual sounds; mastering prepares the completed stereo mix. Good sample selection, envelopes, arrangement, level balance and headroom often solve issues more effectively than stacking processors. Mix as you go to keep the loop sounding plausible, but revisit with fresh ears.

- Start with kick and bass, then main percussion and vocal. Bring new tracks in at useful levels rather than waiting until the end.
- EQ to reduce unwanted resonance or masking, not to remove all mids/highs from every bass by rule.
- Two low-frequency sources can sum constructively or destructively depending on phase and timing, as well as mask one another perceptually. Check the result by ear plus meters/Spectrum.
- Keep kick and deep sub stable in mono; wider high layers and stereo ambience can be useful. Test mono compatibility; avoid rigid numerical width targets.
- A/B at matched perceived loudness.

## Kick-triggered sidechain, stock Ableton

Group two bass tracks if both should duck together. Search Compressor and put it on the group. Expand sidechain controls, enable external sidechain, choose the kick track (usually Post FX as a starting point). Use a fast attack and release that recovers musically before the next desired bass hit. Ratio/threshold govern depth; adjust so the bass yields to the kick without unnecessary pumping. Try ~1–5 ms attack and ~50–150 ms release as an experiment, not universal settings.

[Kickstart 2](../plugins/audio-effects.md#kickstart-2-precise-sidechain-ducking) / LFO Tool are third-party alternatives that use designed volume shapes; trigger/sync depends on the plugin. Westend likes controlling when the bass returns relative to kick length. When using a periodic shape, make sure it behaves as intended during kick breaks.

## Drum bus and parallel processing

Drum Buss adds transient shaping/saturation; Glue Compressor can gently control grouped drum dynamics. Use little processing at first. Parallel chains blend processed and original signals; gain-match and avoid unintended duplication. Reverb/delay returns allow multiple tracks to share space.

## Artist mastering observation (Max Styler)

In the user-discussed DJ Mag tutorial, Styler describes a simple master chain and says he likes working into it:
1. UAD Dangerous EQ: remove unwanted very low-frequency content.
2. Sonnox Oxford Inflator: perceived fullness/harmonic character.
3. Pultec EQ: modest high-frequency boost near 8 kHz.
4. UAD Precision Maximizer: final perceived loudness boost.

The low cut's precise frequency was not provided: a previously discussed 20–30 Hz example was illustrative. He has expressed preference for his own resulting sound over some third-party masters; that is not a prescription for all artists.

Stock Ableton experiments: EQ Eight, Saturator, another EQ Eight, and Limiter can serve comparable broad roles; they are not identical emulations. Avoid automatic low cuts that remove useful fundamental, or stacking loudness processors without listening and checking peaks. Monitor gain reduction, headroom, artifacts and translation; compare against a reference at matched loudness. Mix into a master chain only if you understand and maintain controlled levels.

A pre-master bounce is a stereo export intended for mastering, usually without unnecessary final limiting if requested by the mastering engineer. A finished master is intended for distribution. Ask about format and headroom specifications rather than assuming a fixed target.

## Engineer reference directory

See the [ranked mixing and mastering engineer watchlist](engineers.md) for relevant release credits, learning sources, and future hiring candidates.
