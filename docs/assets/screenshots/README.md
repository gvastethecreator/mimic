# Screenshot provenance

The four README images were captured on 2026-08-15 from the local Windows release build at 150% display scaling.

- Source media: an OpenAI Imagegen fixture created for this maintenance pass.
- Runtime: `target/release/mimic.exe` with FFmpeg 9.0 and OBS Virtual Camera detected.
- Live proof: Mimic entered `LIVE OUTPUT`, then returned to `Start virtual camera` before the app closed.
- Privacy: picture-in-picture stayed disabled and no physical camera was opened.
- Processing: the runtime captures were cropped and encoded as WebP; the interface itself was not reconstructed or retouched.

The generated source remains in the maintenance scratch area rather than the product repository because it is test input, not bundled product content.
