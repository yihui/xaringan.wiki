When browsing the remark repo, various approaches exist converting html slides to pdf. The most convenient way is to print the slides to PDF using your web browser (e.g. `Ctrl + P` or `Command + P` in Google Chrome). There used to be some aesthetic issues, but they have been mostly solved ([#65](https://github.com/yihui/xaringan/issues/65)).

You may also consider automated solutions like [decktape.js](https://github.com/astefanutti/decktape). 
Please follow the README instructions to install it. 

You just need to make one command-line call (or use `system()` to stay in R) which looks as follows:

```r
system("phantomjs decktape.js slides.html slides.pdf")
```

There is also a Docker container that includes all dependencies if you are familiar with Docker and don't want to follow through the somewhat complex installation procedure.