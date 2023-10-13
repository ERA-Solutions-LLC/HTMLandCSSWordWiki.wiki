# Table of Contents
1. [Introduction](#introduction)
2. [Document Content](#document-content)
   - [`<body>`](#body)
   - [`<div>`](#div)
   - [`<span>`](#span)
   - [Headings](#headings)
   - [`<p>`](#p)
   - [`<br>`](#br)
   - [`<hr>`](#hr)
   - [`<pre>`](#pre)
   - [`<blockquote>`](#blockquote)
   - [`<q>`](#q)
   - [`<ul>`](#ul)
   - [`<ol>`](#ol)
   - [`<li>`](#li)
   - [`<cite>`](#cite)
   - [`<abbr>`](#abbr)
   - [`<address>`](#address)
   - [`<time>`](#time)
   - [`<mark>`](#mark)
   - [`<em>`](#em)
   - [`<strong>`](#strong)
   - [`<small>`](#small)
   - [`<sub>`](#sub)
   - [`<sup>`](#sup)

---
# Introduction
In this section, you will find explanations and examples for each of the following HTML elements. Each element is presented along with its usage within an HTML document, so you can see how it fits into the overall structure of a webpage. Whether you're a beginner learning HTML or an experienced developer looking for quick reference, this section will help you understand and use these document content elements effectively.

## Document Content
Document content elements are used to create and structure the visible content of a web page.

## `<body>`

The `<body>` element contains the visible content of the web page, including text, images, links, and other elements. It encompasses all the content that users see in their web browsers. There can be multiple bodies to a web page for multiple bodies of content. 
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body> <!--Starting a body of content for the web page-->
      <p>This is the main content of my page.</p> <!--Content of the body-->
   </body> <!--End of the body-->
</html>
```

## `<div>`
The `<div>` element is a block-level container used to group and structure content within an HTML document. It is often employed for layout, styling, and organization of content into separate blocks or divisions.
Unlike the `<span>` element, which is inline, the `<div>` element creates a block-level container that can contain other block-level or inline elements. It is frequently used in combination with CSS to create columns, sidebars, or other layout components.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body> 
      <div> <!-- Block level container to group anything inside of it-->
         <p>This is a paragraph</p>
      </div>

      <div> <!-- Will be separated from the first container-->
         <p>This is a second paragraph</p>
      </div>
   </body> 
</html>
```

## `<span>`
The `<span>` element is an inline container used to apply styles or scripting to specific portions of text or inline elements. It does not inherently affect the layout or appearance of the content but serves as a hook for CSS styling or JavaScript interactions.
It's typically used to target and style a specific portion of text within a larger block of content. For example, you can change the color or font style of a specific word or phrase within a paragraph without affecting the surrounding text.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body> 
      <p>This is a <span style="color: blue;">blue</span> word.</p> 
      <!-- This will specifically target this section of span -->  
   </body> 
</html>
```

## Headings
Headings define the structure and hierarchy of content, with `<h1>` being the highest (most important) and `<h6>` the lowest.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <h1> Welcome to My Web Page </h1> <!--The headings will grow smaller in size when h1 increases-->
      <h2> This is my web page </h2>
      <h3> Introduction </h3>
      <h4> What is this web page </h4>
      <h5> Contact this web page </h5>
      <h6> Resources </h6>
   </body>
</html>
```

## `<p>`
The `<p>` element represents a paragraph of text, allowing you to organize and format textual content.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>This is a paragraph.</p> <!--Will create a paragraph of text in the body-->
   </body>
</html>
```
 
## `<br>`
The `<br>` element inserts a line break within text, forcing content after it to appear on the next line.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>This is a line<br>break.</p> <!--There will be a line break between 'line' % 'break' creating a new line of text-->
   </body>
</html>
```
 
## `<hr>`
The `<hr>` element inserts a thematic break or horizontal line, typically used to separate content. Creating a horizontal line separating text.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>Text above<hr>Text below</p> <!--This will separate into two, the top and bottom-->
   </body>
</html>
```
 
## `<pre>`
The `<pre>` element displays preformatted text, preserving whitespace and line breaks, making it suitable for code or poetry.
```html
<!DOCTYPE html>
<html>
 <head>
   <title>My Web Page</title>
 </head>
   <body>
      <pre> <!--This will show just like this in the web page-->
        This is
        preformatted
        text.
      </pre>
   </body>
</html>
```
 
## `<blockquote>`
The `<blockquote>` element defines a block-level quotation, often used to highlight longer quotes.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <blockquote> <!--Will make a box like container to contain text, useful for quotes-->
         This is a blockquote.
         It can span multiple lines.
      </blockquote>
   </body>
</html>
```
 
## `<q>`
The `<q>` element defines an inline quotation, typically used for short, inline quotes.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>He said <q>Hello</q>.</p> <!--Will create a more subtle quote next to the normal paragraph text-->
   </body>
</html>
```

## `<ul>`
The `<ul>` element is used in HTML to create an unordered list. An unordered list typically consists of a list of items where the order of items is not important, and the items are usually represented with bullet points. Each list item is enclosed within an `<li>` (list item) element.
Unordered lists are commonly used for menus, navigation, or any list of items where the sequence of items doesn't matter.
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Web Page</title>
  </head>
   <body> 
      <ul> <!-- This will create a bullet list since the order does not matter--> 
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
      </ul>  
   </body> 
</html>
```

## `<ol>`
The `<ol>` element is used in HTML to create an ordered list. In an ordered list, the order of items is important, and items are typically numbered or labeled in a specific sequence. Ordered lists are commonly used for creating lists of steps, rankings, or any situation where item order is significant.
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Web Page</title>
  </head>
   <body> 
      <ol> <!-- This will create number list starting with '1.'--> 
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
      </ol>  
   </body> 
</html>
```

## `<li>`
The `<li>` element is used to define individual items within both ordered and unordered lists. Each `<li>` element represents a single item in the list, whether it's part of an ordered list or an unordered list.
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Web Page</title>
  </head>
   <body> 
      <ol>  
        <li>Item 1</li> <!-- Creating a item in the list and the stores the content for the item list--> 
        <li>Item 2</li>
        <li>Item 3</li>
      </ol>  
   </body> 
</html>
```
 
## `<cite>`
The `<cite>` element marks the title of a work or the name of an author, providing semantic meaning to citations.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>The book <cite>War and Peace</cite> is a classic.</p> <!--Will mark the title between the cite-->
   </body>
</html>
```
 
## `<abbr>`
The `<abbr>` element represents an abbreviation or acronym, and the `title` attribute can provide the full expansion.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p><abbr title="World Health Organization">WHO</abbr> is an international organization.</p>
      <!--This will abbreviate to 'WHO', however when hovering over 'WHO' it will show the full name-->
   </body>
</html>
```
 
## `<address>`
The `<address>` element indicates contact information or authorship details, often used in the footer of a web page.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <address>
        Contact us at <a href="mailto:contact@example.com">contact@example.com</a>.
        <!--This will create special text with the info-->
      </address>
   </body>
</html>
```
 
## `<time>`
The `<time>` element represents date and time information, useful for machine-readable content.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>The event starts at <time datetime="2023-10-15T18:30:00">6:30 PM</time>.</p>
      <!--This will just showcase the time specified-->
   </body>
</html>
```
 
## `<mark>`
The `<mark>` element highlights text for reference or emphasis, typically displayed with a background color.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>This is <mark>highlighted</mark> text.</p> <!--Will highlight the text between-->
   </body>
</html>
```
 
## `<em>`
The `<em>` element emphasizes text, often displayed as italic to indicate emphasis.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p><em>This is emphasized text.</em></p> <!--Will change the text into italic-->
   </body>
</html>
```
 
## `<strong>`
The `<strong>` element indicates strong importance, often displayed as bold to convey significance.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p><strong>This is important.</strong></p> <!--Will bold the text-->
   </body>
</html>
```
 
## `<small>`
The `<small>` element reduces text size for fine print or side comments.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>This is <small>small text</small> for fine print.</p> <!--Will create a smaller size of text-->
   </body>
</html>
```
 
## `<sub>`
The `<sub>` element renders text as a subscript, e.g., H<sub>2</sub>O for chemical formulas.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>Water is represented as H<sub>2</sub>O.</p>
      <!--This will create a small 2 between 'H' & 'O' to look like a chemical formula-->
   </body>
</html>
```
 
## `<sup>`
The `<sup>` element renders text as a superscript, e.g., 10<sup>2</sup> for mathematical expressions.
```html
<!DOCTYPE html>
<html>
   <head>
      <title>My Web Page</title>
   </head>
   <body>
      <p>10<sup>2</sup> equals 100.</p>
      <!--Will show the a smaller 2 but on the top. Creating ten squared-->
   </body>
</html>
```
 




