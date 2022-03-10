# Agenda
1. Riskmetric badge is not rendered correctly ([#337](https://github.com/openpharma/visR/issues/337))
2. Use CRAN as `main` ([#331](https://github.com/openpharma/visR/issues/331), [#333](https://github.com/openpharma/visR/issues/333))

# Notes

## 1. Riskmetric badge is not rendered correctly ([#337](https://github.com/openpharma/visR/issues/337))
* @timtreis: `riskmetric` is not working properly in its current (default) release, therefore we're now explicitly loading an older still working version when generating the README. Issue is "fixed" but I'll leave it open since we should default to the most modern branch and I want more people to be aware of this technical debt in case I forget.

## 2. Use CRAN as `main` ([#331](https://github.com/openpharma/visR/issues/331), [#333](https://github.com/openpharma/visR/issues/333))
* @timtreis: The docs (https://openpharma.github.io/visR/) are rendered based on `main`. By not actually having `main` as our dev branch, it is basically never updated. Do we want that page to reflect CRAN or our current dev version?

