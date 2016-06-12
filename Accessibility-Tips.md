The content on this page will serve as a place to collect accessibility tips for a possible future update of the [UCSB Web Accessibility Guidelines (PDF)](http://webguide.ucsb.edu/media/web-accessibility-guidelines.pdf).

Unless otherwise noted, all of the information on this page should be considered a _draft_.

## Always Use a Label or Accessible Alternative for Input Fields

(See issue [#30](https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/30))

Every input should have a label:

```html
<label for="user-first-name">First Name</label>
<input type="text" name="first-name" id="user-first-name">
```

This ensures that the purpose of your `input` can be determined by assistive technologies, like screenreaders.

Sometimes, you may have a case where it's not practical to include a `label`. For example, in a simple search form:

```html
<label for="search-terms">Search Terms</label>
<input type="text" name="search-terms" id="search-terms">
<input type="submit" value="Search">
```

In this example, it's redundant to include a `label` for the `input` where a user enters search terms since it's _visually_ clear that a user should enter search terms in this field.

However, you still want to include _some_ alternative to a label. Otherwise, a user using a screenreader will not understand the purpose of the field until they switch focus to the submit button.

In this case, you can use the `aria-label` attribute:

```html
<input type="text" aria-label="Search Terms" name="search-terms" id="search-terms">
<input type="submit" value="Search">
```

## Ensure Accessibility of Icon Fonts

(See issue [#31](https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/31))

When using an icon font (for example, [Font Awesome](https://fortawesome.github.io/Font-Awesome/)), ensure that the purpose of the icon is also clear to users with a screen reader. You can either include explanatory text alongside the icon:

```html
<i class="fa fa-star"></i> Star
```

Or provide an `aria-label` attribute if the icon is standing on its own:

```html
<i class="fa fa-bars" aria-label="Menu"></i>
```

## Nest Headings Properly

(See issue [#54](https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/54))

When using heading elements (`h1`-`h6`), follow two rules:

* Only use a single `h1` element on a page
* Lower level headings should appear below/within higher level headings (for example, a `h3` after an `h2`)

For example, the following example uses heading elements properly:

```html
<h1>Gaucho Club</h1>

<h2>About Us</h2>

<h3>Our Mission</h3>

<h3>Our Story</h3>

<h2>Members</h2>

<h2>In the News</h2>
```

The HTML5 specification _used_ to allow for the use of multiple `h1`s on a page, but this approach [never gained support](http://html5doctor.com/computer-says-no-to-html5-document-outline/). Thus, the rules above should still be followed, even with the use of newer HTML5 elements:

```html
<h1>Gaucho Club</h1>

<section>
    <h2>About Us</h2>

    <h3>Our Mission</h3>

    <h3>Our Story</h3>
</section>

<h2>Members</h2>

<aside>
    <h2>In the News</h2>
</aside>
```

## Ensure "Read More" Links Are Accessible

(See issue [#56](https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/56))

When providing a "Read More" link for content, ensure that assistive technology users can parse the connection between the "Read More" link and its parent content by providing an `aria-labelledby` attribute:

```html
<h2 id="headline">Gauchos Win Again</h2>

<p>The Gauchos have done it again! <a href="/gauchos-win-again" aria-labelledby="headline">Read More</a></p>
```