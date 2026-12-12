Ready to run builds of InterTermCancellation, the inter-term cancellation search used in *A Search Method for Hirota Bilinear Systems of Nonlinear Evolution Equations* (Next Research, 2025). No compiler needed.

## Downloads

| System | File |
|---|---|
| macOS (Apple Silicon and Intel) | `InterTermCancellation-macos-universal.zip` |
| Windows (64 bit) | `InterTermCancellation-windows-x64.zip` |
| Linux (64 bit) | `InterTermCancellation-linux-x64.zip` |

## Run

Unzip, open a terminal in that folder, and run `./InterTermCancellation` (or `InterTermCancellation.exe` on Windows). Answer the prompts; results go to `equations.dat`. See the [README](https://github.com/islambazlamit/interTermCancellation#readme) for an example.

On macOS, if the first run is blocked, run `xattr -d com.apple.quarantine InterTermCancellation` once.

## Changes in this build

* 12 terms now works. The menu accepted only 4 to 11 terms, although the 12 term search was already in the code.
