# TIT COMP v0.6.0

Free compressor with eleven modes, sidechain EQ and an editable knee graph.

## Download
Download the zip for your system from the **Assets** list below:
- `TITCOMP-Windows-VST3.zip`: Windows (VST3).
- `TITCOMP-macOS-VST3.zip` and `TITCOMP-macOS-AU.zip`: macOS (VST3 and AU). One universal build for Apple Silicon and Intel.
- `TITCOMP-source.zip`: source code.

Unzip it and copy `TIT COMP.vst3` to your VST3 folder (Windows: `C:\Program Files\Common Files\VST3`; macOS: `/Library/Audio/Plug-Ins/VST3`, AU: `/Library/Audio/Plug-Ins/Components`), then rescan plugins in your DAW.
Unsigned macOS builds: in Terminal run `xattr -cr "TIT COMP.vst3"` (or `.component`).

## What's in it
- Modes: Clean, VCA, FET, FET B, optical, variable-mu, mu, RMS VCA and digital.
- 10-band sidechain EQ, SC Listen, lookahead, oversampling up to 8x.
- New Upward, SL and AP modes, editable knee graph, Auto Threshold, Autogain, A/B, undo/redo, default preset.
- Color switch removed: saturation is always on in the analog modes.
- Optical and variable-mu modes refitted to new measurements.
- FET and FET B refitted: Input now also raises the input gain (more Input = more compression and more level), cleaner sub-bass on kicks, fuller output at high Output, faster offline export.

Free and open source (AGPLv3). No registration.

---

## Descarga (español)
Baja el zip de tu sistema de la lista **Assets** de abajo, descomprímelo, copia `TIT COMP.vst3` a tu carpeta VST3 y vuelve a escanear plugins en tu DAW. Es gratis y de código abierto.

Novedades: FET y FET B reajustados (el Input sube también la ganancia de entrada, subgraves más limpios en los kicks, más nivel con Output alto) y exportación más rápida. Los proyectos antiguos con FET pueden sonar distinto: revisa Input y Output.
