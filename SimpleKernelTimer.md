## Purpose

Simple Kernel Timer is a lightweight profiling tool that accumulates execution-time statistics for Kokkos kernels and profiling regions. It records total time and call counts per unique label, then prints or writes a summary when the application exits.

The current implementation instruments `parallel_for`, `parallel_reduce`, `parallel_scan`, `single`, and `Kokkos::Profiling::pushRegion` / `popRegion`. Kernel entries are grouped by label, while region entries are reported separately from kernels in the final output.

## Build

Build the specific tool target with CMake:

```bash
cmake -S . -B build
cmake --build build --parallel --target kp_kernel_timer kp_reader kp_json_writer
```

This produces:

- the profiling library `kp_kernel_timer`
- `kp_reader`, which reads and combines binary `.dat` outputs
- `kp_json_writer`, which converts binary `.dat` outputs to JSON

## Use

Load the tool with `KOKKOS_TOOLS_LIBS`:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so
./application COMMANDS
```

This tool uses on the order of 200 bytes of memory per unique kernel.

The tool currently records:

- `parallel_for`
- `parallel_reduce`
- `parallel_scan`
- `single`
- `Kokkos::Profiling::pushRegion` / `popRegion`

Tool behavior can be adjusted with:

- `KOKKOSP_OUTPUT_DELIM`: sets the ASCII report delimiter; only the first character is used
- `KOKKOS_TOOLS_TIMER_JSON`: enables JSON file output when set to `1`, `true`, or `True`
- `KOKKOS_TOOLS_TIMER_BINARY`: enables binary file output when set to `1`, `true`, or `True`

Default behavior is an ASCII summary printed to stdout at finalization.

Set `KOKKOS_TOOLS_TIMER_JSON=1` to write one `HOSTNAME-PID.json` file per process in the current working directory.

Set `KOKKOS_TOOLS_TIMER_BINARY=1` to write one `HOSTNAME-PID.dat` file per process in the current working directory.

If neither `KOKKOS_TOOLS_TIMER_JSON` nor `KOKKOS_TOOLS_TIMER_BINARY` is enabled, the tool uses the stdout ASCII report.

`kp_reader` combines one or more binary `.dat` files and prints the same style of ASCII report. `kp_json_writer` combines one or more binary `.dat` files and writes JSON to stdout. These helpers are only needed for binary output files.

Examples:

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so
./application COMMANDS
```

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so
export KOKKOS_TOOLS_TIMER_JSON=1
./application COMMANDS
```

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so
export KOKKOS_TOOLS_TIMER_BINARY=1
./application COMMANDS
```

```bash
export KOKKOS_TOOLS_LIBS={PATH_TO_TOOL_DIRECTORY}/libkp_kernel_timer.so
export KOKKOSP_OUTPUT_DELIM=,
./application COMMANDS
```

```bash
./kp_reader rank0.dat rank1.dat
```

```bash
./kp_json_writer rank0.dat rank1.dat
```

## Example Output

Consider the following code:
```C++
#include<Kokkos_Core.hpp>

int main(int argc, char* argv[]) {
  Kokkos::initialize(argc,argv);
  {
    int N = 100000000;

    Kokkos::View<double*> a("A",N);
    Kokkos::View<double*> b("B",N);
    Kokkos::View<double*> c("C",N);

    Kokkos::parallel_for(N, KOKKOS_LAMBDA (const int& i) {
      a(i) = 1.0*i;
      b(i) = 1.5*i;
      c(i) = 0.0;
    });

    double result = 0.0;
    for(int k = 0; k<50; k++) {

      Kokkos::parallel_for("AXPB", N, KOKKOS_LAMBDA (const int& i) {
        c(i) = 1.0*k*a(i) + b(i);
      });

      double dot;
      Kokkos::parallel_reduce("Dot", N, KOKKOS_LAMBDA (const int& i, double& lsum) {
        lsum += c(i)*c(i);
      },dot);
      result += dot;

    }
    printf("Result: %lf\n",result);
  }
  Kokkos::finalize();
}
```

With default settings, SimpleKernelTimer prints an ASCII summary to stdout. The report separates `Regions` from `Kernels` and includes a callback type for each entry. A real run of the example above with a serial Kokkos build produced the following output; exact timings will vary by machine and build configuration:

```text
KokkosP: Simple Kernel Timer Library Initialized (sequence is 0, version: 20261022)
Result: 14737499778937107039387648000.000000

 (Type)   Total Time, Call Count, Avg. Time per Call, %Total Time in Kernels, %Total Program Time
-----------------------------------------------------------------------------

Regions: 

-----------------------------------------------------------------------------
Kernels: 

- AXPB
 (ParFor)   7.832665 50 0.156653 55.004895 54.764165

- Dot
 (ParRed)   4.604183 50 0.092084 32.332876 32.191371

- Kokkos::View::initialization [A] via memset
 (ParFor)   0.691180 1 0.691180 4.853812 4.832569

- Kokkos::View::initialization [B] via memset
 (ParFor)   0.612807 1 0.612807 4.303438 4.284604

- Kokkos::View::initialization [C] via memset
 (ParFor)   0.345739 1 0.345739 2.427952 2.417326

- (lambda at .../simple-kernel-timer-example.cpp:14:29)
 (ParFor)   0.153368 1 0.153368 1.077027 1.072313

-----------------------------------------------------------------------------
Summary:

Total Execution Time (incl. Kokkos + non-Kokkos):                  14.30254 seconds
Total Time in Kokkos kernels:                                      14.23994 seconds
   -> Time outside Kokkos kernels:                                  0.06260 seconds
   -> Percentage in Kokkos kernels:                                   99.56 %
Total Calls to Kokkos Kernels:                                          104
-----------------------------------------------------------------------------
```

## Notes and Limitations

- The tool aggregates by string label. Distinct kernels with the same label are merged into one entry.
- Unnamed kernels are treated as an error by the current implementation; the begin callback exits if it receives a null or empty name.
- Output files, when enabled, are written to the current working directory.
- The tool records timing at the profiling callback level and is intended as a low-overhead summary tool rather than a detailed trace.
- Regions are printed in the report, but they are not included in `Total Calls to Kokkos Kernels`.
- The reported kernel list can include Kokkos-generated internal kernels such as `Kokkos::View::initialization [...] via memset`, in addition to application-labeled kernels.
- Fencing is always turned on for the simple-kernel-timer's callbacks.

## Source Location

The tool is defined under `profiling/simple-kernel-timer/` in the `kokkos-tools` tree. The primary implementation file is `profiling/simple-kernel-timer/kp_kernel_timer.cpp`.
