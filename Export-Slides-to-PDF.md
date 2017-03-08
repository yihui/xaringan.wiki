When browsing the remark repo, various approaches exist converting html slides to pdf. See [this issue](https://github.com/gnab/remark/issues/50).

The one which is most automatable and reliable is [`decktape.js`](https://github.com/astefanutti/decktape). 
Please follow the README instructions to install it. 

You just need to make one command-line call (or use `system()` to stay in R) which looks as follows:

```r
system("phantomjs decktape.js slides.html slides.pdf")
```
