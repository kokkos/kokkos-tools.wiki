# Kokkos Tools

Kokkos Tools provides a collection of lightweight profiling and debugging utilities that interface with instrumentation hooks in the Kokkos runtime. Relative to vendor-specific tools such as NVTX or ROCTx, these utilities emphasize kernel-centric analysis and preserve application labels attached to Kokkos constructs (for example, kernel launches and Views).

Profiling hooks are compiled into Kokkos executables by default. Compatible applications can therefore load tools at runtime without recompilation or changes to the application build.

**Requirement:** Dynamic loading of tools requires `Kokkos_ENABLE_LIBDL=ON` in the Kokkos configuration (the default in most builds).

## General Use

A typical workflow is:

1. Build one or more tool shared libraries.
2. Identify those libraries to the application via `KOKKOS_TOOLS_LIBS` or `--kokkos-tools-libs`.
3. Set any tool-specific environment variables, then run the application.

### Example: memory events

Configure, build, and install with CMake (recommended):

```bash
cd ${YOUR_KTO_SRC_DIR}
mkdir -p mybuild && cd mybuild
cmake .. -DCMAKE_INSTALL_PREFIX=${YOUR_KTO_INSTALL}
make
make install
```

Load the memory-events library and run:

```bash
export KOKKOS_TOOLS_LIBS="${YOUR_KTO_INSTALL}/lib/libkp_memory_events.so"
./myKokkosApp.exe
```

This configuration loads the `memory-events` tool directly and writes its event and per-memory-space usage output for the application run.

### Command-line selection of tools libraries

As an alternative to the environment variable, Kokkos accepts a tools-library path on the application command line:

```bash
./myApp.exe --kokkos-tools-libs="${YOUR_KTO_INSTALL}/lib/libkp_memory_events.so"
```

### CMake Build Options

By default on non-Windows systems, CMake builds the core standalone tools (`kp_kernel_filter`, `kp_kokkos_sampler`, `kp_kernel_logger`, `kp_kernel_timer`, `kp_reader`, `kp_json_writer`, `kp_hwm`, `kp_memory_events`, `kp_memory_usage`, `kp_chrome_tracing`, `kp_space_time_stack`, and `kp_perfetto_connector`). Additional connectors and build modes are controlled by the following CMake options:

| Option | Default | Description |
|---|---|---|
| `KokkosTools_ENABLE_SINGLE` | `OFF` (`ON` on Windows) | Build the monolithic `kokkostools` library (`libkokkostools.so`) and install `kp_all.hpp` for runtime event-set lookup |
| `KokkosTools_ENABLE_MPI` | `OFF` | Enable MPI support in `kp_space_time_stack` and build `kp_hwm_mpi` |
| `KokkosTools_ENABLE_PAPI` | `OFF` | Build `kp_papi_connector` (requires an installed PAPI package) |
| `KokkosTools_ENABLE_VARIORUM` | `OFF` | Build `kp_variorum_connector` (requires an installed Variorum package) |
| `KokkosTools_ENABLE_SYSTEMTAP` | `OFF` | Build `kp_systemtap_connector` (Linux only; requires `dtrace`) |
| `KokkosTools_ENABLE_CALIPER` | `OFF` | Link an installed Caliper package into the monolithic `kokkostools` library |
| `KokkosTools_ENABLE_APEX` | `OFF` | Use an installed APEX package or build `tpls/apex` submodule with Kokkos backend options |
| `KokkosTools_ENABLE_EXAMPLES` | `OFF` | Build `kp_example` (requires `KokkosTools_ENABLE_SINGLE=ON` and an installed Kokkos package) |
| `KokkosTools_ENABLE_TESTS` | `OFF` | Build unit tests using GoogleTest |
| `Kokkos_ROOT` | unset | Path to a Kokkos installation; enables `kp_nvtx_connector` / `kp_nvtx_focused_connector` when `Kokkos_ENABLE_CUDA=ON` and `kp_roctx_connector` when `Kokkos_ENABLE_HIP=ON` |
| `VTune_ROOT` (or `VTUNE_HOME` env) | unset | Path to Intel VTune installation; enables `kp_vtune_connector` and `kp_vtune_focused_connector` |

### Building against a specific Kokkos installation

