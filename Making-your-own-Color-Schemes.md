Diskette is a theme I created on-top of the base of another theme that I made, that being **notheme**. 

For this reason, making your own color schemes can be a bit perplexing at times. I could've made the conscious effort to better decouple the two *or* even written this theme from scratch, just for the sake of more granular control for the end user... but just like the reason I'm unemployed, I am one lazy mother fucker.

### From here on out, the assumption is that you're going to have **Diskette.theme.css** open in your favorite text editor of choice. I'll be using VSCode.

# Making your own theme profile

```css
/* Background Colors */
:root {
  --projectCabBackground: rgb(0, 0, 0);
  --projectCabBackground2: var(--projectCabBackground);
  --projectCabTextBackground: var(--projectCabBackground);
  --projectCabTitleBar: var(--projectCabBackground);
  --projectCabHover: var(--accent-focused);
}

/* Accents */
:root {
  --accent: rgb(0, 255, 221);
  --accent-hover: rgb(124, 124, 124, 0.977);
  --accent-selected: rgb(49, 49, 49);
  --accent-focused: rgb(49, 49, 49);
  --borders: rgb(200, 65, 200) 1px solid;
  --bordersH: rgb(255, 85, 255); 
}
```

Each one of these variables controls different elements in this theme. These variables are separated and commented into two categories, that being "Background Colors", and "Accents".

- **Background Colors** control the **background**

- **Accent** colors control the colors of **icons**, **borders**, and **selected and hovered elements**.

In this CSS code block above, we have some of our variables being aliased into other variables. 

This means that when we change the color for `--projectCabBackground`, we are changing the colors of all the variables to that same color as well.

## Here is what the above code block gives us.

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/d9315df2-3003-4a5f-b357-8eaeb99ee45f)

### Let's go back to the text block. 

You can change the top variable `--projectCabBackground` to whatever you like, like so:

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/76c37685-1813-4486-bfe9-7de264d9991f)

### and it'll end up like this 

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/1cc548db-e39f-4c1c-bbc8-a623d9240c52)

### Now lets change some of the accent variables. 

  * `--accent` controls the *accent* color.
  * respectively, the rest of `--accent-` variables speak for themselves

  * `--borders` controls the *border* colors, and `--bordersH` controls the color of the borders when *hovered* over.

## Here's what our theme looks like now

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/baa6bbd5-75a6-44ce-9c50-8d44aff5bccc)

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/9c2abec2-83ea-4da0-b50d-c4edcb4ff5d6)


