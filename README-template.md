# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
  - [Author](#author)

### Screenshot

![](./assets/images/Screenshot (2).png)

### Links

- Solution URL: (https://github.com/nouranelfar/Recipe-page)
- Live Site URL: (https://nouranelfar.github.io/Recipe-page/)


### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

```css
/*change the color of the number of the list item*/
ol li::marker{
    color: var(--Rose-800);
    font-weight: 600;
}

/*the default value is separate so , we need to change it to collapse 
to make borders to table rows.*/
table{
    border-collapse: collapse;
}

table tr{
    border-bottom: 1px solid var(--Stone-150);
}
```
### AI Collaboration

- What tools did I use ? ( ChatGPT)
- How did I use it ?( asking about changing the marker color and making borders to table rows)


## Author

- Frontend Mentor - [@nouranelfar](https://www.frontendmentor.io/profile/nouranelfar)
