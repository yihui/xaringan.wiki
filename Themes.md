A theme typically consists of two CSS files foo.css and foo-fonts.css, where foo is the theme name. 

## How to Use

To use a theme, you can specify the css option as an array of CSS filenames (without the .css extensions), e.g.

```
output:
  xaringan::moon_reader:
    css: [default, metropolis, metropolis-fonts]
```

If you want to contribute a theme to xaringan, please read [this blog post](https://yihui.name/en/2017/10/xaringan-themes/).

## Avaliable Themes

`xaringan` comes with the default theme as well as user contributed themes. You can see all of the currently 
available themes using `names(xaringan:::list_css())`:

```
 [1] "chocolate-fonts"  "chocolate"        "default-fonts"   
 [4] "default"          "duke-blue"        "hygge-duke"      
 [7] "hygge"            "kunoichi"         "lucy-fonts"      
[10] "lucy"             "metropolis-fonts" "metropolis"      
[13] "middlebury-fonts" "middlebury"       "ninjutsu"        
[16] "rladies-fonts"    "rladies"          "robot-fonts"     
[19] "robot"            "rutgers-fonts"    "rutgers"         
[22] "shinobi"          "tamu-fonts"       "tamu"            
[25] "uo-fonts"         "uo"   
```

## Theme Showcase

Below are screenshots of some of the available themes. 

### Rutgers

![rutgers](https://raw.githubusercontent.com/jvcasillas/ru_xaringan/master/img/ex/rutgers_showcase.gif)

### middlebury

![middlebury](https://raw.githubusercontent.com/jvcasillas/midd_xaringan/master/img/ex/middlebury_showcase.gif)

### lucy

![lucy](https://user-images.githubusercontent.com/1747068/46748728-3877f300-cc82-11e8-8f85-89dce4b510d7.png)

### kunoichi

![kunoichi](https://github.com/emitanaka/ninja-theme/raw/master/docs/images/kunoichi-showcase.gif)

<!--
![kunoichi](https://user-images.githubusercontent.com/1747068/46748909-b2a87780-cc82-11e8-8a47-7a2f17f907fa.png)
-->

### chocolate

![chocolate](https://user-images.githubusercontent.com/1747068/46749034-eedbd800-cc82-11e8-8c7e-527a6d97a23b.png)
