# Changelog

## 0.2.0

- Stricter checks: `thresholds` that is not an object and `skip` that is not a list now reject with a clear `TypeError`. Before, `thresholds: 0.9` was ignored and the preset limits were used, and `thresholds: null` or `skip: 3` failed with an unrelated message.
- Fixed: a preset named after an object method, such as `toString`, was accepted and failed every photo with `min undefined`, also from the command line. It is now an unknown preset, with exit code 2. A threshold with such a name was ignored and is now rejected.
- Fixed: the exposure hint could say the opposite of the problem. Blown-out paper on a dark desk was called too dark, with advice to add light. The hint now follows what lowered the score. Scores and verdicts are unchanged.
- README: corrected the claim that a white page is never counted as overexposed. Paper that is pure white in the file fails exposure and can fail glare. There is a new section on limitations.
- Requires blur-score and exposure-score 1.1.0, and contrast-score, glare-score, shadow-score and skew-score 1.2.0, which contain fixes of their own.
- Set the package homepage to https://ocr-ready.vijaymisal.tech.

## 0.1.4

- Update the blur, contrast, exposure, glare, shadow and skew score dependencies to their latest versions.
- README uses the default badge style.

## 0.1.3

- Set the npm `author` field to Vijay Misal (https://github.com/vjymisal0).

## 0.1.0

- Initial release: `checkOcrReady` and `isOcrReady` run sharpness, exposure, contrast, glare, shadow and skew checks in one call.
- Presets `document`, `kyc-id`, `receipt` and `a4-scan`, with per-threshold overrides and `skip`.
- Exposure and shadow checks tuned so white paper and text lines are not flagged.
- `ocr-ready` CLI with human and `--json` output.
