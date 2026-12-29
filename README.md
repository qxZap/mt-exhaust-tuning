# Exhaust Tuning

> **Moved.** This is now the Exhaust tab of [ECU Tuning](https://github.com/qxZap/mt-ecu-tuning), and this repo is no longer updated.
> Do not install both: delete `mt_plugin_ExhaustTuning.dll` and `qxZap_ExhaustTuning_P.pak`. Exhausts you built are kept.

Plugin that adds Exhaust Tuning to the garage's Tuning menu. The parts you pick and their sizes shape the exhaust's sound, per vehicle.

- **Headers:** equal or unequal length.
- **Resonator:** none, short or long.
- **Pipe:** single or twin, H-pipe or X-pipe crossover, diameter and length.
- **Drone pipe:** a closed side pipe that takes out one engine speed's drone.
- **Muffler:** none, glasspack or chambered, its size and packing, and a valve that opens at low or high revs.
- **Tips:** diameter.
- **Presets:** street and race setups to start from.

It reads the engine that is fitted: cylinders, size, turbo and supercharger. Hold H in the panel to rev the engine and hear it. Boats and
electric vehicles have no exhaust page.

The setup is stored on the car, so other players who have the plugin hear it too.
[ECU Tuning](https://github.com/qxZap/mt-ecu-tuning) is optional: the catalytic converter is set there, and with it the exhaust also shapes the flames.

## Install

Needs [Plugin Loader](https://github.com/qxZap/mt-plugin-loader) (`version.dll`) in `MotorTown\Binaries\Win64\`.
Put `mt_plugin_ExhaustTuning.dll` in `MotorTown\Binaries\Win64\plugins\`.

The panel's widgets are in this repo, unpacked: [pak/qxZap_ExhaustTuning_P](pak/qxZap_ExhaustTuning_P). Pack them with repak
(`repak pack pak/qxZap_ExhaustTuning_P`) and drop the `.pak` into `MotorTown/Content/Paks`. A new pak stays off until you enable it under
Mods [Review] in the main menu. Without it the panel does not open, but setups already on cars still sound.

Settings: `Binaries\Win64\plugins\exhaust_tuning.ini`.

Made for Motor Town 0.7.21.

## Build

`build.bat` (MSVC 2022, x64) writes `out\mt_plugin_ExhaustTuning.dll`.