To link or discover a particular Kokkos installation, pass `-DKokkos_ROOT=${YOUR_KOKKOS_INSTALL}` to CMake. This is especially important for connectors that depend on backend-specific APIs (for example, `nvtx-connector`).

### Makefile builds

Per-tool Makefiles remain supported. Shared libraries are produced in each tool’s source directory (often named `kp_*.so` rather than `libkp_*.so`):

```bash
cd ${YOUR_KTO_SRC_DIR}/profiling/memory-events && make
cd ${YOUR_KTO_SRC_DIR}/common/kokkos-sampler && make
```

Set `KOKKOS_TOOLS_LIBS` to those generated library paths before running the application.

## Explicit Instrumentation

Applications and libraries may also call Kokkos profiling APIs directly. Region and section hooks use a push/pop model to delimit coarser scopes:

```c++
void foo() {
  Kokkos::Profiling::pushRegion("foo");
  bar();
  stool();
  Kokkos::Profiling::popRegion();
}
```

## Tools

### Utilities

* **[KernelFilter](https://github.com/kokkos/kokkos-tools/wiki/KernelFilter)** — Chaining utility that forwards only matching `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` kernel callbacks to a child tool.
* **[KernelSampler](https://github.com/kokkos/kokkos-tools/wiki/KernelSampler)** — Chaining utility that forwards only sampled `parallel_for`, `parallel_reduce`, `parallel_scan`, and `single` kernel invocations to a child tool.

### Memory Analysis

* **[MemoryHighWater](https://github.com/kokkos/kokkos-tools/wiki/MemoryHighWater)** — Reports the high-water mark of application memory usage (`kp_hwm` and MPI variant `kp_hwm_mpi`).
* **[MemoryUsage](https://github.com/kokkos/kokkos-tools/wiki/MemoryUsage)** — Produces a per–memory-space timeline of allocation utilization.
* **[MemoryEvents](https://github.com/kokkos/kokkos-tools/wiki/MemoryEvents)** — Tracks allocations, deallocations, and profiling regions, and provides MemoryUsage-style timeline files.

### Kernel Inspection

* **[Space Time Stack](https://github.com/kokkos/kokkos-tools/wiki/Space-Time-Stack)** — Reports nested, stack-based timing and memory usage across kernels and regions.
* **[SimpleKernelTimer](https://github.com/kokkos/kokkos-tools/wiki/SimpleKernelTimer)** — Captures basic kernel and region timing information.
* **[KernelLogger](https://github.com/kokkos/kokkos-tools/wiki/KernelLogger)** — Prints Kokkos kernel, region, fence, allocation, and deep-copy events at runtime.
* **[ChromeTracing](https://github.com/kokkos/kokkos-tools/wiki/ChromeTracing)** — Emits Chrome Trace Event JSON files for timeline visualization in `chrome://tracing` or Perfetto UI.
* **[PerfettoConnector](https://github.com/kokkos/kokkos-tools/wiki/PerfettoConnector)** — Emits Perfetto `.pftrace` trace data for timeline analysis in [ui.perfetto.dev](https://ui.perfetto.dev/).

### Third-Party Profiling Tool Hooks

#### Vendor Tooling Integration

* **[nvtxConnector](https://github.com/kokkos/kokkos-tools/wiki/nvtxConnector)** — Forwards Kokkos kernel, region, section, event, and fence names to NVTX for per-kernel analysis (formerly nvprof-connector).
* **[nvtxFocusedConnector](https://github.com/kokkos/kokkos-tools/wiki/nvtxFocusedConnector)** — Starts/stops CUDA profiler capture and creates NVTX domains around kernels; intended for use with KernelFilter (formerly nvprof-focused-connector).
* **[roctxConnector](https://github.com/kokkos/kokkos-tools/wiki/rocmConnector)** — Forwards Kokkos kernel, region, section, event, and fence names to ROCTx for per-kernel analysis.
* **[VTuneConnector](https://github.com/kokkos/kokkos-tools/wiki/VTuneConnector)** — Forwards Kokkos kernel names to Intel VTune domains/frames.
* **[VTuneFocusedConnector](https://github.com/kokkos/kokkos-tools/wiki/VTuneFocusedConnector)** — As VTuneConnector, pausing VTune collection outside of kernel frames; intended for use with KernelFilter.

#### Other In-Tree Integrations

* **[PAPIConnector](https://github.com/kokkos/kokkos-tools/wiki/PAPIConnector)** — Connector for PAPI hardware-counter collection (`-DKokkosTools_ENABLE_PAPI=ON`).
* **[SystemTapConnector](https://github.com/kokkos/kokkos-tools/wiki/SystemTapConnector)** — Connector for SystemTap USDT probing (`-DKokkosTools_ENABLE_SYSTEMTAP=ON`).
* **[VariorumConnector](https://github.com/kokkos/kokkos-tools/wiki/VariorumConnector)** — Connector for Variorum power and energy interfaces (`-DKokkosTools_ENABLE_VARIORUM=ON`).

### External Integrations

The following tools are maintained in external upstream repositories using Kokkos's profiling/tuning hooks.
These are third-party efforts not endorsed or maintained by the Kokkos project.
They are listed here on a best-effort basis.

* **[Apex](https://github.com/kokkos/kokkos-tools/wiki/Apex)** — External autotuning and profiling framework with built-in Kokkos support; can also be discovered or built via `tpls/apex` submodule (`-DKokkosTools_ENABLE_APEX=ON`).
* **[Caliper](https://github.com/kokkos/kokkos-tools/wiki/Caliper)** — External performance-analysis framework with built-in Kokkos support (`-DWITH_KOKKOS=ON` in Caliper); an installed Caliper package can also be linked into the monolithic `kokkostools` library (`-DKokkosTools_ENABLE_CALIPER=ON`).
* **[Timemory](https://github.com/kokkos/kokkos-tools/wiki/Timemory)** — External modular performance analysis library with built-in Kokkos support maintained in the `NERSC/timemory` repository.
* **[Score-P](https://github.com/kokkos/kokkos-tools/wiki/ScoreP)** — External measurement infrastructure with built-in Kokkos profiling support.
* **[Apollo](https://github.com/kokkos/kokkos-tools/wiki/Apollo)** — External ML-guided autotuning connector maintained in the `LLNL/apollo` repository.
* **[HPCToolkit](https://github.com/kokkos/kokkos-tools/wiki/hpctoolkit.org)** — External performance measurement and analysis suite with built-in Kokkos support.
* **[LDMS connector](https://github.com/kokkos/kokkos-tools/wiki/LDMS-connector)** — Historical/external integration with the Lightweight Distributed Metric Service (LDMS) for HPC system monitoring.

## Contributing

Kokkos Tools combines connectors developed by the Kokkos team with contributions from the broader community. Contributions are encouraged in the following areas:

1. Improvements to existing tools (connectors)
2. New tools (connectors)
3. Documentation
4. Experience reports from production Kokkos applications (successes and limitations)

For items 1 and 2, open a GitHub issue and submit a pull request against `develop`.

For items 3 and 4, contact crtrott@sandia.gov, raise the topic on the Kokkos Team Slack when available, or open a documentation pull request (for example to `README.md` or `Build.md`). With contributor permission, representative case studies may be included in tutorials and presentations.

Additional guidance: [General Development](https://github.com/kokkos/kokkos-tools/wiki/General-Development) and [Submitting a Pull Request](https://github.com/kokkos/kokkos-tools/wiki/Submitting-a-Pull-Request).

## Tutorials

* NERSC 2024 Advanced Kokkos Tutorial (slides and recording): https://www.nersc.gov/users/training/past-training-events/2024/portability-series-kokkos-apr2024/
* Overview slides: https://github.com/kokkos/kokkos-tutorials/blob/main/Profiling/Kokkos-Profiling.pdf
* In-depth presentation: https://www.youtube.com/watch?v=MH6zFYGw0HU
* Tutorial materials: https://github.com/kokkos/kokkos-tutorials

## Related Projects

Additional tooling support for Kokkos includes:

1. HPCToolkit for Kokkos — John Mellor-Crummey (johnmc@rice.edu)
2. TAU support for Kokkos — Sameer Shende (sameer@cs.uoregon.edu)
3. Automated testing of Kokkos programs — Vivek Kale (vlkale@sandia.gov)

## Additional Resources

1. Examples: https://github.com/DavidPoliakoff/kokkos-tools-examples
2. Project overview: https://kokkos.org
3. Related discussion (nsys/ncu): https://github.com/NVIDIA/TensorRT-LLM/issues/183
