# libxml2 Fuzzing with ASAN/UBSAN Walkthrough

## Overview
This walkthrough documents the steps taken to set up a fuzzing environment for `libxml2` using AddressSanitizer (ASAN) and UndefinedBehaviorSanitizer (UBSAN) on macOS using Homebrew's LLVM.

## Steps Completed

### 1. Environment Setup
- Cloned `libxml2` from GitLab.
- Installed dependencies: `automake`, `libtool`, `llvm` (via Homebrew).
- **Issue Resolved**: Apple's Clang does not easily support `libFuzzer` linking. Switched to Homebrew's LLVM (`/opt/homebrew/opt/llvm`).

### 2. Compilation
- Configured `libxml2` with ASAN/UBSAN and `fuzzer-no-link` for coverage.
- **Key Flags**:
    - `CC=/opt/homebrew/opt/llvm/bin/clang`
    - `CFLAGS="-fsanitize=fuzzer-no-link,address,undefined ..."`
    - `LDFLAGS="-fsanitize=address,undefined -L/opt/homebrew/opt/llvm/lib ..."`
    - **Fix**: Added `-isysroot $(xcrun --show-sdk-path)` to resolve linker errors on macOS.
- Built the library successfully.

### 3. Fuzzing Setup
- Built the built-in fuzzer `xml` and seed generator `genSeed` in the `fuzz/` directory.
- Generated a seed corpus from `libxml2` test cases.

### 4. Execution
- Ran the `xml` fuzzer for 50,000 iterations.
- Command:
  ```bash
  ./fuzz/xml -dict=fuzz/xml.dict -max_len=80000 -runs=50000 fuzz/corpus/xml fuzz/seed/xml
  ```

## Results
- **Outcome**: The fuzzer ran 50,000 executions in approximately 31 seconds.
- **Crashes**: No crashes were found in this initial run.
- **Logs**:
  ```
  ...
  Done 50000 runs in 31 second(s)
  ```

## Next Steps
- To find real bugs, run the fuzzer for a longer duration (hours/days).
- Experiment with other fuzz targets in `fuzz/` (e.g., `html`, `schema`, `xpath`).
- Use `screen` or `tmux` to keep the fuzzer running in the background.
