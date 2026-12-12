# English Summary

The four analysis documents are written in Chinese. This file summarizes their content.

## 01 · Production method

The division of labour is recovered from the video description and from three counter-checks:
1. Frame-level rendering artifacts consistent with code-generated graphics rather than video editing
2. Subtitle growth patterns consistent with programmatic animation rather than manual keyframing
3. Absence of sound design and beat-matching consistent with a single music track used as a bed

Conclusion: the film is produced as a storyboard plus a renderer. The description states that the script and material collection were done with GPT, and all animation shots written in code with Claude.

## 02 · Narrative structure

Seven acts, 52 shots. Highlights:

- Material composition by seconds: procedural graphics 40%, archive 18%, screenshots 17%, generated imagery 16%, live footage 7%, black frames 3%
- Shot lengths: a single 48 s shot in the mathematics section (53–101 s) versus 14 shots in 18 s during the climax (170–186 s)
- A 32 s interval without subtitles between 168 s and 200 s

## 03 · Audiovisual language

- Six subtitle tiers operating simultaneously: narration, quotation, data annotation, corner counter, source, time axis
- Accumulative growth: sentences appear in two or three segments
- Color segmentation by section: amber (prologue), deep blue (mathematics), warm white (evidence), emerald (climax), blue-green (closing)
- Hard hue cuts at section changes, no gradient transitions
- No narration, no sound effects, weak beat-matching

## 04 · Quantitative method

Four metrics measured on source frames:

| Metric | Definition |
|---|---|
| frame_diff | Mean absolute difference between adjacent frames |
| moving | Fraction of frames with motion above a threshold |
| coverage | Fraction of pixels carrying local structure |
| luma | Mean luminance (0–255) |

Reference values: 2.29 / 0.774 / 0.381 / 31.7.

Measurement must be performed on source frames, not on encoded video: encoding alters grain distribution and therefore the measured values.

Flat-region standard deviation is rejected as an information-density metric: it rewards noise and depends on overall brightness. Structural coverage is used instead.
