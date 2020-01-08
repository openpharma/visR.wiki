We do not want to impose any specific styles on you, but suggeest to follow the Tidyverse Style Guide for any code you wish to contribute to the package.

You can find all details on [https://style.tidyverse.org/](https://style.tidyverse.org/).

## Function Names
Following the package architecture proposed in the [Package-Architecture Wiki Page](https://github.com/openpharma/visR/wiki/Package-Architecture), the package contains functions with dedicated tasks in the analysis and visualisation flow:

WARNING: the below naming conventions will likely change!

* **`vr_calc_x`**: estimator and data wrangling functions
* **`vr_plot_x`**: modular plotting functions without specific styling
* **`vr_style_x`**: modular styling functions defining aspects such as grid lines, color themes etc.