# Technical Analysis of an AI Documentary: *1859–2026*

![Timeline](figures/timeline.png)

## Subject

| Item | Content |
|---|---|
| Work | *【致敬人类】人们点燃火种，硅基触碰神迹：1859–2026* |
| Platform | Bilibili, BV1j8y8zgExn |
| Author | GPT白龍娘在运营 |
| Published | 2026-11-21 |
| Length | 7 min 49 s |
| Nature | Third-party technical analysis; no source video or audio included |

## Conclusion

The film is produced as a storyboard plus a renderer rather than as conventional animation. The three elements rank in importance as historical material, script, and rhythm; code is a part of the third.

## Division of labour

From the video description (retrieved via the Bilibili API):

> Script and material collection by GPT
> All animation shots written in code and compiled by Claude
> Music: The Cinematic Orchestra, *Arrival of the Birds & Transformation*
> Archive and imagery: public-domain collections, NASA, Pexels

| Stage | Executor |
|---|---|
| Topic, narrative structure, arrangement of 52 shots | Human + GPT |
| Script (full subtitle text) | GPT |
| Material collection | GPT |
| Animation code | Claude |
| Music selection, ethical annotations | Human |

The description also states that the "all checks passed" scene is a fictional device of the film itself. The fiction is explicitly declared, which is a matter of narrative ethics.

## Five measurements

### 1. Material composition

By seconds (`docs/02-narrative-zh.md`):

| Type | Share |
|---|---|
| Procedural graphics (mathematical visualization, counters, charts) | 40% |
| Archive (manuscripts, portraits, newspapers, books) | 18% |
| Screenshots (news, products, verification pages) | 17% |
| Generated imagery (candlelight, sea, aurora, Earth) | 16% |
| Live footage | 7% |
| Black frames / flashes | 3% |

Procedural graphics account for 40%; the remaining 55% is material engineering. Code cannot cover the whole image.

### 2. Subtitle tiers

Six tiers operate simultaneously: narration, quotation, data annotation, corner counter, source, time axis.

The central motion is accumulative growth: a sentence appears in two or three segments rather than as a whole.

```
33s  Before crossing the storm  he
36s  He staked his fate on this
     God would never let him
39s  He staked his fate on this
     God would never let him enjoy a false glory after death
```

### 3. Color segmentation

| Section | Dominant hue |
|---|---|
| Prologue (1859 manuscript) | Amber 30–63° |
| Mathematics (critical line) | Deep blue 210–220° |
| Evidence (eclipse, newspapers) | Warm white |
| Climax (breakthrough) | Emerald 154–189° |
| Closing (Earth) | Blue-green |

Section changes are accompanied by hard hue cuts, with no gradient transitions.

### 4. Shot length distribution

| Section | Mean shot length |
|---|---|
| 53–101 s, mathematics | Single 48 s shot, no hard cut |
| 170–186 s, climax | 0.2–1.6 s, 14 shots in 18 s |

The extremes differ by roughly 240×. A further 32 s between 168 s and 200 s carries no subtitles.

### 5. Sound

| Item | Result |
|---|---|
| Narration | None |
| Music | One commercial licensed track |
| Sound effects | No whoosh or impact material detected |
| Beat-matching | Audio flux at cut points only ~20% above a random baseline |

## Metrics

| Metric | Reference film |
|---|---|
| frame_diff | 2.29 |
| moving | 0.774 |
| coverage | 0.381 |
| luma | 31.7 |

Definitions and measurement scripts: `docs/04-metrics-zh.md`.

Methodological note: standard deviation of flat regions is unsuitable for information density; it rewards noise and depends on brightness. Structural coverage is closer to actual information content.

## Contents

| Path | Content |
|---|---|
| `docs/01-production-zh.md` | Division of labour and three counter-checks |
| `docs/02-narrative-zh.md` | Seven acts, full 52-shot table, material composition |
| `docs/03-audiovisual-zh.md` | Six subtitle tiers, color coding, cutting rhythm |
| `docs/04-metrics-zh.md` | Metric definitions, measurement scripts, thresholds |
| `docs/en/summary.md` | English summary of the four documents |
| `data/shots.json` | Exact time boundaries of 52 shots |
| `data/shot_metrics.json` | Per-shot luma, hue, text and edge metrics |
| `data/subtitle_stats.json` | Frame-level subtitle statistics |
| `data/cut_times.json` | Detected hard cut times |
| `figures/timeline.png` | Cuts, loudness, onset density, section structure |
| `figures/keyframes/` | Three quoted frames (copyright remains with the author) |
| `NOTICE.md` | Copyright and quotation notice |

## Uses

1. Reconstruct how such works are produced: script, typography, material, rhythm — not model capability
2. As a parameter reference for similar productions: subtitle tiers, color states, shot length distribution
3. As an evaluation scale: the four metrics can be used to check one's own films

## Notice

- This repository is technical commentary, not the original work; no source video or music is included
- Copyright of the original work remains with its creator, GPT白龍娘在运营
- Quotation is limited to illustration and commentary, with a small number of single frames and short passages, all attributed
- The original author may request removal via an Issue; removal within 24 hours
- Full terms in `NOTICE.md`

Repository text and data are released under MIT; quoted material remains under its original copyright.
