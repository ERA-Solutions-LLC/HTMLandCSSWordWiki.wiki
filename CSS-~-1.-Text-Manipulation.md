## Table of Contents

1. [Introduction](#introduction)
2. [CSS Text Manipulation](#css-text-manipulation) 
   - [color](#color)
   - [font-family](#font-family)
   - [font-size](#font-size)
   - [font-weight](#font-weight)
   - [font-style](#font-style)
   - [text-align](#text-align)
   - [text-decoration](#text-decoration)
   - [text-transform](#text-transform)
   - [line-height](#line-height)
   - [letter-spacing](#letter-spacing)
   - [word-spacing](#word-spacing)
   - [text-indent](#text-indent)
   - [white-space](#white-space)
   - [text-direction](#direction)
   - [text-shadow](#text-shadow)

---

## Color
The color property is used to specify the color of text. You can set the text color using color names, hexadecimal color codes, RGB values, or other color notations.
```CSS
p {
  color: #FF5733;
}
```

## Font Family
The font-family property allows you to define the font family used for text within an element. You can specify multiple fonts in a comma-separated list, providing fallback options in case the preferred font is not available. 
```CSS
p {
  font-family: "Helvetica Neue", Arial, sans-serif;
}
```

## Font Size
The font-size property determines the size of text. You can set the size in various units, such as pixels (px), ems (em), percentages (%), and more.
```CSS
p {
  font-size: 18px;
}
```

## Font Weight
The font-weight property controls the thickness or boldness of the text. It can take values like "normal," "bold," or numeric values (e.g., 400 for normal, 700 for bold).
```CSS
p {
  font-weight: bold;
}
```

## Font Style
The font-style property defines the style of the font, such as italic or oblique. 
```CSS
p {
  font-style: italic;
}
```
 
## Text Align
The text-align property is used to specify the horizontal alignment of text within its container. It can be set to values like "left," "center," "right," or "justify." 
```CSS
p {
  text-align: center;
}
```
 
## Text Decoration
The text-decoration property controls text decoration, which includes options like underline, overline, and line-through.
```CSS
p {
  text-decoration: underline;
}
```
 
## Text transform
The text-transform property is used to alter the capitalization of text. It can be set to values like "uppercase," "lowercase," or "capitalize." 
```CSS
p {
  text-transform: uppercase;
}
```
 
## Line Height
The line-height property sets the height of a line of text, affecting the spacing between lines. It can be set in various units.
```CSS
p {
  line-height: 1.5;
}
```
 
## Letter Spacing
The letter-spacing property adjusts the spacing between characters, allowing you to increase or decrease the space between letters.
```CSS
p {
  letter-spacing: 2px;
}
```
 
## Word Spacing
The word-spacing property controls the spacing between words in a line of text.
```CSS
p {
  word-spacing: 4px;
}
```
 
## Text Indent
The text-indent property sets the indentation of the first line in a block of text.
```CSS
p {
  text-indent: 20px;
}
```
 
## White Space
The white-space property determines how white space is handled within an element. It can be set to values like "normal," "nowrap," and "pre," affecting the handling of spaces, line breaks, and tabs.
```CSS
p {
  white-space: pre;
}
```
 
## Text Direction
The direction property defines the text direction, allowing you to specify whether text is displayed from left to right (ltr) or right to left (rtl).
```CSS
p {
  direction: rtl;
}
```
 
## Text Shadow
The text-shadow property adds a shadow to text, providing emphasis and style. It takes values for horizontal and vertical shadow offsets, blur radius, and shadow color.
```CSS
p {
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
<!-- has a shadow that is 2 pixels to the right, 2 pixels down, with a blur radius of 4 pixels, and a shadow color with a 50% opacity -->
```
 










