# Fusioclone

### Analog-inspired stereo processing for mixing and mastering

**Version:** 1.0.0  
**Developer:** Andrea Bardi  
**Platform:** Windows x64  
**Formats:** VST3 · Standalone  
**License:** GNU AGPL v3.0

---

## Overview

Fusioclone is a free and open-source stereo audio processor inspired by the
sound, workflow and controls of the SSL Fusion analog hardware processor.

Designed for mixing, mastering and live performance, Fusioclone combines
harmonic saturation, tonal shaping, high-frequency compression, stereo
enhancement and transformer coloration in a single virtual rack unit.

The processing engine is developed in C++20 using the JUCE framework,
with particular attention to real-time performance, signal integrity and
musical responsiveness.

Fusioclone is an independent implementation. It is not affiliated with,
endorsed by or sponsored by Solid State Logic.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Processing Modules](#processing-modules)
- [Global Controls](#global-controls)
- [Insert Routing](#insert-routing)
- [MIDI Learn](#midi-learn)
- [Presets](#presets)
- [Oversampling](#oversampling)
- [Suggested Settings](#suggested-settings)
- [Technical Specifications](#technical-specifications)
- [Validation and Testing](#validation-and-testing)
- [Building from Source](#building-from-source)
- [License and Disclaimer](#license-and-disclaimer)

---

## Features

- Five independently switchable processing modules
- Analog-inspired nonlinear DSP
- Stereo and Mid/Side processing
- Switchable high-pass filter
- Stereo Listen Mic Compressor mode
- External stereo Insert Send and Return
- Red and White bypass modes
- Adjustable oversampling
- MIDI Learn functionality
- Factory and user presets
- Resizable graphical interface
- Input and output metering
- DAW parameter automation
- Standalone application
- VST3 plugin format

---

## Installation

### Windows

1. Download `Fusioclone-1.0.0-Win64-Setup.exe`.
2. Close all running DAWs and audio hosts.
3. Run the installer with administrator privileges.
4. Follow the installation instructions.
5. Launch your DAW and rescan VST3 plugins.
6. Locate **Fusioclone** under **Andrea Bardi**.

### Installation Paths

| Component | Location |
|---|---|
| VST3 | `C:\Program Files\Common Files\VST3\Fusioclone.vst3` |
| Standalone | `C:\Program Files\Fusioclone` |
| Source Code | `C:\Program Files\Fusioclone\Source` |

The installer is currently unsigned. Windows SmartScreen may display
a security notification.

The Microsoft Visual C++ v14 x64 Redistributable may be required.

### Uninstallation

Open **Windows Settings → Apps → Installed Apps**, select Fusioclone
and choose **Uninstall**.

---

## Processing Modules

### 1. Vintage Drive

Vintage Drive introduces nonlinear harmonic saturation, adding warmth,
density and character to the incoming signal.

| Control | Function |
|---|---|
| Drive | Adjusts the intensity of saturation |
| Density | Shapes the harmonic response |
| Drive Makeup | Compensates the processed signal level |
| IN | Enables or disables the module |

Drive Makeup is available through the host parameter interface and
provides ±6 dB of adjustment.

#### Recommended Applications

- Drum bus saturation
- Bass enhancement
- Mix bus coloration
- Synthesizer processing
- Subtle mastering warmth

Start with conservative Drive settings and compensate for any perceived
loudness increase when comparing processed and unprocessed signals.

### 2. Violet EQ

Violet EQ provides broad musical frequency shaping through low-frequency
and high-frequency shelving filters.

| Control | Function |
|---|---|
| LF Frequency | Selects the low shelf frequency |
| LF Gain | Adjusts low-frequency boost or attenuation |
| HF Frequency | Selects the high shelf frequency |
| HF Gain | Adjusts high-frequency boost or attenuation |
| IN | Enables or disables the equalizer |

#### Recommended Applications

- Adding low-end weight
- Increasing clarity and presence
- Introducing high-frequency openness
- Correcting broad tonal imbalances

### 3. HF Compressor

The High Frequency Compressor dynamically controls excessive
high-frequency energy.

It can smooth harsh transients, control cymbals and reduce excessive
brightness while preserving the lower-frequency content.

| Control | Function |
|---|---|
| Threshold | Determines when compression occurs |
| X-Over | Selects the crossover frequency |
| IN | Enables or disables compression |

#### Stereo LMC Mode

Press and hold **HF IN for five seconds** to switch between the
HF Compressor and Stereo Listen Mic Compressor operating modes.

In LMC mode, the crossover control becomes a parallel mix control.

Stereo LMC is particularly useful for:

- Aggressive drum compression
- Parallel compression
- Room microphone enhancement
- Creative sound design

### 4. Stereo Image

Stereo Image provides control over the spatial characteristics of
the stereo signal through Mid/Side processing.

| Control | Function |
|---|---|
| Width | Adjusts the stereo width |
| Space | Shapes the low-frequency spatial response |
| IN | Enables or disables stereo processing |

#### Recommended Applications

- Widening stereo mixes
- Enhancing ambient information
- Adjusting spatial depth
- Controlling stereo low-frequency content

Always check mono compatibility after applying significant
stereo enhancement.

### 5. Transformer

The Transformer module introduces analog-inspired nonlinear coloration
designed to add harmonic complexity and subtle tonal character.

Enable the module using the **Transformer IN** switch.

#### Recommended Applications

- Mix bus finishing
- Mastering coloration
- Adding subtle harmonic density
- Enhancing digital instruments

---

## Global Controls

### Input Trim

Adjusts the signal level entering the processing chain.

Input gain directly influences the behavior of nonlinear and
dynamics-based modules.

### Output Trim

Adjusts the final output level.

Use Output Trim to compensate for gain changes introduced by the
processing chain and perform level-matched comparisons.

### High-Pass Filter

The switchable high-pass filter removes unwanted low-frequency content
before subsequent processing stages.

It can help control subsonic energy and prevent excessive low-frequency
excitation of nonlinear processing.

### Bypass Modes

Fusioclone provides two internal bypass modes.

| Mode | Behavior |
|---|---|
| Red | Bypasses processing using the dry input reference |
| White | Uses the post-input-trim reference |

Press and hold **BYPASS for two seconds** to switch between modes.

The plugin's internal bypass and the DAW's native bypass are separate
controls.

### Metering

Input and output meters provide visual feedback for gain staging
and signal monitoring.

The meters should not be considered substitutes for dedicated
true-peak or loudness measurement tools.

### Control Reset

Double-click a rotary control to restore its default value.

---

## Insert Routing

Fusioclone supports external stereo processing through dedicated
VST3 auxiliary audio buses.

### Available Audio Buses

| Bus | Channels | Direction |
|---|---:|---|
| Main Input | 2 | Input |
| Main Output | 2 | Output |
| Insert Send | 2 | Output |
| Insert Return | 2 | Input |

The host must support VST3 auxiliary input and output buses.

### Standard Routing

    Audio Input
         |
    Fusioclone
         |
    Insert Send
         |
    External Processor
         |
    Insert Return
         |
    Fusioclone
         |
    Audio Output

### Insert Options

- **INSERT IN:** Activates the external return path.
- **PRE EQ:** Changes the insert position relative to Violet EQ.
- **Stereo / M/S:** Changes the insert operating mode.

Press and hold **INSERT for two seconds** to switch between
Stereo and Mid/Side operation.

### Gig Performer

In Gig Performer, connect the main stereo input and output normally,
then expose the additional Insert Send and Return channels.

When the host rejects or interrupts a direct return connection,
routing through the Global Rackspace can provide an alternative.

> ⚠️ Avoid uncontrolled feedback loops. Reduce monitoring levels before
> modifying external routing.

Additional information is available in the
[Signal Routing documentation](https://github.com/andreabardi/fusioclone/blob/main/docs/SignalRouting.md).

---

## MIDI Learn

Fusioclone supports MIDI controller assignments for physical control
surfaces and live performance.

### Assigning a MIDI Controller

1. Route MIDI messages to Fusioclone.
2. Select **MIDI LEARN**.
3. Click the desired parameter.
4. Move the physical MIDI controller.
5. Verify that the parameter responds correctly.

### Removing an Assignment

1. Enable MIDI Learn.
2. Right-click the assigned control.

### MIDI Specifications

- Absolute MIDI CC values: 0–127
- Channel-specific assignments
- One target per MIDI channel and CC combination
- Assignments stored within the host session
- MIDI control updates at 60 Hz

For sample-timed parameter changes, use host automation where supported.

---

## Presets

Fusioclone includes 25 factory presets, including Neutral,
21 coloration recipes and three demonstration-based drum presets.

### Factory Preset Examples

- Neutral
- Vintage Lo-Fi
- Warm and Punchy
- Bright and Airy
- Vintage Crunch
- Drums – Violet
- Drums – HF
- Drums – Iron

### Saving a User Preset

1. Configure the processor.
2. Select **SAVE AS**.
3. Choose a destination.
4. Save the preset using the `.fusion` extension.

### Loading a User Preset

1. Select **LOAD**.
2. Locate a `.fusion` preset.
3. Confirm the selection.

User presets store processing parameters and the Insert IN state.
MIDI assignments remain associated with the host session.

Factory presets preserve global trims, bypass, insert and quality
settings.

For additional examples, see
[Suggested Coloration](https://github.com/andreabardi/fusioclone/blob/main/docs/SuggestedColoration.md).

---

## Oversampling

Oversampling reduces aliasing generated by nonlinear processing stages.

Fusioclone supports three oversampling configurations.

| Oversampling | Suggested Application |
|---|---|
| 2× | Live performance and lower CPU usage |
| 4× | General mixing and production |
| 8× | Mastering and high-quality rendering |

Higher oversampling settings require additional processing resources
and may introduce different latency values.

Use the highest quality setting that your system can sustain reliably.

---

## Suggested Settings

The following settings are starting points for experimentation.
Adjust them according to the source material and input level.

### Transparent Mastering

- Vintage Drive: Low
- Density: Low
- Violet EQ: Subtle shelving adjustments
- HF Compressor: Gentle gain reduction
- Stereo Width: Slight increase
- Transformer: Enabled
- Oversampling: 8×

### Warm Mix Bus

- Vintage Drive: Moderate
- Density: Medium
- LF Gain: +1.5 dB
- HF Gain: +1.5 dB
- Stereo Width: Slight increase
- Transformer: Enabled
- Oversampling: 4× or 8×

### Punchy Drum Bus

- Vintage Drive: Medium to high
- Density: Medium
- Violet EQ: Low-frequency emphasis
- HF Compressor: Moderate
- Stereo LMC: Optional parallel processing
- Transformer: Enabled

### Bright and Airy

- Vintage Drive: Low
- HF Gain: +3 dB
- HF Compressor: Gentle
- Stereo Width: Moderate increase
- Transformer: Optional

> Always compare processed and bypassed signals at similar perceived
> loudness levels. Louder audio can easily be mistaken for better audio.

---

## Technical Specifications

| Specification | Value |
|---|---|
| Current Version | 1.0.0 |
| Architecture | Windows x64 |
| Plugin Format | VST3 |
| Standalone Application | Yes |
| Programming Language | C++20 |
| Framework | JUCE 8.0.8 |
| Processing Precision | 32-bit floating point |
| Main Audio Channels | Stereo |
| Auxiliary Audio Channels | Stereo Send and Return |
| Oversampling | 2×, 4×, 8× |
| Tested Sample Rates | 44.1, 48, 88.2, 96, 192 kHz |
| Tested Buffer Sizes | 32, 128, 1024 samples |
| Factory Presets | 25 |
| MIDI Learn | Supported |
| DAW Automation | Supported |
| User Preset Format | `.fusion` |
| License | AGPL-3.0-only |

---

## Validation and Testing

Fusioclone 1.0.0 has undergone automated plugin validation,
DSP regression testing and host integration testing.

### Validation Results

| Test Suite | Result |
|---|---|
| Official Steinberg VST3 Validator | ✅ 47/47 Passed |
| pluginval – Strictness Level 10 | ✅ Passed |
| DSP Regression Tests | ✅ Passed |
| Graphical Panel Tests | ✅ Passed |
| Stress Tests | ✅ Passed |
| Insert Host Integration | ✅ Passed |
| VST Audio Tests | ✅ Passed |
| Hardware Model Tests | ✅ Passed |
| Stage Response Tests | ✅ Passed |
| Audio Regression Comparison | ✅ 8/8 Bit-Perfect |
| Standalone Startup | ✅ Passed |

### DSP Development

The processing algorithms have been developed and refined using
synthetic signals, frequency response measurements, harmonic analysis,
dynamic behavior measurements and comparisons with reference audio.

The objective is to reproduce useful musical characteristics associated
with analog stereo processing.

Exact equivalence to any individual hardware unit is not guaranteed.

### Known Limitations

- Windows x64 is the currently distributed platform.
- Audio processing uses 32-bit floating-point samples.
- External insert functionality depends on host routing capabilities.
- MIDI Learn operates at message-thread update rates.
- The Windows installer is currently unsigned.
- Steinberg Validator reports a non-blocking JUCE compatibility
  metadata warning.
- Compatibility with every DAW and audio interface cannot be guaranteed.

---

## Building from Source

### Requirements

- Windows x64
- Visual Studio with C++ development tools
- CMake 3.22 or newer
- Git
- C++20-compatible compiler
- Internet connection for initial dependency retrieval

### Clone the Repository

    git clone https://github.com/andreabardi/fusioclone.git
    cd fusioclone

### Configure

    cmake -S . -B build -A x64

### Build

    cmake --build build --config Release --parallel 4

### Run Automated Tests

    ctest --test-dir build -C Release --output-on-failure

### Build Artifacts

    build/Fusioclone_artefacts/Release/VST3/
    build/Fusioclone_artefacts/Release/Standalone/

### Additional Audio Tests

Additional Python-based regression tests are available in the
`tests` directory.

    python tests/VstAudio.py
    python tests/HardwareModel.py
    python tests/StageResponse.py

These tests require the appropriate Python dependencies, including
NumPy and Pedalboard.

---

## Version History

### Version 1.0.0 — First Stable Release

- First stable Windows x64 distribution
- Five integrated audio processing modules
- Refined Vintage Drive calibration
- Adjustable Drive Makeup
- Stereo and Mid/Side insert routing
- Stereo Listen Mic Compressor mode
- MIDI Learn integration
- 25 factory presets
- User preset management
- VST3 and Standalone builds
- Successful Steinberg validation
- Successful pluginval level 10 validation
- Windows installer
- AGPLv3 open-source licensing

[View version 1.0.0](https://github.com/andreabardi/fusioclone/tree/v1.0.0)

---

## Contributing

Contributions, bug reports, measurement results and improvement
suggestions are welcome.

When reporting an issue, please include:

- Fusioclone version
- Windows version
- DAW or plugin host
- Audio interface and driver
- Sample rate
- Buffer size
- Oversampling configuration
- Steps to reproduce the issue
- Expected and observed behavior

[Report an issue](https://github.com/andreabardi/fusioclone/issues)

---

## License and Disclaimer

Copyright © 2026 Andrea Bardi.

Fusioclone is free software distributed under the terms of the
**GNU Affero General Public License, version 3 (AGPL-3.0-only)**.

You are free to use, study, modify and redistribute this software,
including for commercial purposes, provided that you comply with
the applicable license terms.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY, including the implied warranties of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

To the maximum extent permitted by applicable law, the author shall
not be liable for damages arising from the use of this software.

Users are responsible for maintaining safe monitoring levels,
appropriate backups and suitable operating conditions.

### Third-Party Trademarks

Solid State Logic, SSL and Fusion are trademarks or product names
belonging to their respective owners.

VST is a trademark of Steinberg Media Technologies GmbH.

JUCE and other third-party components remain subject to their
respective licenses.

Fusioclone is an independent open-source project and is not affiliated
with, endorsed by, sponsored by or officially associated with
Solid State Logic or Steinberg Media Technologies GmbH.

All product names and trademarks are used solely for descriptive
and identification purposes.

---

## Useful Links

- [GitHub Repository](https://github.com/andreabardi/fusioclone)
- [Latest Stable Source](https://github.com/andreabardi/fusioclone/tree/v1.0.0)
- [README](https://github.com/andreabardi/fusioclone/blob/main/README.md)
- [Signal Routing](https://github.com/andreabardi/fusioclone/blob/main/docs/SignalRouting.md)
- [Factory Presets](https://github.com/andreabardi/fusioclone/blob/main/docs/SuggestedColoration.md)
- [License](https://github.com/andreabardi/fusioclone/blob/main/LICENSE)
- [Legal Notices](https://github.com/andreabardi/fusioclone/blob/main/NOTICE.md)
- [Issue Tracker](https://github.com/andreabardi/fusioclone/issues)

---

**Fusioclone — Open-source analog-inspired stereo processing.**

Developed by Andrea Bardi.