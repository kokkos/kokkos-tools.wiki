## Purpose

Space-Time-Stack is a hierarchical profiling tool for understanding both execution time and Kokkos-managed memory usage in a Kokkos application. It records kernel execution, profiling regions, deep copies, and Kokkos allocations, then prints a nested summary at finalization. The report is organized as a stack tree so `Kokkos::Profiling::pushRegion` / `popRegion` nesting is preserved.

It is intended to help answer two practical questions: 

1. how efficiently is a Kokkos application spending its time and memory
2. which parts of the program are responsible for the largest costs

That kind of view is especially useful for performance-portable applications, where vendor-native profilers can expose low-level backend details but do not always provide a comparable, Kokkos-centered picture across platforms and backends.

## Build

Build the tool directly with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_space_time_stack
```

This produces the profiling library `kp_space_time_stack`.

MPI support is controlled by the top-level CMake option `KokkosTools_ENABLE_MPI`:

```bash
cmake -S . -B build -DKokkosTools_ENABLE_MPI=ON
cmake --build build --parallel --target kp_space_time_stack
```

When `KokkosTools_ENABLE_MPI=ON`, the tool is linked against `MPI::MPI_CXX` and performs its report reduction over MPI at finalization if MPI has been initialized.

Optional monolithic build mode is controlled by `KokkosTools_ENABLE_SINGLE`.
In that mode, the profiler name associated with this tool is `space-time-stack`.

## Use

Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_space_time_stack.so
./application
```

Or with the Kokkos command-line option:

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_space_time_stack.so
```

The current implementation records:

- `parallel_for`
- `parallel_reduce`
- `parallel_scan`
- `Kokkos::Profiling::pushRegion` / `popRegion`
- deep-copy begin/end events
- Kokkos allocation and deallocation events

The tool supports Kokkos tool help and argument parsing:

```bash
./application --kokkos-tools-help --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_space_time_stack.so
```

```bash
./application --kokkos-tools-libs={PATH_TO_TOOL_DIRECTORY}/libkp_space_time_stack.so --kokkos-tools-args="0.5"
```

The single positional tool argument is a decimal threshold in percent of parent time. Entries below that threshold are omitted from the printed report. The default threshold is `0.1`.

Equivalent environment-variable configuration is available through `KOKKOS_TOOLS_ARGS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_space_time_stack.so
export KOKKOS_TOOLS_ARGS="0.5"
./application
```

If `KOKKOS_PROFILE_EXPORT_JSON` is present in the environment, even with an empty value, the tool writes `noname.json` in the current working directory instead of printing the text report.

The JSON output contains `space-time-stack-data` entries with fields including:

- `average-time`
- `percent`
- `percent-kokkos`
- `imbalance`
- `remainder`
- `kernels-per-second`
- `number-of-calls`
- `name`
- `kernel-type`

In MPI mode, rank 0 writes `noname.json` after reduction.

## Example Output

The following minimal Kokkos conjugate-gradient solve was used to generate the example report below:

```cpp
#include <Kokkos_Core.hpp>
#include <cmath>
#include <iostream>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc, argv);
  {
    constexpr int n = 200000;
    Kokkos::View<double*> x("x", n), b("b", n), r("r", n), p("p", n), Ap("Ap", n);
    Kokkos::parallel_for("init", n, KOKKOS_LAMBDA(int i) {
      x(i) = 0.0;
      b(i) = 1.0;
      r(i) = 1.0;
      p(i) = 1.0;
    });
    double rr = 0.0;
    Kokkos::parallel_reduce("rr0", n, KOKKOS_LAMBDA(int i, double& s) { s += r(i) * r(i); }, rr);
    Kokkos::Profiling::pushRegion("cg solve");
    for (int it = 0; it < 8 && rr > 1e-20; ++it) {
      Kokkos::parallel_for("Ap", n, KOKKOS_LAMBDA(int i) {
        double left  = i ? p(i - 1) : 0.0;
        double right = i + 1 < n ? p(i + 1) : 0.0;
        Ap(i)        = 2.0 * p(i) - left - right;
      });
      double pAp = 0.0;
      Kokkos::parallel_reduce("pAp", n, KOKKOS_LAMBDA(int i, double& s) { s += p(i) * Ap(i); }, pAp);
      double alpha = rr / pAp;
      Kokkos::parallel_for("x and r", n, KOKKOS_LAMBDA(int i) {
        x(i) += alpha * p(i);
        r(i) -= alpha * Ap(i);
      });
      double rr_new = 0.0;
      Kokkos::parallel_reduce("rr", n, KOKKOS_LAMBDA(int i, double& s) { s += r(i) * r(i); }, rr_new);
      double beta = rr_new / rr;
      Kokkos::parallel_for("p", n, KOKKOS_LAMBDA(int i) { p(i) = r(i) + beta * p(i); });
      rr = rr_new;
    }
    Kokkos::Profiling::popRegion();
    std::cout << std::sqrt(rr) << '\n';
  }
  Kokkos::finalize();
}
```

The following output was captured from an actual run of a minimal Kokkos conjugate-gradient solve with a serial Kokkos build and `kp_space_time_stack` loaded. The leading `141411` line is the example program's own stdout; the profiling report begins at `BEGIN KOKKOS PROFILING REPORT:`. Exact timings and ordering may vary across machines and builds.

```text
141411

