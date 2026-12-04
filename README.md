# Virtual Theremin

**v1.2** — a playable theremin in a single HTML file.

**Live:** https://droogia.github.io/virtual-theremin/

Open `index.html` in Chrome or Edge (locally or via GitHub Pages) and play with the mouse, a pen tablet, a touchscreen or your hands in front of the webcam.

## Inputs

a) **Mouse / Pen / Touch**
   - left–right = pitch, up–down = volume (top = loud)
   - hold the button (or touch the pen) to play; *Hover play* plays without holding
   - with a pen tablet, *Pen pressure = volume* uses the pressure instead of the height
   - uses `pointerrawupdate` events when available, for the lowest input latency

b) **Camera** (MediaPipe Hand Landmarker, loaded from CDN on first use)
   - pitch hand (right side of the mirrored picture) moves left–right inside the note zone
   - volume hand: raise = louder, below the "vol 0" line = silent
   - pinch thumb + index on the volume hand = instant mute (staccato)
   - *One-hand mode*: fixed volume, pitch hand only
   - *Set low end / Set high end*: 3-second calibration of the pitch zone to your arm's reach
   - expect roughly 60–120 ms of extra latency compared with the mouse; a 60 fps webcam helps

## Playability aids

a) **One Euro filter** on pitch and volume: removes jitter when the hand is still but stays responsive when it moves, so hand vibrato survives
   - *Jitter smoothing* (min cutoff): lower = smoother, laggier
   - *Responsiveness* (beta): higher = less lag on fast movements

b) **Linear note spacing**: every semitone has the same width (unlike a real theremin)

c) **Continuous mode / soft pitch correction**
   - *Continuous mode* (default on): no quantization at all, pure theremin glide
   - untick it to enable the correction below
   - *Amount*: 0 % = pure theremin, 100 % = keyboard in the air
   - pulls toward the nearest scale note only while the hand is (nearly) still; movements faster than the *Glide threshold* stay free glides
   - *Retune speed*: how fast the pull acts
   - *Scale* and *Key* choose the target notes (also highlighted in the note grid)

d) **Visual feedback**: note grid on the playing area, big note name with cents meter, 6-second pitch trail (green = played, amber = before correction)

## Chord & drone

a) **Chord mode**: three notes, the melody note is the root and the chord glides with it
   - *Major* (4 + 3 semitones), *Minor* (3 + 4), or *Auto*: major or minor, whichever third fits the selected scale
   - also sent over MIDI (three notes sharing the pitch bend)

b) **Drone mode**: a sustained note (plus an optional fifth) under the melody
   - *Drone note*: follows the key or a fixed note; *Drone octave*; *Add the fifth*
   - Camera: the right (pitch) hand's **height** sets the drone volume, between the amber lines, up to *Drone level*; left–right still plays the melody
   - Mouse / pen: the drone plays steadily at *Drone level*
   - internal sound only (not sent over MIDI)

## Sound

a) **Instrument**
   - *Theremin*: classic, bright
   - *Instruments* (synthesized, no samples):
     - **Sax** — rich harmonics, two formant resonances, breath noise, gets brighter when played louder
     - **Violin** — bowed-string (sawtooth) spectrum, body and bridge resonances, bow noise, gets brighter when played louder
     - **Pipe organ** — principal stops (8', 4', 2 2/3', 2', …) with a slow pipe attack
     - **Flute** — almost pure tone with soft harmonics and breath noise
   - *Basic waveforms*: sine, triangle, sawtooth, square
   - the drone uses the same instrument

b) Drive (waveshaper with even harmonics), brightness (low-pass), voice formant, auto vibrato, reverb, delay, master with a limiter.

Tip: sax, violin and flute come alive with vibrato — shake the pitch hand, or use *Auto vibrato* (about 15–25 cents, 5–6 Hz).

## MIDI out

Web MIDI: one note plus 14-bit pitch bend, so the glide is continuous on the synth.

- set the synth's pitch-bend range to the same value (±2 / 12 / 24 / 48 semitones), or try *Send bend range (RPN)*
- a new note is triggered (legato) only when the pitch leaves the bend range
- volume optionally sent as CC7 / CC11 / CC2 / CC74
- *Also play the internal sound* can be turned off to hear only the synth

## Keys

- **Esc** — panic (all sound off, MIDI all notes off)

## Notes

- Settings are saved in the browser's local storage.
- Camera and MIDI need a secure context: `file://` and GitHub Pages (https) both work in Chrome/Edge.

## Version history

- **v1.2** — Waveform becomes Instrument: added Sax, Violin, Pipe organ and Flute.
- **v1.1** — continuous mode checkbox, chord mode (major / minor / auto), drone mode controlled by the right hand's height.
- **v1.0** — first release: mouse/pen/touch and webcam input, One Euro smoothing, soft pitch correction with scales, note grid, cents meter, pitch trail, theremin sound engine, MIDI out with pitch bend.
