RotorHazard uses three different methods to generate audio from a web browser: audio file, generated waveform, and text-to-speech. In each case, the browser can decide whether or not to play the sound requested. Each browser has different rules about the exact circumstances in which audio is allowed to play, and may apply different rules to each audio type. If audio does not play, the reason is almost always that audio was prevented by your device.

## General Audio

* Using an alternate browser can provide a better experience. Firefox performs well.

* Interacting with the page by tapping on it after a page load, or pressing a button somewhere, can activate audio. iOS is the most strict about this.

* Prevent your device from going to sleep.

## Text to Speech

* In Chrome, text-to-speech seems to occasionally require internet connectivity. Connect your device to the internet, then connect to RotorHazard and activate any feature that reads out text. Text to speech should them function offline for some time.

* Ensure your device has text-to-speech voices installed.

## Signaling Tones

* If you are not hearing generated waveform tones (not speech), try enabling the "Use MP3 tones" option. This changes the audio processor and may provide better results for your specific browser/device combination. You will lose some differentiation in tones for different kinds of events.