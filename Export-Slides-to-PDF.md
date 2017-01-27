When browsing the remark repo, various approaches exist converting html slides to pdf. See [this issue](https://github.com/gnab/remark/issues/50).

The one which is most automatable and reliable is [`decktape.js`](https://github.com/astefanutti/decktape). 
Please follow the README instructions to install it. 

You just need to make one command-line call (or use `system()` to stay in R) which looks as follows:

```r
system("~/tools/decktape-1.0.0/phantomjs ~/tools/decktape-1.0.0/decktape.js ~/path/to.html ~/path/to.pdf")
```


# Export with local images

If you inserted local images in your `xaringan` presentation, you need to do modify your html file. In detail, you need to change the relative image paths to full paths. Since `xaringan` does not support full image paths but only relative ones with respect to the root directory of `inf_mr()`, there is no other way than directly editing the html file. 

You can use the following R script to fully automate your path changes and PDF export:

```r
library(rvest)
html_object = read_html("~/path/to.html")

# replace relative image paths with full paths
html_object <- gsub("/relativeImagePath", "/fullImagePath", html_object)

# read again html file, otherwise `write_html()` does not work
html_object = read_html(html_object)

# write html
write_html(html_object, "~/path/to.html", format = "as_html")

# export to PDF
system("~/tools/decktape-1.0.0/phantomjs ~/tools/decktape-1.0.0/decktape.js ~/path/to.html ~/path/to.pdf")
```