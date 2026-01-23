# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Blog preview card solution](#frontend-mentor---blog-preview-card-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [here](https://www.frontendmentor.io/solutions/blog-preview-card-T-enWC1ETG)
- Live Site URL: [here](https://andrewriverss.github.io/fm-blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

For this project I've learn new ways to improve the Accessibility in the website and also that the use of semantic html elements like time combine with his attribute datetime is a powerful way to make better websites in terms of SEO. Also I've learn about the flexibility of the css clamp function, using it not only for font sizes but also for the height of the blog card itself.

```html
<time datetime="2023-12-21" aria-label="December 21, 2023">21 Dec 2023</time>
```
```css
.blog-card {
    height: clamp(31.25rem, 30.7386rem + 2.2727vw, 32.5rem);
}
```

### Continued development

I will continue to explore how in the context of having multiple cards or blog cards, the heights can be variable depending on the content and therefore one has to be more precise in the measures to achieve greater uniformity in the cards, maybe even use CSS Grid.

### Useful resources

- [Fluid type scale calculator](https://utopia.fyi/type/calculator/) - This helped me to calcute the values for the clamp functions I used in the project.

## Author

- Website - [Andres Rios](https://andrewriverss.github.io/portfolio/)
- Frontend Mentor - [@andrewriverss](https://www.frontendmentor.io/profile/andrewriverss)
