
### Unfiltered notes
1. Some parts of the code use tibbles, others data.frames. What should be agree on?
    - data.frames since we don't need the performance boost tibbles can give and it would add another dependence
2. pval to compare strata is missing - implement a function for table_one objects?
    - call add_pvalue on the table object and then render table?
    - Inverse as implemented in plot

