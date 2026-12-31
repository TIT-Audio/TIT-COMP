# TIT COMP

**Download all TIT Audio plugins / Descarga todos los plugins de TIT Audio: <https://tit-audio.github.io/>**

**Free compressor plugin (VST3 for Windows and macOS, AU for macOS)** with twelve selectable behaviours (including an **Upward** compressor, a channel-strip style mode and a bus-style mode with Knee, Thrust and Type switches), a 10-band sidechain EQ with an editable **knee graph**, oversampling up to 8x, Auto Threshold, Autogain, A/B and undo/redo. No registration, no ads, no limits.

Each mode copies the *dynamic behaviour* (static curve, attack, release, memory) of a type of reference compressor. Every number was fitted to measurements made on real plugins, using test signals. Nothing is copied from anyone's code, graphics or sound files.

![TIT COMP with live input, gain reduction and output meters](docs/tit-comp.jpg)

## Modes
| Mode | Character |
|---|---|
| **Clean** | Transparent digital compressor, every control free. |
| **VCA TIT** | Fast, punchy bus-style VCA compressor. Threshold, attack (0.1–30 ms), release (0.1–1.2 s, with Auto), ratio 2/4/10, make-up. Attack, release and ratio are stepped knobs that jump between the positions of the reference. With ratio 2:1 and a slow attack, the effective slope and knee follow the threshold as measured on the reference (checked at five thresholds; close, not identical). |
| **FET TIT / FET TIT B** | Very fast FET-style compressors. Input, Output, Attack 1–7, Release 1–7, ratio 4/8/12/20 and an ALL button (all ratio buttons in). ALL has its own measured steep curve and the strong low-frequency harmonic distortion of that setting (measured against a classic FET reference; close, not identical). As on the original, Input also raises the input gain: more Input means more compression and more level. |
| **TUBE TIT** | Optical compressor with a two-stage release. Peak Reduction and Gain. |
| **FAIR TIT** | Variable-mu compressor. Input Gain, Threshold, Time Constant 1–6, Output, Mix. Starts with Input Gain at 0 and Time Constant 1. |
| **TIT MU** | Mu-style compressor with its own sidechain filter, attack and recovery steps. |
| **DXX TIT** | RMS VCA compressor with level-dependent attack. |
| **TIT DIGITAL** | Digital compressor with an adjustable (up to infinite) knee. |
| **UPWARD** | Upward compressor: raises quiet signal below the threshold, clean and digital. |
| **SL TIT** | Channel-strip style compressor: Threshold, Ratio, Release, Fast Attack switch and a Make Up control. Fixed knee. |
| **AP TIT** | Bus-style compressor with New/Old type, Knee (Hard/Med/Soft) and Thrust (Med/Norm/Loud) switches, Threshold, Attack, Ratio, Release and Output. Thrust acts as a filter on the detector. |

Selecting a mode loads its starting values and shows only the controls that mode really has. Knobs with fixed positions (VCA attack, release and ratio; FET ratio; FAIR time constant; AP ratio) only take the values of the reference, with no values in between.

## Features
- Threshold, ratio, knee, attack, release, hold, lookahead (up to 20 ms), range, stereo link, mix and output.
- Internal or external sidechain with a **10-band EQ** (bell, shelves, cuts, tilt). Click the graph to add a band, double-click to switch it on or off, right-click to delete it. **SC Listen** lets you hear the filtered sidechain.
- The sidechain EQ meter switches between bars (RTA) and **FFT** with a small button; the dB range of the graph (±3 to ±12 dB) is a small selector in its corner. The scale numbers stay inside the graph.
- Oversampling Off / 2x / 4x / 8x. The plugin reports its latency to the host.
- Input / gain reduction / output meters.
- Saturation and tone measured for FAIR, FET, FET B, TUBE, SL and DXX are always on in those modes (no switch). Clean, DIGITAL and Upward stay clean.
- **Knee graph** (right half of the display): drag the threshold, the two knee edges and the ratio; the mouse wheel changes the knee softness. Editable in Clean, DIGITAL and Upward; view-only in fixed-knee modes.
- **Input** knob (top-left, same style as Mix): -20 to +20 dB with 0 in the centre (double-click returns to 0). It is the very first stage of the whole compressor, before the meters, the analyser and the global Mix, so it sets how much level reaches the detector and lets you place the threshold of each mode comfortably. With Mix at 0 % you only hear the Input, like an input fader with no compression.
- **Auto Threshold** and **Autogain** are off by default. Autogain listens to the signal *before* the Input knob (so the Input is not cancelled out); Auto Threshold listens *after* it.
- The knee graph shows no text in any mode.
- A/B, undo/redo, and a default preset (menu `...`).
- Presets, with save/load to any folder.

## Start-up settings
Autogain starts **off**. To change it for new instances use the menu `...` → "Autogain on at start", or edit `config.txt`:

    autogain = on

Location: Windows `%APPDATA%\TIT Audio\TIT COMP\`, macOS `~/Library/Application Support/TIT Audio/TIT COMP/`. Existing projects keep their saved state.

## Install
Download the latest build from the repository's *Actions* → artifact `TITCOMP-all`, copy `TIT COMP.vst3` to your VST3 folder (Windows: `C:\Program Files\Common Files\VST3`, macOS: `/Library/Audio/Plug-Ins/VST3`) and rescan in your DAW.
Unsigned macOS builds: `xattr -cr "TIT COMP.vst3"` (or `.component`).

## Build from source
`cmake -B build && cmake --build build --config Release`. Needs CMake 3.22+ and a C++17 compiler; JUCE 8 is downloaded automatically. Core tests (no JUCE): `g++ -std=c++17 -O1 tests/core_test.cpp -o core_test && ./core_test`.

## License
Free software under the **GNU AGPLv3** (see `LICENSE`), built with JUCE 8. The source code is in this repository.
All trademarks belong to their owners; TIT COMP is not affiliated with or endorsed by anyone, and the modes are described only by type (VCA, FET, optical, variable-mu...).

---

## Resumen en español
TIT COMP es un compresor gratuito (VST3 y AU) con doce modos: Clean, VCA, FET, FET B, TUBE (óptico de válvulas), FAIR (variable-mu), MU, DXX, DIGITAL, Upward, SL y AP. Cada modo copia el comportamiento dinámico de un tipo de compresor, ajustado con mediciones. Los mandos de pasos fijos (ataque, release y ratio del VCA, ratio del FET, constante de tiempo del FAIR, ratio del AP) solo toman los valores del original. En el VCA con ratio 2:1 y ataque lento, la pendiente y la rodilla siguen al umbral como en la referencia medida (cercano, no idéntico). Incluye sidechain con EQ de 10 bandas, oversampling hasta 8x con gráfico de rodilla editable, compresión upward, Auto Threshold, Autogain, A/B y deshacer/rehacer. La saturación medida va siempre activa en los modos analógicos (sin interruptor). En FET y FET B el botón ALL reproduce además la distorsión de graves de ese ajuste, medida frente a una referencia FET clásica (cercana, no idéntica). El gráfico de rodilla no muestra texto. Licencia AGPLv3.
