When browsing the remark repo, various approaches exist converting html slides to pdf. The most convenient way is to print the slides to PDF using your web browser (e.g. `Ctrl + P` or `Command + P` in Google Chrome), but there are some aesthetic issues at the moment. See [this issue](https://github.com/gnab/remark/issues/50) for more details.

The one which is most automatable and reliable is [`decktape.js`](https://github.com/astefanutti/decktape). 
Please follow the README instructions to install it. 

You just need to make one command-line call (or use `system()` to stay in R) which looks as follows:

```r
system("phantomjs decktape.js slides.html slides.pdf")
```

There is also a Docker container that includes all dependencies if you are familiar with Docker and don't want to follow through the somewhat complex installation procedure.