# Manual conversion via Web Browser

When browsing the `remark` repo, various approaches exist converting HTML slides to PDF. One way is to print the slides to PDF using your web browser (e.g. `Ctrl + P` or `Command + P` in `Google Chrome`). There used to be some aesthetic issues, but they have been mostly solved ([#65](https://github.com/yihui/xaringan/issues/65)).

# Automated conversion using decktape

You may also consider automated solutions like [`decktape.js`](https://github.com/astefanutti/decktape). 
Please follow the README instructions to install it. 

You just need to make one command-line call (or use `system()` to stay in R) which looks as follows:

```r
system("`npm bin`/decktape remark slides.html slides.pdf") # decktape v2.5.0
```
