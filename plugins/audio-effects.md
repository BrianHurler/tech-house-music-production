# Audio effects, ducking and analysis

All tools below have been discussed as part of the Ableton learning workflow. Unless otherwise marked, the listed devices are native Ableton tools. Named artist evidence refers only to our existing tutorial studies.

## EQ, dynamics and tone

| Tool | What it does | Common use | Documented artist use |
|---|---|---|---|
| EQ Eight | Adjusts selected regions of the frequency spectrum. | Remove troublesome resonance, balance a clap or vocal, create space around a bass. | Specific EQ Eight attribution not confirmed; [John Summit](../artist-studies/john-summit.md) discusses EQ/filtering generally. |
| [Pro-Q 3](https://www.fabfilter.com/downloads/pdf/help/ffproq3-manual.pdf) (FabFilter) | Third-party parametric EQ with up to 24 bands, optional dynamic bell/shelf bands, per-band M/S or L/R processing and spectrum comparison between instances. | Shape tone, identify overlaps, or attenuate an intermittent harsh band while leaving it alone when quiet. | [Westend](../artist-studies/westend.md): attributed from the user’s plugin list (December 30, 2026); routing and settings unverified. |
| [soothe2](https://oeksound.com/manuals/soothe2/) (oeksound) | Third-party dynamic resonance suppressor that analyzes audio and applies moving, frequency-specific attenuation. | Smooth shifting harsh resonances in cymbals, voices, synths or groups without cutting the entire frequency range constantly. | [Westend](../artist-studies/westend.md): user-reported usage (December 30, 2026); routing and settings unverified. |
| Auto Filter | Frequency-selective filtering with modulation/automation. | Low-pass a bass, high-pass during a build, animate brightness. | None documented specifically. |
| Compressor | Reduces level dynamically; external sidechain lets another track control the gain reduction. | Duck bass under the kick or control uneven dynamics. | [Max Styler](../artist-studies/max-styler.md): stock Compressor with kick sidechain visible. [John Summit](../artist-studies/john-summit.md): sidechain compression demonstrated. |
| Glue Compressor | Bus-style dynamics processing. | Gently unify drum or instrument groups. | None documented. |
| Drum Buss | Combines drum-oriented tone, transient, dynamics and saturation controls. | Add body or impact to grouped percussion. | [John Summit](../artist-studies/john-summit.md): drum processing. |
| Saturator | Adds nonlinear distortion and harmonics. | Help bass translate beyond sub-heavy speakers; add texture or fullness. | None documented specifically. |
| [Thermal](https://output.com/products/thermal) (Output) | Third-party interactive multistage distortion with frequency-band splitting, modulation and XY macro control. | Add harmonics, crunch or density to drums, percussion, upper bass and synths; selectively treat frequency ranges. | [Westend](../artist-studies/westend.md): user-reported use of “Overhead Slam” preset (Dec 29, 2026); track, routing and settings unverified. |
| Snapback (Cableguys / BT) | Third-party transient-triggered drum layering: a short pre-hit layer and/or aligned attack, body or texture sample. | Give soft hats a sharper onset, add weight to snares/claps, or make percussion feel more animated. | Westend: user-reported usage (Dec 29, 2026); exact video/link and settings pending verification. |
| Erosion | Adds selected noise or sine-modulated texture. | Add grit or air to percussion and synths. | None documented. |
| Utility | Gain, phase/stereo and width management. | Gain-match processing, mono-check, manage bass layers. | [Westend](../artist-studies/westend.md): mono utility in his bass rack. |
| LFO Tool (Xfer Records) | Third-party volume/filter modulation with editable LFO shapes. | Precision bass ducking shaped around the kick's duration. | [Westend](../artist-studies/westend.md): bass volume shaping. |
| [Kickstart 2](https://www.kickstart-plugin.com/) (Cableguys / Nicky Romero) | Third-party volume-curve ducking with sync, MIDI or audio triggering and optional low-band-only ducking. | Make space for the kick by lowering bass or other layers with a predictable curve. | [Westend](../artist-studies/westend.md): Kickstart for sustained/FX channels; Kickstart 2 for sidechaining per later user observation, precise channel/settings unverified. |
| [Duck 2](https://deviousmachines.com/product/duck2/) (Devious Machines) | Third-party volume shaping with editable envelopes, up to three independently shaped frequency bands and tempo/MIDI/audio/sidechain triggering. | Tight kick–bass separation, rhythmic gating and precise return of bass volume after a kick. | Evo/Zen World: user-reported usage December 30, 2026; exact tutorial, routing and settings unverified. |

Stock Compressor is a practical alternative to dedicated ducking tools, but a detector-driven compressor is not identical to a fixed volume curve. Check trigger availability, groove timing, and what happens when the kick stops. See [sidechaining and mixing](../mixing-mastering/mixing.md).

### FabFilter Pro-Q 3: static and dynamic EQ

[Pro-Q 3 manual](https://www.fabfilter.com/downloads/pdf/help/ffproq3-manual.pdf); current [Pro-Q 4 shop](https://www.fabfilter.com/shop/pro-q-4-equalizer-plug-in?currency=USD) ($199 checked December 30, 2026). Pro-Q 3 is the version noted in the artist study. Pro-Q 4 is a newer version; [FabFilter explains access to earlier license keys](https://prod.fabfilter.com/forum/topic/8169/q3-q4). Pro-Q's dynamic bands make level-dependent adjustments, unlike a fixed EQ cut. M/S processing can target frequencies in the center or sides. Comparing the spectra of instances can reveal possible kick/bass or synth/vocal frequency conflicts, but overlap alone is not a problem.

**Our test:** use the same original bass, hat or clap in EQ Eight and Pro-Q; compare a modest static cut at matched output loudness, then test a dynamic bell on an audible resonance that appears only on some hits. Do not indiscriminately notch everything in a busy spectrum. EQ Eight already supports essential static EQ and M/S; Pro-Q's added control and workflow must justify the price. Status: discussed, not confirmed purchased or tested.

### soothe2: adaptive resonance suppression

[Official soothe2 manual](https://oeksound.com/manuals/soothe2/); manufacturer currently offers [soothe3](https://oeksound.com/plugins/soothe2/) for $249, with [eligibility for a complementary soothe2 license](https://oeksound.com/support/complementary-soothe2-license-for-soothe3/) on a perpetual purchase (checked December 30, 2026). Unlike a manually selected Pro-Q 3 dynamic band, soothe2 analyzes the signal and can change the location of many cuts as resonances move. It is not the same as background-noise removal.

**Our test:** start with an original harsh cymbal, clap, synth or vocal at the default soft mode, focus the processing on the bothersome range, gradually raise depth and back off until the music retains its desired bite. Use delta monitoring to hear what is removed and compare bypass at matched perceived level. A bad source or excessive distortion should be improved upstream rather than hidden. EQ Eight or dynamic EQ may be sufficient for known resonances. Status: discussed, not confirmed purchased or tested.

### Kickstart 2: precise sidechain ducking

[Official product site](https://www.kickstart-plugin.com/) and [manual](https://downloads.cableguys.com/Nicky-Romero-Kickstart-2-Manual.pdf?v=2.0.8) (consulted December 29, 2026). Kickstart 2 sets a repeatable volume envelope rather than dynamically calculating gain reduction like a conventional compressor.

- **Sync:** repeats the selected curve at a tempo-synced interval. Convenient for straight four-on-the-floor kicks, but will keep ducking during kick-free sections unless bypassed or automated.
- **Audio:** routes the actual kick to the plugin sidechain so each hit triggers the curve. Useful for fills, breaks and irregular patterns. Audio mode introduces latency; allow DAW compensation and check timing.
- **MIDI:** triggers the curve on routed MIDI notes for deliberate manual control.
- Select a curve, adjust the timing to the kick tail and use Mix to control ducking depth. The optional low-band mode can spare upper bass harmonics.

**Our test:** put Kickstart 2 on the bass group if both layers need to make room for the same kick. In sync mode try a quarter-note cycle at 126 BPM (~476 ms between kicks), adjusting the return curve by ear; for changing patterns route the kick to the external sidechain and switch to Audio mode. Compare with the stock Compressor at similar perceived level and ducking depth. Status: discussed, not confirmed purchased or tested.

The version-specific Westend attribution comes from a later user observation, not proof of settings in the original tutorial. The manufacturer's site also features endorsements from David Guetta, Hardwell and Armin van Buuren; these are vendor-reported endorsements, not independently inspected project sessions.

### Duck 2: multiband volume shaping

[Official product page](https://deviousmachines.com/product/duck2/) and [manual](https://deviousmachines.com/manuals/duck2/html/index.html) (checked December 30, 2026; $39.99 regular). Duck 2 lets us draw precise volume curves independently across up to three bands instead of relying on a conventional compressor's detector. Trigger from the actual kick sidechain, MIDI, input transients or tempo. Compare with Kickstart 2 rather than treating both as mandatory purchases.

**Our test:** place Duck 2 on an original two-layer bass group, create room under the kick, and compare whole-band vs low-band ducking at matched perceived level. Watch the spectrum and waveform, but listen to the return of bass energy and the groove. Status: discussed; purchase/testing not confirmed.

### Thermal: controlled distortion and drum character

[Official Output product page](https://output.com/products/thermal) (consulted December 29, 2026; $75 sale / $149 regular). Thermal is a multistage distortion processor that can split processing by frequency range. It can add harmonics and texture, alter dynamics and create evolving color through its XY controls and modulation, rather than simply raise a track's level.

**Westend preset to audition:** “Overhead Slam” (user-reported spelling and usage). Its name suggests a drum/overhead-oriented aggressive character; the precise preset behavior and Westend's routing or modifications are unverified.

**Our test:** audition the preset on an original hat/percussion group or clap layer, then on a separate upper bass layer if appropriate. Reduce the wet blend as needed, match output loudness with the bypassed signal, and listen for sharper or denser perceived drum impact without brittle highs, flattened transients or muddy low end. Compare with Ableton Saturator and Drum Buss; preserve the clean kick/sub instead of distorting everything by default. Status: discussed, not confirmed purchased or tested.

### Snapback: adding new drum material rather than just reshaping it

[Manufacturer manual](https://downloads.cableguys.com/Cableguys-Snapback-Manual.pdf?v=1.1) (consulted December 29, 2026). Snapback detects drum transients and triggers supplemental samples. Its distinct sections can work independently:

- **Snapback:** a brief reversed or anticipatory texture immediately before the original hit, creating a sense of motion.
- **Transient:** a sample aligned with the hit to add attack, body, a tail or texture.

This is not just EQ or a transient shaper: it introduces additional audio. It is especially relevant to our discussion of Westend's soft open-hat onset, layering a short closed hat, clap texture and fuller, more natural snares. That earlier lesson does not establish he used Snapback for those particular examples.

**Our test:** insert on a single original drum track, audition the Transient layer first, reduce layer volume, compare at matched loudness, then audition a short pre-hit layer. Check phase/polarity, timing and unnecessary low end, particularly on kicks. Manual Ableton layering with separate sample tracks is a stock alternative, but aligning pre-hit and transient samples takes more effort. Status: discussed, not confirmed purchased or tested.

## Vocal and spatial effects

| Tool | What it does | Common use | Artist usage / evidence |
|---|---|---|---|
| [NS1 Noise Suppressor](https://www.waves.com/plugins/ns1-noise-suppressor) (Waves) | Third-party adaptive, single-fader background-noise suppression intended for voice. | Clean unwanted background noise from a noisy vocal or spoken recording before other vocal effects. | [Westend](../artist-studies/westend.md): user-reported usage (December 30, 2026); routing and settings unverified. |
| Auto Shift | Real-time pitch correction and vocal pitch/formant processing. | Creative or corrective vocal treatment when compatible with the Live edition/version. | None documented. |
| Auto-Tune (Antares) | Third-party pitch-correction product family. | Correct or stylize sung notes; choose the appropriate product/mode for formant controls. | None documented; discussed as a possible class of vocal tool, not a selected purchase. |
| Delay / Echo | Repeats a signal with controllable timing, feedback and tone. | Slap, rhythmic vocal throws, one-word repeats and fading tails. | [Westend](../artist-studies/westend.md): parallel short and long delays; exact device names not established. |
| [EchoBoy](https://www.soundtoys.com/product/echoboy/) (Soundtoys) | Third-party delay with modeled vintage echo tones, tempo sync, groove/feel adjustments, filtering and saturation. | Color vocal repeats, add hypnotic rhythmic movement to synths, and create delay throws. | [Westend](../artist-studies/westend.md): user-reported usage and preference for a preset called “Galaxy” (Dec 29, 2026); exact preset spelling/location, track and other settings unverified. |
| Reverb / Hybrid Reverb | Simulates reflected space and a decay tail. | Depth and atmosphere; use returns to preserve a focused dry transient. | [Westend](../artist-studies/westend.md): reverb in parallel vocal effects; exact device not established. |
| ValhallaRoom (Valhalla DSP) | Third-party true-stereo algorithmic reverb; ranges from small rooms to spacious, darker or modulated tails. | Create natural drum depth, atmospheric vocals and synth space; control early/late balance, decay and mix. | [Westend](../artist-studies/westend.md): user-reported usage (Dec 29, 2026); exact patch, track and settings unverified. |
| [Ozone Imager](https://izotope.com/products/ozone-imager) (iZotope) | Free third-party standalone stereo imaging effect, with width control, Stereoize processing and vectorscopes. | Widen or narrow existing stereo percussion, synths and vocals; generate stereo width from mono with Stereoize; inspect stereo balance. | [Westend](../artist-studies/westend.md): user-reported usage (December 29, 2026); edition, track and settings unverified. |
| Chorus-Ensemble | Modulated delay-based thickening and stereo movement. | Wider supporting textures. | None documented. |
| Auto Pan | Automates amplitude/panning movement. | Rhythmic stereo motion or tremolo-style modulation. | None documented. |
| Flanger | Modulated short-delay comb filtering. | Moving texture, often better blended with a dry vocal. | [Westend](../artist-studies/westend.md): flanging in a parallel rack; exact plugin not established. |
| [Endless Smile](https://tailorednoise-downloads.com/DadaLifePurchase.php) (Dada Life / Tailored Noise) | Third-party macro multi-effect with one intensity control and preconfigured build-up chains. | Automate musical tension and transition motion with combinations of filtering, delay, reverb, distortion and modulation. | [Westend](../artist-studies/westend.md): user-reported usage (Dec 29, 2026); exact mode, track and settings unverified. |
| [Infiltrator 2](https://deviousmachines.com/product/infiltrator/) (Devious Machines) | Third-party sequenced multi-effects processor combining filters, distortion, pitch, rhythmic modulation, delay, reverb and spectral effects. | Rapidly design animated synth layers, effect throws, fills and transitions without many separate devices. | [Westend](../artist-studies/westend.md): user-confirmed usage (Dec 29, 2026); exact version, tutorial and settings pending verification. |

### NS1: background-noise cleanup

[Waves product page](https://www.waves.com/plugins/ns1-noise-suppressor) and [Sweetwater price](https://www.sweetwater.com/store/detail/NS1NoiseSup--waves-ns1-noise-suppressor-plug-in) ($29.99 checked December 30, 2026). NS1 automatically adapts its noise reduction to the signal and is designed for voice, not stereo widening, resonance suppression or creative synthesis.

**Our test:** if a self-recorded spoken hook has audible room hiss or steady background noise, use NS1 early in its chain before compression, distortion, delay and reverb. Move the fader gently while listening for unnatural syllables or pumping; bypass at matched loudness. Clean sample-library vocals may need no denoising. Ableton clip fades and Gate can clean spaces between phrases, and EQ Eight can filter rumble, but these are not direct equivalents for separating noise underneath speech. Status: discussed, not confirmed purchased or tested.

### Ozone Imager: stereo width and monitoring

[Official iZotope product page](https://izotope.com/products/ozone-imager) (consulted December 29, 2026). The standalone version is free and has a width control, two Stereoize modes for synthesizing stereo from mono or narrow sources, and vectorscope views for observing the image. The full Ozone suite's Imager module can offer multiband control; do not assume the free standalone has the same features or that Westend used a particular edition.

**Our test:** use on an original stereo clap or hat; increase width modestly, compare at matched perceived loudness, and observe the vectorscope. On a mono layer try Stereoize II at a restrained setting. Place Utility after the plugin and switch to mono to check for lost punch, hollowness or cancellation. Keep kick and deep sub focused; widen selected percussion and upper synth layers rather than the whole mix by default. Utility is the stock alternative for widening/narrowing existing stereo signals; a dual-channel delay or chorus can generate a stereo impression but is not identical to Stereoize. Status: discussed, not confirmed downloaded or tested.

### EchoBoy: vintage-flavored rhythmic delay

[Official Soundtoys overview](https://www.soundtoys.com/product/echoboy/) (consulted December 29, 2026). EchoBoy combines configurable delay timing and feedback with many echo color styles inspired by analog/tape equipment. Groove and feel adjustments let repeats interact with the rhythm rather than simply repeating identically on-grid. Westend likes a preset reported by the user as “Galaxy”; this is a useful audition note, not independently verified preset metadata or a reconstruction of his effect chain.

**Our test:** send an original single-word vocal or short synth stab to EchoBoy and audition the reported preset if present. Compare with Ableton Echo at the same delay rate, approximate wet/dry balance, feedback and perceived level. Listen for warmth, decay, stereo feel and rhythmic placement. Keep the dry vocal clear; automate sends for a deliberate throw and avoid runaway feedback. Status: discussed, not confirmed purchased or tested.

### ValhallaRoom: controlled space and darker reverb tails

[Product description and price listing](https://www.kvraudio.com/product/valhallaroom-by-valhalla-dsp/details) and [price tracker](https://plugin.watch/products/valhalla-dsp/valhalla-room) (retrieved December 29, 2026); the direct vendor page was not accessible during price research. ValhallaRoom creates spatial reflections and decays with different algorithmic room/ambience modes. It is more focused on reverb than broad multi-effects tools.

**Our test:** use one original clap or snare and a short room send, high-pass unnecessary reverb low end, and compare the tail with stock Reverb or Hybrid Reverb at matched levels. Then audition a darker, longer vocal or synth send, maintaining a clear dry transient. Do not assume Westend uses these illustrative settings. Status: discussed, not confirmed purchased or tested.

### Endless Smile: one-knob build-up effects

[Purchase page](https://tailorednoise-downloads.com/DadaLifePurchase.php) and [product description](https://www.kvraudio.com/product/endless-smile-by-dada-life) (retrieved December 29, 2026). Endless Smile combines several effects into preset intensity curves; turning the control changes musical tension and texture. A common experimental use is to automate its intensity up before a transition and back down when the next section arrives.

**Our test:** add it to an original supporting synth or FX group, automate a small rise across a build, reset the control on the next section, and check the impact and intelligibility against a stock Audio Effect Rack with filter, delay and reverb macros. Avoid indiscriminately washing out the kick/sub, and do not assume every transition needs this effect. It overlaps with Infiltrator in creative workflow but is more purpose-built for rapid build-ups. Status: discussed, not confirmed purchased or tested.

### Infiltrator 2: evolving creative multi-effects

[Official product overview](https://deviousmachines.com/product/infiltrator/) (consulted December 29, 2026). The current cataloged product can chain up to ten effect modules from a library of 54. Its step sequencer can enable combinations of effects rhythmically, while envelopes and macros vary parameters over time. It processes existing audio rather than creating the original MIDI or bass sound.

**Our test:** start with an original synth stab, bass upper layer or vocal one-shot and an otherwise stable groove. Experiment with one filter or rhythmic modulation module, then a brief delay/pitch effect for the end of a phrase. Compare against an Ableton rack using Auto Filter, Auto Pan, Echo, and automation at a matched level. Keep the dry kick/deep sub stable; elaborate processing is optional and should create meaningful variation rather than distract from the groove. Status: discussed, not confirmed purchased or tested. We are documenting Infiltrator 2 as the presently described product; Westend uses Infiltrator per the user's follow-up observation; the original demonstration, exact version and settings remain unverified.

For a dramatic wet vocal, use an echo/reverb return or effect rack rather than sacrificing all direct clarity. Formant adjustment changes perceived vocal timbre and differs from pitch transposition. See [vocal production](../vocals/vocal-production.md).

## Metering and analysis

| Tool | What it does | Common use | Artist usage |
|---|---|---|---|
| Spectrum (Ableton) | FFT frequency-spectrum display. | Compare low-end balance, see harmonics and diagnose potential resonances. | None documented specifically. |
| Tuner (Ableton) | Estimates pitch in sufficiently tonal audio. | Check synth note or pitched percussion; kick transients do not always have a stable pitch. | [Westend](../artist-studies/westend.md): bass rack. |
| [SPAN](https://www.voxengo.com/product/span/) (Voxengo) | Third-party free spectrum analyzer. | Inspect kick/sub frequency content and broad mix balance. | [Westend](../artist-studies/westend.md): kick tuning inspection. |
| [VISION 4X](https://www.pluginboutique.com/products/9301-VISION-4X) (Excite Audio) | Third-party real-time spectrogram, spectrum/bar graph, waveform and phase-correlation meter; developed with NOISIA. | Inspect frequency energy over time, pitch decay, harmonic structure, transient/tail length and stereo phase. | Evo/Zen World: identified from the supplied screenshot (December 30, 2026), showing the spectrogram above the waveform; exact audio source, mode and settings unverified. |

### VISION 4X: seeing sound over time

[Product overview and price](https://www.pluginboutique.com/products/9301-VISION-4X) ($49 sale / $89 regular, checked December 30, 2026). A spectrogram puts time on the horizontal axis and frequency on the vertical one; color intensity represents relative energy under the selected scale. A descending bright trail can represent a pitch sweep, while a sustained horizontal band can indicate a stable frequency. The waveform below measures instantaneous amplitude, not frequency. Unlike EQ, the analyzer does not change the signal.

**Our test:** look at an original kick, then a bass, separately and together, with the analyzer on the corresponding tracks/group. Observe the kick's pitch and decay, the bass's harmonics and when the bass returns after ducking. Use the waveform to check tails and transient timing; confirm improvements by ear in the full groove. Try free [JadeSpectrogram2](https://github.com/JoergBitzer/JadeSpectrogram2) or [Visu](https://www.tritik.com/product/visu/) before purchasing; SPAN complements them with spectrum and correlation readings. Status: discussed, not confirmed purchased or tested.

A spectrum display is evidence about frequency content, not a verdict on sound quality. Use ears, matched levels, and the full groove. Stock first; external purchases must solve a specific problem.
