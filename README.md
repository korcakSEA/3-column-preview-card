# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](![alt text](image.png))

### Links

- Solution URL: (https://github.com/korcakSEA/3-column-preview-card.git)
- Live Site URL: (https://korcaksea.github.io/3-column-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- [Tailwind](https://reactjs.org/) - Utility based CSS Framework

### What I learned

My major learning is usage of @apply and @utility directives and create custom CSS properties

To see how, you can check code snippets below:

```css
/* Text Preset 2 - Lexend Deca Regular - 15px - 165% - 0px */
@utility lexend-tp2 {
  font-family: var(--font-lex);
  font-weight: 400;
  /* regular */
  font-size: 0.9375rem;
  /* 15px */
  line-height: 165%;
  letter-spacing: 0px;
}

/* Card Container properties */
.card__container{
  @apply w-full lg:w-[307px] p-12 md:px-20 lg:p-12;
}

/* Styling for button: Used the @apply directive to inline any existing utility classes into custom CSS.
   Some of those classes are already exist in Tailwind but font familiy .
*/
@utility btn{
  @apply lexend-tp2;
  @apply transition-colors duration-400;
  @apply hover:bg-transparent hover:text-gray-100;
  padding: 0.5rem 2rem;
  background-color: hsl(0, 0%, 95%);
  border-radius: 1.5rem;
  height: 3rem;
  border: 2px solid hsl(0, 0%, 95%);
  cursor:pointer;
}
```

## Author

- Website - [My Portfolio](https://korcaksea.github.io/myPortfolio/#skills)
- Frontend Mentor - [@korcakSEA](https://www.frontendmentor.io/profile/korcakSEA)
