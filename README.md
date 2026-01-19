
## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

## Overview

### The challenge

Users should be able to:

- Meet Landing Page

### Screenshot

![Desktop](./Final-Result/Desktop-View.png)
![Mobile](./Final-Result/Mobile-View.png)

### Links

- Solution URL: (https://github.com/apsbundela/fem-meet-landing-page)
- Live Site URL: (https://apsbundela.github.io/fem-meet-landing-page/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- CSS Grid

### What I learned

#### USE Of Grid Area

#### Check viewport width
 - window.innerWidth

#### Why giving max-width 
 - Limits content width to 1600px
 - Keeps layout centered on large screens
 - Improves readability on wide displays

```css
    body {
      max-width: 1600px;
      margin: auto; // Equivalent to margin-left:auto; margin-right:auto;
    }
```

#### PROBLEM - Images was getting on different screen sizes

- Images have a natural aspect ratio (width : height) that should be preserved.
- Controlling both `width` and `height` (or `max-height`) can cause images to get cut on different screen sizes.
- For responsive images, always control **one dimension only**.
- Using `max-width: 100%` ensures the image never overflows its container.
- Using `height: auto` lets the browser automatically calculate height and maintain the correct aspect ratio.
- The safest rule for responsive images is:
  
  ```css
  img {
    max-width: 100%;
    height: auto;
  }


#### PROBLEM - How to give semi trasparent color over bacground Image

- `background-image` can have multiple layers (top to bottom).
- A `linear-gradient()` can be placed on top of an image to create a color overlay.
- The first background value is drawn **on top**, the last one is at the bottom.
- Using gradient overlays is better than `opacity` because text remains fully visible.

```css
footer {
  background-image:
    linear-gradient(
      hsl(195 37% 48% / 0.8),
      hsl(195 37% 48% / 0.8)
    ),
    url("./assets/desktop/image-footer.jpg");

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;

  padding: 4rem 1rem;
  color: white;
}


