To Dos visR on CRAN

- **Finalize API discussion**

- **Attrition code** to new API
  - table
  - barchart with labels
  - flowchart
    - fix bug in how to integrate into report (vignette)
    - evaluate if there is a way to implement in ggplot)

- **Table 1** to new API
  - convert to S3
  - fix bug in DT table1 caption

- **KM Model**
  - vr_KM_est
    - Add CNSR and AVAL to argument lists + adjust the code/documentation for this
    - write unit testing 
  - vr_plot
    - Test transformations
    - Write unit tests
  - get_quantiles
    - Verify
    - Write unit tests
  - Trend test + Equality across strata [Steven]
    - Verify
    - Finish function
    - Write unit testing
  - Risktable
    - When min_at_risk = 0 show all information up untill last tick mark
    - How to write unit test?


- **Cox PH model** integration
  - Summary table
  - Add annotation to KM plot

- **Unit tests for all functions**

- **Get CI/CD Workflow to successfully build package**

- **Expand vignettes**
  - Provide example data set
  - One for each major feature
  - Update example TTE analysis