# Maintaining these resources

This repository contains a small companion library for the OneRepMaxTools website. Its original examples and worksheet are maintained here; the live site's SEO page copy and production implementation remain in the product project.

## When the calculator changes

If formula behavior, unit conversion, rounding, standard plates, RPE assumptions, or warm-up examples change:

1. Check the current product calculation implementation and its corresponding verification.
2. Recalculate every affected value in `docs/en/worked-examples.md` using the current implementation. Do not estimate an answer by eye.
3. Record the product source revision and check date in the examples file.
4. Recheck every calculator URL in the resource files and keep explanations consistent with the live page.
5. Review the source citations and license boundaries. Do not copy production code, user logs, the research paper, or third-party meet data into this repository.

The calculation implementation remains in the separate product repository. This resource repository does not contain a build step or a second copy of that source.

## Language and license

English is the user-facing language because the website currently targets English-speaking lifters. `README.zh-CN.md` is a Chinese project overview; it does not claim that the site or all guides have a Chinese translation. Original guides, fictional examples, and the worksheet are licensed under CC BY 4.0 as described in `LICENSE.md`. No code license is needed because this repository does not publish software code.
