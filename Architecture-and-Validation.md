# Pelagic-Globe — Architecture, Modules & Validation

**Version**: `1.1.0`  
**Repository**: `crvscience-pelagic-globe`

## Source Modules (`src/`)
- `src/air_sea.rs`
- `src/app.rs`
- `src/coastlines.rs`
- `src/currents.rs`
- `src/enso.rs`
- `src/globe_wgsl.rs`
- `src/icon.rs`
- `src/kinematics.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/raster.rs`
- `src/spectral.rs`
- `src/spilhaus.rs`
- `src/storage.rs`
- `src/thermodynamics.rs`

## Test Suites (`tests/`)
- Inline `#[cfg(test)]` unit tests in `src/`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/pelagic-globe-3d-ocean-spilhaus-enso.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
