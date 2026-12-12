# Technical Analysis of an AI Documentary: *1859–2026*

Frame-level measurement and structural analysis of a 234-second code animation.

## Method

Source frames are sampled at a fixed rate and four metrics are computed per frame, compared against a control produced in-house:

| Metric | Definition | Reference |
|---|---|---|
| frame_diff | Mean absolute difference between adjacent frames | 2.29 |
| moving | Fraction of frames with motion | 0.774 |
| coverage | Fraction of non-black detail | 0.381 |
| luma | Mean luminance (0–255) | 31.7 |

Structural statistics: cut points, shot-length distribution, subtitle tiers and density, camera-motion types, color segmentation.

## Conclusion

The structure is a storyboard plus a renderer: each frame is determined by time t, and no cutting is required between shots. This accounts for two observations:

- A continuous passage of 47.8 s with no hard cut between 53.5 s and 101.2 s
- A 32 s interval without subtitles between 168 s and 200 s

## Copyright

Technical analysis only; no source footage or audio is included. Quoted frames and text are explicitly limited; see `NOTICE.md`.
