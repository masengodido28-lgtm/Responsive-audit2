# Responsiveness Audit Report

## Overview

The Mzansi Eats website was tested using Chrome DevTools at the following screen sizes:

* Mobile: 375px
* Tablet: 768px
* Desktop: 1280px

The desktop layout displayed correctly with no major responsiveness issues. Most issues were identified on the mobile device and tablet, where fixed widths and multi-column layouts caused content to overflow or become difficult to use.

---

## Issue 1: Hero Image Causes Horizontal Scrolling

### Screen Size

375px (Mobile)

### Problem

The hero image uses a fixed width of 1200px, which exceeds the width of mobile screens. This causes horizontal scrolling and prevents the page from fitting within the viewport.


### Fix Applied

Original CSS:

```css
.hero img {
    width: 1200px;
    height: 400px;
}
```

Updated CSS:

```css
.hero img {
    width: 100%;
}
```


## Issue 2: Menu Cards Overflow.

### Screen Size

 768px (Tablet)

### Problem

The menu section uses four fixed-width columns of 250px each. This requires more than 1000px of horizontal space and causes content overflow on smaller screens.


### Fix Applied

Original CSS:

```css
.card-grid {
    grid-template-columns: repeat(4, 250px);
}
```

Updated CSS:

```css
.card-grid {
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```


## Issue 3: Contact Section Too Wide for Mobile Screens

### Screen Size

375px (Mobile)

### Problem

The contact container uses a fixed width of 800px, which is wider than most mobile screens. This causes layout overflow and reduces usability.


### Fix Applied

Original CSS:

```css
.contact-inner {
    width: 800px;
}
```

Updated CSS:

```css
.contact-inner {
    width: 100%;
}
```


## Conclusion

The website was tested at mobile (375px), tablet (768px), and desktop (1280px) screen sizes. Three responsiveness issues were identified and resolved. The implemented fixes ensure that content scales appropriately across devices, improves readability on smaller screens, and eliminates horizontal scrolling.
