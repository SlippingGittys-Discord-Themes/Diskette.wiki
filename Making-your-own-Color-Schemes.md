Diskette is a theme I created on top of another theme that I made, that theme being **notheme**. 

For this reason, making your own color schemes can be a bit perplexing at times. I could've made the conscious effort to better decouple the two *or* even written this theme from scratch, just for the sake of more granular control for the end user... but just like the reason I'm unemployed, I am one lazy mother fucker.

### From here on out, the assumption is that you're going to have **Diskette.theme.css** open in your favorite text editor of choice. I'll be using VSCode.

# Making your own Color Scheme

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
  --bordersW: rgb(200, 65, 200);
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

## Window Borders

This is something that users are allowed to **enable** on their own ends from the Diskette.theme.css file, regardless if this is something your Color Scheme includes or not. 

Right now, this feature is **Windows only**. Linux users and macOS users who would know how to make this look good, feel free to reach out <3

### How to enable

Open **Diskette.theme.css** in a text editor, and then change `--showBorders: hidden;` to ``--showBorders: N/A;``

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/aca79c8a-77c2-402f-84e0-dd2583cfc2e1)

### If your Color Scheme supports this, you'll get a result like this

![image](https://github.com/SlippingGittys-Discord-Themes/Diskette/assets/76500838/9c28e536-3e13-4fcc-912a-e6831708892c)

Color Schemes with this border **will** have the `--bordersW` variable in their .css file, typically organized under `/* Accents */`.

- `--bordersW` variable must have a color (HEX/RGBA/"color").
- `border:` **must** include `var(--bordersW)`, followed by the **border type** and how **thick it is**. 
   - **in example:**

```css
/* Accents */
:root {
  --accent: rgb(0, 255, 221);
  --accent-hover: rgba(8, 0, 56, 0.977);
  --accent-selected: rgb(18, 0, 83);
  --accent-focused: rgb(29, 0, 46);
  --borders: rgb(200, 65, 200) 1px solid;
  --bordersH: rgb(255, 85, 255);
  --bordersW: rgba(200, 65, 200); 
}

/* Window Border for Windows */
.platform-win body::before {
  border: var(--bordersW) 2px solid;
  border-radius: 1px;

/* The following can generally be ignored, feel free to play with this if you want.
 This basically just keeps the border where it should be. */
  content: "";
  position: fixed;
  width: 100%;
  height: 100%;
  box-sizing: border-box;
  pointer-events: none;
  z-index: 9999;
  visibility: var(--showBorder, visible);
}
```

### How to change the text colors?

use the following variables

```css
/* replace "red" with your desired color */
.theme-dark {
    --text-normal: red;
    --text-muted: red;
    --interactive-active: red;
    --interactive-hover: red;
    --interactive-muted: red;
    --interactive-normal: red;
    --header-primary: red;
    --header-secondary: red;
    --channels-default: red;
    --channel-icon: red;
    --input-placeholder-text: red;
    --channel-text-area-placeholder: red;
}
```