BEGIN KOKKOS PROFILING REPORT:
TOTAL TIME: 0.255576 seconds
TOP-DOWN TIME TREE:
<average time> <percent of total time> <percent time in Kokkos> <percent MPI imbalance> <remainder> <kernels per second> <number of calls> <name> [type]
===================
|-> 2.38e-01 sec 93.0% 99.9% 0.0% 0.1% 1.68e+02 1 cg solve [region]
|   |-> 6.25e-02 sec 24.4% 100.0% 0.0% ------ 8 Ap [for]
|   |-> 5.83e-02 sec 22.8% 100.0% 0.0% ------ 8 x and r [for]
|   |-> 4.56e-02 sec 17.9% 100.0% 0.0% ------ 8 p [for]
|   |-> 3.56e-02 sec 13.9% 100.0% 0.0% ------ 8 rr [reduce]
|   |-> 3.55e-02 sec 13.9% 100.0% 0.0% ------ 8 pAp [reduce]
|-> 7.61e-03 sec 3.0% 100.0% 0.0% ------ 1 init [for]
|-> 5.52e-03 sec 2.2% 100.0% 0.0% ------ 1 rr0 [reduce]
|-> 7.55e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [Ap] via memset [for]
|-> 7.53e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [b] via memset [for]
|-> 7.52e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [r] via memset [for]
|-> 7.12e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [p] via memset [for]
|-> 7.03e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [x] via memset [for]

BOTTOM-UP TIME TREE:
<average time> <percent of total time> <percent time in Kokkos> <percent MPI imbalance> <number of calls> <name> [type]
===================
|-> 6.25e-02 sec 24.4% 100.0% 0.0% ------ 8 Ap [for]
|   |-> 6.25e-02 sec 24.4% 100.0% 0.0% 0.0% 0.00e+00 8 cg solve [region]
|-> 5.83e-02 sec 22.8% 100.0% 0.0% ------ 8 x and r [for]
|   |-> 5.83e-02 sec 22.8% 100.0% 0.0% 0.0% 0.00e+00 8 cg solve [region]
|-> 4.56e-02 sec 17.9% 100.0% 0.0% ------ 8 p [for]
|   |-> 4.56e-02 sec 17.9% 100.0% 0.0% 0.0% 0.00e+00 8 cg solve [region]
|-> 3.56e-02 sec 13.9% 100.0% 0.0% ------ 8 rr [reduce]
|   |-> 3.56e-02 sec 13.9% 100.0% 0.0% 0.0% 0.00e+00 8 cg solve [region]
|-> 3.55e-02 sec 13.9% 100.0% 0.0% ------ 8 pAp [reduce]
|   |-> 3.55e-02 sec 13.9% 100.0% 0.0% 0.0% 0.00e+00 8 cg solve [region]
|-> 7.61e-03 sec 3.0% 100.0% 0.0% ------ 1 init [for]
|-> 5.52e-03 sec 2.2% 100.0% 0.0% ------ 1 rr0 [reduce]
|-> 7.55e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [Ap] via memset [for]
|-> 7.53e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [b] via memset [for]
|-> 7.52e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [r] via memset [for]
|-> 7.12e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [p] via memset [for]
|-> 7.03e-04 sec 0.3% 100.0% 0.0% ------ 1 Kokkos::View::initialization [x] via memset [for]

