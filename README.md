# gltf-renderer-ser

A standalone version of NVIDIA's GLTF_renderer (an OptiX glTF 2.0 path tracer) from NVIDIA/OptiX_Apps, used as the base for my bachelor thesis at CTU FEE (ČVUT FEL), Prague.

## Requirements

- Windows 10/11 x64 (the only tested platform)
- [CMake](https://cmake.org/download/) 3.31 or newer
- Visual Studio 2022 or 2026 with the Desktop development with C++ workload
- [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) 12.0 or newer (tested with 13.4)
- [OptiX SDK](https://developer.nvidia.com/designworks/optix/download) 7.7 or newer (tested with 9.1.0), installed in its default location
- An NVIDIA RTX GPU with a current driver
- Internet access the first time you configure: fastgltf downloads simdjson then

## Build

```powershell
git clone --recurse-submodules https://github.com/Expleone/gltf-renderer-ser.git
cd gltf-renderer-ser
cmake -S . -B build -DSER_MODE=0
cmake --build build --config Release
```

The executable is written to `build/bin/Release/GLTF_renderer.exe`.

## Choosing the SER mode

The reordering strategy is chosen **at configure time** with the CMake option `SER_MODE`. It is passed to both the OptiX device code and the host code as a preprocessor define, so each build contains only the selected variant.

| `SER_MODE` | Strategy |
|---|---|
| `0` | No SER. Plain `optixTrace` (baseline). Default. |
| `1` | Reorder before `optixInvoke`, no hint (from the second bounce on). |
| `2` | Reorder at the end of the bounce loop, after path termination, no hint. Compacts live paths before the next traversal. |
| `3` | Like `1`, with the hit material index as the coherence hint. |
| `4` | Like `2`, with the sampled BSDF event type as the coherence hint. |
| `5` | Like `1`, but the lobe-selection sample is drawn in raygen and split uniformly into `2^LOBE_HINT_BITS` groups as the hint. |
| `6` | Like `1`, with the hint being the lobe estimated from `metallicFactor` and `transmissionFactor` (metal / transmission / diffuse). |
| `100` | All of the above in one build, switchable at runtime in the GUI (**SER settings** panel). For experimenting only; not suitable for measurements, because the extra branches change register allocation and launch behavior. |

Additional option:

| Option | Used by | Default | Meaning |
|---|---|---|---|
| `LOBE_HINT_BITS` | mode `5` (and `100`) | `2` | Number of coherence hint bits (1 to 16). |

### Keeping several modes side by side

`SER_MODE` is stored in the CMake cache of each build folder, so the simplest way to compare modes is one build folder per mode:

```powershell
cmake -S . -B build-ser0 -DSER_MODE=0
cmake -S . -B build-ser2 -DSER_MODE=2
cmake -S . -B build-ser5 -DSER_MODE=5 -DLOBE_HINT_BITS=1
cmake --build build-ser0 --config Release
cmake --build build-ser2 --config Release
cmake --build build-ser5 --config Release
```

To change the mode of an existing build folder, configure it again with the new value (`cmake -S . -B build -DSER_MODE=1`) and rebuild.

