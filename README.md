## Adaptive noise Gate
An adaptive noise Gate made as a project to learn JUCE library for c++, specifically to practice creating real-time audio plugins.

# Project info

Audio plugin (VST3 / Standalone) written in C++ using **JUCE** framework. Project implements a semi-intelligent noise gate with an *Adaptive Threshold*, that approximates current level of background noise in real-time, and adjusts the threshold, automating the process, and allowing for dynamic changes in speaking volume, so that they are audible.
---

## Functionality

* **Adaptive Threshold:** Automatically tracks the *Noise Floor*, and dynamically sets the threshold above it by `Noise Margin`.
* **Manual mode:** Classic static noise gate with set `Threshold` modifiable by the user, and hysteresis to avoid chattering of the gate.
* **Full envelope control:** Ability to regulate the time of **Attack**, **Hold**, **Release**, and the maximal level of muting (**Range**).
* **Real-time Visualisation:** Real-time graphs look cool, so the latest history of the envelope of the signal, as well as the threshold level are displayed in a window, with the envelope lighting up in green if currently the signal is above the threshold.
* **Audio thread security (Lock-free UI):** Communication between GUI and the DSP thread is realized with `std::atomic` without blocking the audio buffer.

---

## Plugin Parameters

| Parameter | Range | Default | Info |
| :--- | :--- | :--- | :--- |
| **Bypass** | On / Off | `Off` | Skips signal processing (For checking your device). |
| **Adaptive Gate** | On / Off | `Off` | Switchess between the static `Threshold`, and the adaptive one (`Noise Floor + Noise Margin`). |
| **Threshold** | `-80.0` – `0.0 dB` | `-45.0 dB` | Signal threshold for the manual mode. |
| **Noise Margin** | `1.0` – `20.0 dB` | `8.0 dB` | A margin (in dB) above the estimated background noise, for when the adaptive gate opens. |
| **Attack** | `0.1` – `100.0 ms` | `5.0 ms` | The time to fully open the gate after exceeding the threshold. |
| **Hold** | `0.0` – `500.0 ms` | `100.0 ms` | Time to hold the gate open after the signal drops below the threshold. |
| **Release** | `10.0` – `2000.0 ms` | `180.0 ms` | Time of release (smooth muting of the signal, after it drops below the threshold) *Hold*. |
| **Range** | `0.0` – `80.0 dB` | `35.0 dB` | Maximal level of signal muting when the gate is closed. |

---
## How to run the program
Currently the .exe file sits in the main directory of the repo, and it's the standalone version. To use the plugin as a VST3, you would need a JUCE(v.8+), and C++17 or above (unless some code will be deprecated).

# Standalone
To use it for voice calls you need a *virtual cable*, I use vb cable, which seems to work on pretty much every commonly used OS.
1. Download the .exe file, or compile it yourself using Projucer.
2. Run it - you're basically done, the plugin works.
3. To use it in a *voice call* go to options -> input - your microphone; -> output - vb cable, or your own virtual audio cable
4. Remember to uncheck the "mute audio input to avoid feedback loop" box
5. Set the cable as your output in the paltform you use for communication.
6. Adjust the sample rate, and buffer size to minimize latency


# VST3
1. Load the Adaptive_noise_gate.vst3 file on the input path (If it's not included in the current version files, You need to compile it using Projucer).
2. Set audio input host to the microphone, and the output to vb cable.


## DSP Architecture (Overview)

1. **Envelope Detector:** Calculates the RMS level for the current audio buffer, converts it to the decibel scale, and smooths it using a one-pole IIR filter (`detectorTimeMs = 20 ms`).
2. **Noise Floor Estimation:** Whenever the signal envelope drops below the current estimated noise floor, the floor updates instantaneously downward; when the signal rises, the noise floor adapts slowly upward (`noiseTimeSec = 2.0 s`).
3. **Gate State Machine:** A 5-state finite state machine (`Closed` → `Attack` → `Open` → `Hold` → `Release`) featuring `3.0 dB` hysteresis and per-sample gain smoothing to eliminate audible clicks and pops during state transitions.
