# Notes
* On Friday we want to finish on wrapping things up -> Testing & Doc
* Do we fail the CRAN checks?
  * do we fail if there is a single note?
  * What EXACTLY are the CRAN requirements?
* Once the code doesn't change anymore, we should delete all .svg and rerun all vdiffr cases
* What stage is plotly at?
  * plotly_A -> Conversion with ggplotly is almost ready, needs to be ported to new API -> Rebecca
    * Make sure it works, test on vignette
  * plotly_B -> Rebuild plot from survival object without ggplot
    * apparently ggplot is slow with shiny applications? Could add value
    * Marc is talking to someone that could be useful
    * not a priority for CRAN release
  * plotly_C -> plotly_A fails when risktable is present
    * Steven has a plan, but it takes time -> postponed for after CRAN
* Test when and how we can add base ggplot stuff?