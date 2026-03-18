# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Live Site URL: [see here!](https://3706188.github.io/RWD-Four-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid

### What I learned

I stucked in how to let my cards size keep changing while I zoom out my browser size, then I realized I should use flexible units instead of using fixed px:

```css
.before {
  grid-template-columns: repeat(3, 360px);
  /*before: 1,080px fixed (360px × 3)*/
}
.better {
  /*better: Shrinks with screen size*/
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(4, auto);
  /*And you can even just put auto in there*/
}
```

_New!!!_
when using (flex-direction:column;),I want my first row is on the left side(flex-start or not because it is default)but another is on the right side,using:

`align-self:flex-end;` !!

### Continued development

still not familiar with grid!!! need to practice more like do more examples

### AI Collaboration

GitHub Copilot

## Author

Frontend Mentor - [@yoyo](https://www.frontendmentor.io/profile/3706188)
