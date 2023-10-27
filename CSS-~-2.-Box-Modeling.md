## Table of Contents

1. [Introduction](#introduction)
2. [Box Modeling](#box-modeling)
   - [Width](#width)
   - [Height](#height)
   - [Padding](#padding)
   - [Margin](#margin)
   - [Border](#border)
   - [Box Sizing](#box-sizing)
   - [Border Radius](#border-radius)
   - [Overflow](#overflow)
   - [Display](#display)
   - [Visibility](#visibility)

---

## Width
The width property sets the width of an element. It determines how wide the content area of the element should be.
```CSS
p {
  width: 200px;
}
```
 
## Height
The height property sets the height of an element. It determines how tall the content area of the element should be.
```CSS
p {
  height: 100px;
}
```
 
## Padding
The padding property controls the spacing between the content and the element's border. It can have different values for each side (top, right, bottom, left) or be set as a single value for all sides.
```CSS
p {
  padding: 10px;
}
```
 
## Margin
The margin property specifies the space outside the element, creating separation from adjacent elements. Similar to padding, it can have different values for each side or a single value for all sides.
```CSS
p {
  margin: 20px;
}
```
 
## Border
The border property is used to define the element's border properties, including its width, style, and color.
```CSS
p {
  border: 1px solid #ccc;
}
```
 
## Box Sizing
The box-sizing property determines how an element's total width and height are calculated. It can have two values, content-box (default) or border-box. content-box calculates dimensions based on the content area, while border-box includes padding and border in the dimensions.
```CSS
p {
  box-sizing: border-box;
}

```
 
## Border Radius
The border-radius property rounds the corners of an element, creating curved edges. You can specify values for each corner individually or use a shorthand with one, two, or four values.
```CSS
p {
  border-radius: 10px;
}
```
 
## Overflow
The overflow property controls what happens when the content overflows the element's box. It can be set to values like hidden, scroll, or auto.
```CSS
p {
  overflow: scroll;
}
```
 
## Display
The display property defines how an element is displayed in the layout. It can take values like block, inline, inline-block, flex.
```CSS
p {
  display: inline-block;
}
```
 
## Visibility
The visibility property specifies whether an element is visible (visible) or hidden (hidden). When set to hidden, the element is hidden, but it still occupies space in the layout.
```CSS
p {
  visibility: hidden;
}
```
 