KOKKOS HOST SPACE:
===================
MAX MEMORY ALLOCATED: 7823.5 kB
ALLOCATIONS AT TIME OF HIGH WATER MARK:
  20.0% Ap
  20.0% p
  20.0% r
  20.0% b
  20.0% x
  0.1% rr0/Kokkos::Serial::scratch_mem

KOKKOS CUDA SPACE:
===================
MAX MEMORY ALLOCATED: 0.0 kB
ALLOCATIONS AT TIME OF HIGH WATER MARK:

KOKKOS HIP SPACE:
===================
MAX MEMORY ALLOCATED: 0.0 kB
ALLOCATIONS AT TIME OF HIGH WATER MARK:

KOKKOS SYCL SPACE:
===================
MAX MEMORY ALLOCATED: 0.0 kB
ALLOCATIONS AT TIME OF HIGH WATER MARK:

KOKKOS OpenMPTarget SPACE:
===================
MAX MEMORY ALLOCATED: 0.0 kB
ALLOCATIONS AT TIME OF HIGH WATER MARK:

Host process high water mark memory consumption: 1005364 kB

END KOKKOS PROFILING REPORT.
```

For text reports, the current top-down columns are:

- average time per entry
- percent of total runtime
- percent of that entry's time spent in Kokkos work
- percent MPI imbalance
- remainder percent for region nodes, or `------` for non-region nodes
- kernels per second for region nodes
- number of calls
- entry name
- entry type: `for`, `reduce`, `scan`, `region`, or `copy`

The bottom-up tree prints the same time-oriented aggregation over the inverted call tree. After the time trees, the tool prints Kokkos allocation high-water-mark snapshots for each memory space it tracked, followed by the host process high-water-mark memory consumption from `getrusage`.

## Notes and Limitations

- The report is produced during `Kokkos::finalize()`.
- MPI reduction is only used when the tool was built with `KokkosTools_ENABLE_MPI=ON` and MPI is initialized at runtime.
- `KOKKOS_PROFILE_EXPORT_JSON` always writes to a fixed filename, `noname.json`, in the current working directory.
- The tool tracks Kokkos allocations, not arbitrary non-Kokkos allocations made by the application or other libraries.
- `single` callbacks are not recorded by this tool.
- The monolithic `kokkostools` mode exists, but the direct `kp_space_time_stack` library is the normal CMake build/use path.

## Source Location

The tool is defined under `profiling/space-time-stack/` in the `kokkos-tools` tree. The primary implementation file is `profiling/space-time-stack/kp_space_time_stack.cpp`.

## Why Should I Care?

To assess and understand efficiency of a computer program (work, or sequence of steps, algorithm) running on a computer (process), one needs answer to the question of how long (time) and how much stuff (space) the program needed to finish its work on computer, and what parts of the program's computation (regions) that program took the longest and used the most stuff.

A serial algorithm's efficiency run on a Turing machine is assessed by its time complexity and space complexity. When that algorithm is implemented as a computer program and run on a computer, one can expect that trends in its execution time and memory usage given a particular problem size roughly follows the order of growth in space and time complexity.

The same cannot be said for parallel algorithms and parallel programs runs on a parallel computer, due to complexities introduced by parallelism on a node of a supercomputer, and challenges in parallel programming. Having a tool to understand where time and space is spent is especially critical to ensuring parallel programs run as efficiently as possible.

Such a tool is even more important _performance portable_ parallel program (and specifically a _Kokkos_ parallel program). One can obtain a information similar to what Kokkos Tools Space-Time-Stack provides using the vendor-specific profiler tools for native GPU programming, e.g., `roctx` for HIP, `nvtx` for CUDA. However, there are problems with doing this for analyzing a Kokkos parallel program. The first problem is name mangling of the Kokkos function in these profiles, making it hard for a user to understand what Kokkos function in their Kokkos program is actually being profiled. The second problem is that one cannot always properly do an apples-to-apples comparison of time spent in a particular function across backends run on different platforms, as different profiling tools will support different granularity of detail in the profiling and show different information.Kokkos programmers want to compare efficiency of their program and the parts of the program across two different platforms (where one platform has a node with a one vendor's GPU and the other has a node with a different vendor's GPU).
