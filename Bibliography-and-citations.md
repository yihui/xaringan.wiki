It is possible to cite sources from a `.bib` file using the `RefManageR` package. 

Setup the `BibOptions` at the beginning of your slides. Here is an example: 

    ```{r, load_refs, echo=FALSE, cache=FALSE}
    library(RefManageR)
    BibOptions(check.entries = FALSE, 
               bib.style = "authoryear", 
               cite.style = 'alphabetic', 
               style = "markdown",
               hyperlink = FALSE, 
               dashed = FALSE)
    myBib <- ReadBib("./myBib.bib", check = FALSE)
    ```

Now you can cite any entry from your `.bib` file inline using `Citet()`, `Citep()`, `AutoCite()`, etc. (see [RefManageR](https://github.com/ropensci/RefManageR) for more information). 

In order to automatically generate your bibliography, use the `PrintBibliography()` function inside a knitr chunk in the slide where you would like the references to appear. The function will search the entire `.Rmd` document for your citations and include them in the output. Here is an example: 

    # References

    ```{r, 'refs', results='asis', echo=FALSE}
    PrintBibliography(myBib)
    ```

As of `RefManageR` version 1.1.0 you can restrict the output using the `start` and `end` arguments. This is useful if your .Rmd file includes too many citations to fit in a single slide. 

    PrintBibliography(bib, start = 1, end = 7)






