# Basic-EQ

A real-time stereo parametric equalizer audio plugin built in C++20 using the [JUCE](https://juce.com/) DSP framework and CMake, built for the purpose of learning and getting comfortable with JUCE, C++ and DSP math/concepts.

## Overview

`Basic-EQ` models a stereo signal chain split into dedicated `leftChain` and `rightChain` `MonoChain` instances, each composed of a 4-stage `CutoffChain` for low-cut filtering, a parametric `Peak` IIR filter stage, and a 4-stage `CutoffChain` for high-cut filtering[cite: 2, 3]. Filter coefficients are dynamically updated from `juce::AudioProcessorValueTreeState` (`apvts`) parameters during audio processing, and plugin state is serialized via `juce::ValueTree`.

## Features

- **Low-Cut Filter (`Lowcut`):** High-order Butterworth high-pass filter (`designIIRHighpassHighOrderButterworthMethod`) with configurable cutoff frequency (`20 Hz – 20,000 Hz`, skew `0.25`, default `20 Hz`) and selectable slope (`6 – 48 dB/oct` in `6 dB/oct` steps, default `24 dB/oct`), dynamically bypassing unused biquad stages across up to 4 filter slots.
- **Parametric Peak Filter (`Peak`):** Single-band IIR peak filter (`makePeakFilter`) with adjustable center frequency (`20 Hz – 20,000 Hz`, skew `0.25`, default `750 Hz`), gain (`-24 dB – +24 dB` in `0.2 dB` steps, default `0 dB`), and quality factor (`0.1 – 10.0` in `0.05` steps, default `1.0`).
- **High-Cut Filter (`Highcut`):** High-order Butterworth low-pass filter (`designIIRLowpassHighOrderButterworthMethod`) with configurable cutoff frequency (`20 Hz – 20,000 Hz`, skew `0.25`, default `20,000 Hz`) and selectable slope (`6 – 48 dB/oct` in `6 dB/oct` steps, default `24 dB/oct`).
- **State Persistence:** Saves and restores `apvts` state through `getStateInformation` and `setStateInformation` using `juce::ValueTree` serialization.
- **Target Formats:** Configured via `juce_add_plugin` to build **VST3**, **AU**, and **Standalone** targets (`COPY_PLUGIN_AFTER_BUILD` is set to `FALSE` by default).

## Parameters (`ParamIds`)

| Parameter ID | Display Name | Range / Step | Default |
| :--- | :--- | :--- | :--- |
| `lowcutFreq` | Lowcut Frequency | `20` – `20000` (step `1`, skew `0.25`) | `20` |
| `lowcutSlope` | Lowcut Slope | `6` – `48` `dB/oct` (step `6`) | `24` |
| `peakFreq` | Peak Frequency | `20` – `20000` (step `1`, skew `0.25`) | `750` |
| `peakGain` | Peak Gain | `-24` – `24` `dB` (step `0.2`) | `0` |
| `peakQuality` | Peak Q | `0.1` – `10` (step `0.05`) | `1` |
| `highcutFreq` | Highcut Frequency | `20` – `20000` (step `1`, skew `0.25`) | `20000` |
| `highcutSlope` | Highcut Slope | `6` – `48` `dB/oct` (step `6`) | `24` |

## Project Structure

```text
Basic-EQ/
├── CMakeLists.txt            # C++20 configuration, CPM v0.34.0 JUCE fetch, and plugin target setup
├── Source/
│   ├── PluginProcessor.h     # ChainSettings, ParamIds, MonoChain aliases, and SimpleEQProcessor
│   ├── PluginProcessor.cpp   # DSP preparation, processBlock, filter updates, APVTS layout & state
│   ├── PluginEditor.h        # Custom editor declaration (SimpleEQProcessorEditor)
│   └── PluginEditor.cpp      # Editor implementation
└── README.md
```

## Prerequisites

- **C++20 Compiler:** AppleClang (macOS), MSVC (Windows), or Clang/GCC (Linux).
- **CMake:** Version `3.24` or newer.
- CPM (`0.34.0`), download off `CPM.cmake` if not already present in the build directory and fetches `juce-framework/JUCE` (`origin/master`).
- **CMake:** For building targets (`CMAKE_XCODE_GENERATE_SCHEME` is set to `OFF` in `CMakeLists.txt`)

## Building the Project

```bash
git clone [https://github.com/bhtkaushal/Basic-EQ.git](https://github.com/bhtkaushal/Basic-EQ.git)
cd Basic-EQ
cmake -B build -G Ninja
cmake --build build
