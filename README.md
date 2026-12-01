# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](./Screenshot0.jpeg)

### Links

- Solution URL: [Solution URL](https://github.com/mh2000hm/product-preview-card-component-main)
- Live Site URL: [Live Site URL](https://mh2000hm.github.io/product-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Figma

### What I learned

I learned how to create responsive layouts using CSS media queries:
```css
/* tablet/desktop layout */
@media screen and (min-width: 48rem) {
  main {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
  }
}
```

I also learned to use the HTML picture element to choose between multiple images based on viewport width and height
```html
<picture>
  <source media="(min-width: 48rem)" srcset="./images/image-product-desktop.jpg">
  <img src="./images/image-product-mobile.jpg" alt="Promotional image of perfume product" class="product-img">
</picture>
```

I learned that flexbox could ignore the set width property of flex items. To prevent this I used the flex shorthand to set the flex-gorw, flex-shrink, flex-basis properties.
```css
@media screen and (min-width: 48rem) {
  picture {
    flex: 0 0 50%;

    /* shorthand for:
    flex-grow: 0;
    flex-shrink: 0;
    flex-basis: 50%;
    */
  }
}
```

### Continued development

I would like to strengthen my understanding of how flexbox works. I also would like to learn more about media queries.

### Useful resources

- [css-tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - This guide helped me solve the issue of flexbox shrinking the product img
- [web.dev](https://web.dev/learn/design/picture-element/) - This page helped me learn how to change images based on viewport properties
