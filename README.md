# Reality Mixer α

Web prototype: turns real signals your senses miss into sound and pictures, live.

- **УЛЬТРА** — near-ultrasound 17–24 kHz from the microphone, shifted down into hearing range
- **ГУЛ** — deep room hum 20–150 Hz, shifted up
- **ВИБРО** — vibration from the accelerometer
- **СВЕТ** — mains flicker of lamps seen by the camera, shown as yellow spots

Everything is processed in real time; nothing is recorded or sent anywhere.

Open on iPhone in Safari: https://msworksus.github.io/reality-mixer/ — use headphones, start with phone volume at about a third.

Hearing safety: limiter and soft clip with a fixed ceiling, 2-second fade-in, STOP button, automatic duck on feedback.

Magnetometer, barometer and Bluetooth channels need the native Swift version.

## Credits

Instrument sounds: FluidR3 GM SoundFont by Frank Wen, licensed CC BY 3.0, rendered to MP3 by Benjamin Gleitzman's midi-js-soundfonts (https://github.com/gleitz/midi-js-soundfonts). Loaded on demand from gleitz.github.io.
