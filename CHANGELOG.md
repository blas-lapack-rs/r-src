# Changelog

## [0.2.3] - 2026-12-11
### Fixed
- Pass `-lflang_rt.runtime` on to the linker as R reports it. 0.2.2 replaced it with `FortranRuntime` and
  `FortranDecimal`, and the link then failed with `cannot find -lFortranRuntime` where the Flang runtime
  library really is `flang_rt.runtime` (R built with clang and Flang 23 on Debian).

## [0.2.2] - 2026-12-07
### Fixed
- Rely on `R_HOME` env var first, then try `R RHOME`; panic if both fail.
- Map LLVM Flang's virtual `-lflang_rt.runtime` to `FortranRuntime` and `FortranDecimal`.
- Add `$R_HOME/lib` to the link search path when building for `wasm32-unknown-emscripten` (webR), where
  `R CMD config` reports library paths inside webR's virtual file system.
- Rerun the build script when `R_HOME` changes.

## [0.2.1] - 2025-02-02
### Fixed
- Reformatted code to conform to Rust formatting standards (no functional changes).

## [0.2] - 2025-02-02
### Fixed
- Detection of R to use when multiple versions present (thank you, Ivan Krylov!)

## [0.1] 2023-05-08
- Initial release
