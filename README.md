# GLADIATOR SILVER BULLET

4-operator FM synthesizer (VST3) that loads Yamaha TX81Z / DX11 / DX21 / DX27 / DX100 SysEx:
32-voice banks (format 04), single voices (VCED), 32 performances (LM 8976PM, 8 parts, splits/layers),
octave micro-tuning table and the unit's welcome text. Complete dumps ("all data") load in one go.

* Load: LOAD SYSEX button (multi-select) or drag & drop .syx onto the window. Voices and performances can come from different files.
* The last loaded banks are remembered (also inside the DAW project).
* Gain, Master, Chorus, Delay, Reverb, Tune and Output routing are plugin parameters: they never change when you switch voice, performance or bank.
* Output routing: "I + II centre" (default) or "I = left, II = right" like the two hardware outputs.

## Build (GitHub)
Push this folder to a repository; Actions builds Windows / macOS / Linux VST3 (Actions tab -> artifacts).
Local: `cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --target GladiatorSilverBullet_VST3 --config Release`

## Core test (no JUCE needed)
`g++ -std=c++17 -O2 -o tests/core_test tests/core_test.cpp && ./tests/core_test voices.syx all_dump.syx`

JUCE is AGPLv3 / commercial: publishing this plugin means publishing its source, or buying a JUCE licence.
