
### Unfiltered notes
1. Some parts of the code use tibbles, others data.frames. What should be agree on?
    - data.frames since we don't need the performance boost tibbles can give and it would add another dependence
2. pval to compare strata is missing - implement a function for table_one objects?
    - call add_pvalue on the table object and then render table?
    - Inverse as implemented in plot
3. function names are quite long?
    - shorten terms like "table" to "tbl"?
    - remove "vr_"?
    - be less explicit in the names?
    - Not yet a fixed solution, but we should try to do it early
4. solution for unit testing in R?
    - Steven will share his knowledge about testthat with Rebecca
    - Marc will check in on people that might be able to give quality info on CI/CD
        - Do it on the 16.12? Mark will send a mail
5. authoring notes on individual R files?
    - Include refactoring as authorship?
        - No, remove such metadata from files and track in GitHub history
6. timeline - target date for CRAN release?
    - We should go through the todos to decide what we **need** for the release and what are just nice-to-haves?
        - documentation documentation documentation
        - more extensive testing -> Alex and Steven will work on some examples?
    -  Charlotta and Rebecca will poach on Nathaniel :D
    
