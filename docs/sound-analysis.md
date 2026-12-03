# Microwave Chime Detection and Sound Analysis

## The problem

We started by recording different household alerts. We tried using frequency alone to spot the microwave beep. On a recording with only hand claps, that first version triggered at about 5.504 s and 9.088 s.

![Doorbell and smoke-alarm test recordings](../images/audio/doorbell-and-smoke-detector-spectrogram.png)

The recordings also showed why one detection rule would not work for every sound:

| Sound | What we observed |
| --- | --- |
| Microwave | A repeated tone near 2,050 Hz |
| Doorbell | A changing sequence of tones, roughly 608 / 455 / 385 / 455 / 608 Hz |
| Smoke-alarm test signal | Repeated bursts near 2.8 kHz, with longer onset spacing |

The working offline detector test focuses on the microwave. We have not built separate working detectors for the other two sound patterns yet.

## Goertzel experiment

We used a Goertzel-based narrowband measurement and added checks for tone purity and the timing of three beeps. The development settings were:

| Setting | Value |
| --- | --- |
| Audio sampling rate | 16,000 Hz, mono |
| Frame/window | 1,024 samples, Hann window |
| Hop | 160 samples (10 ms) |
| Target frequency | 2,050 Hz |
| Tone threshold | −55 dBFS |
| Minimum tonal purity | 0.60 |
| Beep length | 0.22–0.85 s |
| Three-beep onset gaps | 0.50–0.95 s |

The recorded-audio preprocessing included an offline Butterworth bandpass. Real-time filtering on the ESP32 will be a separate implementation.

## Development recordings

| Recording | Expected alerts | Reported alerts |
| --- | ---: | ---: |
| `microwave_1.wav` | 1 | 1 |
| `microwave_2.wav` | 1 | 1 |
| `microwave_clap.wav` | 1 | 1 |
| `claps_only.wav` | 0 | 0 |

On these four recordings, we got the expected alert count in every case. We still need to upload the original notebook and WAV files so others can rerun the test, and we’ll test more recordings when the board is running.

## Next experiments

When we move to the ESP32, we need to select an actual ADC rate, use causal frame processing, decide which LED represents each sound and test recordings at different distances and background-noise levels. The doorbell and smoke-test signals will need separate frequency and timing logic.

### Original files to upload later

```text
software/goertzel/microwave_detector.ipynb
software/goertzel/recordings/microwave_1.wav
software/goertzel/recordings/microwave_2.wav
software/goertzel/recordings/microwave_clap.wav
software/goertzel/recordings/claps_only.wav
```

We’re planning to use these paths for the original files.
