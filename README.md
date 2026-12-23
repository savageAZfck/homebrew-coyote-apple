# Homebrew tap for coyote-apple

This tap installs `coyote-apple` and the standalone `verify_proof` checker on Apple Silicon Macs.

## Install

```bash
brew tap savageAZfck/coyote-apple
brew trust savageAZfck/coyote-apple
brew install --formula savageAZfck/coyote-apple/coyote-apple
```

## Test

```bash
brew test coyote-apple
```

The test checks:

- strict code signatures on both binaries
- `caps --deny` and `caps --deny=...` reject a denied capability
- `revcheck --tol 0` gives `max_diff: 0.000000`
- installed files match `SHA256SUMS` bit-for-bit

## What it installs

- `coyote-apple`
- `verify_proof`
- `LICENSE`
- `README.md`
- `SHA256SUMS`

## Requirements and limits

- Apple Silicon (`arm64`) and macOS only.
- No Python, LLVM, Clang, or Xcode is needed to install or run the package.
- The binaries are ad-hoc signed because this distribution has no Apple Developer ID and is not notarized. macOS Gatekeeper may show a warning on first run.
- `coyote-apple` is source-available under a proprietary license with commercial-use restrictions. See `LICENSE` in the installed package or the main repository:
  https://github.com/savageAZfck/coyote-apple
- The package does not phone home. It sends no telemetry and makes no update checks.

## Release

Version `0.1.0` is fetched from:

https://github.com/savageAZfck/coyote-apple/releases/download/v0.1.0/coyote-apple-0.1.0-arm64-apple-darwin.tar.gz

SHA-256:

```text
cf5a6c4416e758dd0d52c31eb905faab04bbaf09454576d5cc6384ac12703274  coyote-apple-0.1.0-arm64-apple-darwin.tar.gz
```
