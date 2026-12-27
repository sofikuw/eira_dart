## 0.2.0

Add iOS support.

- Build Eira for iOS device ARM64, simulator ARM64, and simulator x64.
- Bundle the iOS library through Flutter's native-assets framework pipeline.
- Publish iOS libraries with SHA-256 hashes in the native release workflow.
- Allow the release download repository to be set in `hook/eira_release.json`.

## 0.1.3

First public release.

- Load Eira scripts and supply modules from Dart.
- Call spells with `cast` and `castAsync`, and register synchronous and deferred Dart callbacks.
- Bundle the native Eira runtime for Windows, Linux, and Android with SHA-256 verification for downloads.
