Image replacement is a technique for replacing a text HTML element with an image.

A canonical example is using an image for a website's title. Instead of doing the following:

```html
<h1><img src="logo.jpg" alt="Website Name"></h1>
```

The bare text element can be used:

```html
<h1>Website Name</h1>
```

And the text can be *replaced* with the image using the **Phark method of image replacement**:

```css
h1
{
    background: url(logo.jpg);
    height: 100px;
    text-indent: -9999em;
    width: 400px;
}
```

This has a number of benefits:

* Ensures the element is clear to users with a screen reader
* Maintains a [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns#HTML.2C_CSS.2C_JavaScript) between HTML and CSS