## Deploying Your Slides Online

> I web, therefore I am ~a spiderman~
> -yihui

Cool kids will dump their xaringan slides online and never bring a usb stick to their group meetings. Besides, when there exist free services like [`netlify`](https://www.netlify.com/) and [`github pages`](https://pages.github.com/), there's no reason not to do that.

[Here is an example by Anna Kennedy](http://annaken.github.io/hosting-revealjs-presentation-github-pages)

If you have problems during deploying your xaringan slides online, here are some tips that might be of help.

## Tips

### Importing fonts when hosting your slides on [Netlify]

[Netlify]: https://netlify.com
[google-fonts]: https://fonts.google.com

The `@import` rules for any imported fonts – for example from [Google Fonts][google-fonts] – need to be at the top of your CSS file. [Netlify] bundles multiple CSS files into a single file **by default**, so order the CSS files in your YAML header in xaringan such that the fonts are imported first. For example: `css: ["default-fonts", "default"]`. See [issue #141](https://github.com/yihui/xaringan/issues/141) for more details.

### Fonts might be different after render locally and on web server

It can happens that same Rmd document rendered with same `xaringan` version will produce different fonts on local machine and remote server. The reason is likely to be external source of fonts, as can be observed in [default-fonts.css](https://github.com/yihui/xaringan/blob/master/inst/rmarkdown/templates/xaringan/resources/default-fonts.css). Setting up web server with tool like [servr](https://github.com/yihui/servr) is likely to solve issue on the side of your local machine. Another way is to use fonts that does need to be downloaded from external source.