# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshots

Mobile (375px)

![Mobile layout of the recipe page](./screenshots/375x667.png)

Tablet / small desktop (960px)

![Mid-size layout of the recipe page](./screenshots/960x1440.png)

Desktop (1280px)

![Desktop layout of the recipe page](./screenshots/1280x800.png)

### Links

- Solution URL: [GitHub repository](https://github.com/Tahinasoa/frontendmentor-recipe-page)
- Live Site URL: [GitHub Pages](https://tahinasoa.github.io/frontendmentor-recipe-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Media queries

### What I learned

**Changing the image spacing dynamically was the hardest part.** On mobile the image touches the edges of the screen, while on desktop it sits inside the card with padding. I solved it by storing the card padding in a CSS variable, using negative margins on the image to make it "escape" the padding, and redefining the variable inside a media query.

```css
:root {
  --card-padding: 2rem;
}

main {
  padding: 0 var(--card-padding) var(--card-padding);
}

main img {
  width: calc(100% + var(--card-padding) * 2);
  margin: 0 calc(var(--card-padding) * -1) var(--card-padding);
}

@media (min-width: 48rem) {
  :root {
    --card-padding: 2.5rem;
  }

  main img {
    width: 100%;
    margin: 0 0 var(--card-padding);
  }
}
```

**`border-collapse` surprised me.** A `border` on a `<tr>` did nothing at first. By default, tables use `border-collapse: separate`, which ignores borders on rows. Setting `border-collapse: collapse` on the table fixed it.

```css
.nutrition-table {
  border-collapse: collapse;
}

.nutrition-table tr {
  border-bottom: 1px solid var(--border-divider);
}
```

### Continued development

- Practice more with responsive layouts and choosing breakpoints based on content.
- Improve accessibility, for example hiding the table header visually without removing it for screen readers.

### AI Collaboration

I used Claude as a documentation tool rather than to write the code for me. I asked it to explain concepts (media queries, `border-collapse`, `:nth-of-type`, margin collapsing), and to review my CSS and point out mistakes. It worked well for understanding why something did not work. I wrote and adjusted the final code myself.

## Author

- GitHub - [@Tahinasoa](https://github.com/Tahinasoa)
- LinkedIn - [Tahinasoa Randrianarimanana](https://www.linkedin.com/in/tahinasoa-randrianarimanana-95aa07282/)
