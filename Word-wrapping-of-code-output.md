Code is put into the `pre` div instead of `p` (normal text).
The former does not have word wrap enabled and this might cause text to overflow the slide.
I am  (@pat-s) are not aware of any working R-based solutions (e.g. _knitr_ options) right now.

To prevent that, turn on word wrap in the `pre` div by using the following CSS redefinition:

```css
pre {
  white-space: pre-wrap;
}
```

<details>
<summary>Without word wrap</summary>

![2019-09-20-174359_screenshot](https://user-images.githubusercontent.com/8430564/65340731-265f3e00-dbcf-11e9-8470-3456ad8c8359.png)

</details>
<details>
<summary>With word wrap</summary>

![2019-09-20-174256_screenshot](https://user-images.githubusercontent.com/8430564/65340747-32e39680-dbcf-11e9-877a-3431d8e759de.png)


</details>