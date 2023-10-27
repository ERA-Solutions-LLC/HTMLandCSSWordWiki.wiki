## Table of Contents

1. [Introduction](#introduction)
2. [Background Manipulation](#background-manipulation)
   - [background-color](#background-color)
   - [background-image](#background-image)
   - [background-repeat](#background-repeat)
   - [background-position](#background-position)
   - [background-size](#background-size)
   - [background-attachment](#background-attachment)
   - [background-origin](#background-origin)
   - [background-clip](#background-clip)
   - [background-blur](#background-blur)
   - [background-filter](#background-filter)

---

## background-color
The background-color property is used to specify the background color of an element.
```CSS
p {
  background-color: #ffcc00;
}
```
 
## background-image
The background-image property sets the background image of an element. You can use an image file or a URL.
```CSS
p {
  background-image: url('background.jpg');
}
```
 
## background-repeat
The background-repeat property defines how the background image should repeat. Common values are repeat, no-repeat, repeat-x, and repeat-y.
```CSS
p {
  background-image: url('quote.png');
  background-repeat: no-repeat;
}
```
 
## background-position
The background-position property determines the starting position of the background image within the element's box.
```CSS
p {
  background-image: url('header-bg.jpg');
  background-position: center top;
}
```
 
## background-size
The background-size property controls the size of the background image. You can use values like cover, contain, or specific dimensions.
```CSS
p {
  background-image: url('article-bg.jpg');
  background-size: cover;
}
```
 
## background-attachment
The background-attachment property specifies whether the background image is fixed (fixed) or scrolls with the content (scroll).
```CSS
body {
  background-image: url('background.jpg');
  background-attachment: fixed;
}
```
 
## background-origin
The background-origin property defines the positioning origin of the background image within the element's box.
```CSS
p {
  background-image: url('section-bg.jpg');
  background-origin: padding-box;
}
/* the background image for <p> elements is positioned relative to the padding box */
```
 
## background-clip
The background-clip property sets the background painting area within the element. It can be set to border-box, padding-box, or content-box
```CSS
p {
  background-image: url('div-bg.png');
  background-clip: content-box;
}
```
 
## background-blur
The background-blur property applies a Gaussian blur to the background image or color.
```CSS
p {
  background-color: #333;
  background-blur: 5px;
}
```
 
## background-filter
The background-filter property applies graphical effects like blur, grayscale, or brightness to the background image or color.
```CSS
aside {
  background-image: url('aside-bg.jpg');
  background-filter: grayscale(50%) brightness(150%);
}
/*  the background image for <p> elements is desaturated (50% grayscale) and made brighter (150% brightness) */
```
 













