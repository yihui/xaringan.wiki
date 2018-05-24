
# Deploying Your Slides Online


> I web, therefore I am ~a spiderman~
> -yihui


Cool kids will dump their xaringan slides online and never bring a usb stick to their group meetings. Besides, when there exist free services like [`netlify`](https://www.netlify.com/) and [`github pages`](https://pages.github.com/), there's no reason not to do that.

[Here is an example by Anna Kennedy](http://annaken.github.io/hosting-revealjs-presentation-github-pages)

If you have problems during deploying your xaringan online, here are some tips that might be of help, or maybe not:

# Tips

1.  Host slides on netlify: google fonts defined in CSS are not displaying correctly.

This is because the `@import` rule for google fonts must be on top of your css file, but netlify would **by default** bundle your multiple css files into one, so the rules will not work. see [issue #141](https://github.com/yihui/xaringan/issues/141)