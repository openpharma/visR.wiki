We do not want to impose any specific styles on you, but suggeest to follow the Tidyverse Style Guide for any code you wish to contribute to the package.

You can find all details on [https://style.tidyverse.org/](https://style.tidyverse.org/).

## Function Names
Following the package architecture proposed in the [Package-Architecture Wiki Page](https://github.com/openpharma/visR/wiki/Package-Architecture), the package contains functions with dedicated tasks in the analysis and visualisation flow:

WARNING: the below naming conventions will likely change!

### Granular functions
* **`vr_calc_x`**: estimator and data wrangling functions
* **`vr_plot_x`**: modular plotting functions without specific styling
* **`vr_style_x`**: modular styling functions defining aspects such as grid lines, color themes etc.

### Convenience functions
Convenience functions should start with `vr_` and then a descriptive name for the type of analysis, e.g., `vr_time_to_event` for a function visualising time to event results or `vr_attrition` for visualising cohort attrition.
