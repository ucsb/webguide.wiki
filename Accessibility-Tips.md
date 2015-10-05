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

When using an icon font (for example, [Font Awesome](https://fortawesome.github.io/Font-Awesome/)), ensure that the purpose of the icon is also clear to users with a screen reader. You can either include explanatory text alongside the icon:

```html
<i class="fa fa-star"></i> Star
```

Or provide an `aria-label` attribute if the icon is standing on its own:

```html
<i class="fa fa-bars" aria-label="Menu"></i>
```