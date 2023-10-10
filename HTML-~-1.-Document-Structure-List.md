## Table of Contents

1. [Introduction](#introduction)
2. [HTML Document Structure](#html-document-structure)
   - [The `<!DOCTYPE>` Declaration](#the-doctype-declaration)
   - [The `<html>` Element](#the-html-element)
   - [The `<head>` Element](#the-head-element)
   - [The `<meta>` Element](#the-meta-element)
   - [The `<title>` Element](#the-title-element)
   - [The `<link>` Element](#the-link-element)
   - [The `<style>` Element](#the-style-element)
   - [The `<body>` Element](#the-body-element)
   - [The `<script>` Element](#the-script-element)

## Introduction

This section provides an introduction to HTML document structure and its elements while showcasing examples of them. Each element will be classified and given a explanation of their roles in HTML Document Structure

## HTML Document Structure
HTML document structure forms the foundation of web pages. Understanding its components is crucial for creating well-organized and accessible content.

## The `<!DOCTYPE>` Declaration
The `<!DOCTYPE>` declaration specifies the document type and version of HTML being used in your web page:
```html
<!DOCTYPE html> <!--declaring the document type-->
```

## The `<html>` Element
The `<html>` element is the root element of an HTML document, enclosing all other elements. Meaning a html will be declared to start a html page and then closed at the very end:
```html
<!DOCTYPE html>
**<html>** <!--housing all the elements of a HTML-->
   <head>
      <body>
      </body>
   </head>
**</html>** <!--ending the whole document-->
```

## The `<head>` Element
The `<head>` element contains metadata about the document, such as character encoding, title, and linked resources:
```html
<!DOCTYPE html>
<html>
  <head> <!--housing all of the metadata about the document-->
     <meta charset="UTF-8">
     <title>My Web Page</title>
     <link rel="stylesheet" href="styles.css">
  </head> <!--ending the metadata housing-->
</html>
```

## The `<meta>` Element
The `<meta>` element provides metadata about the document, including character encoding and authorship information: 
```html
<!DOCTYPE html>
<html>
  <head> 
     <meta charset="UTF-8"> <!--providing metadata about the document-->
  </head>
</html>
```

## The `<title>` Element
The `<title>` element sets the title of the web page, displayed in the browser's title bar or tab:
```html
<!DOCTYPE html>
<html>
  <head> 
     <title>My Web Page</title> <!--making the browsers title-->
  </head>
</html>
```

## The `<link>` Element
The `<link>` element links external resources like stylesheets or icon files to the document:
```html
<!DOCTYPE html>
<html>
  <head> 
     <link rel="stylesheet" href="styles.css"> <!--linking resources-->
  </head>
</html>
```

## The `<script>` Element
The <script> element embeds or references JavaScript code for interactivity. It can be placed within the `<head>` section or at the end of the `<body>` section for performance optimization. 
The first example is placed in the `<head>` section. Placing JavaScript in the `<head>` section is suitable for scripts that need to be loaded before the page content is rendered. This is often used for scripts that affect the page's appearance or behavior:
```html
<!DOCTYPE html>
<html>
<head>
   <meta charset="UTF-8">
   <title>My Web Page</title>
   
   <script>
      /* JavaScript code placed in the head section */
   </script>

</head>
</html>
```

The second example show script being called at the end of the `<body>` element. Placing JavaScript at the end of the `<body>` section is recommended for scripts that can run after the page content is loaded. This can improve page loading performance as scripts won't block content rendering:
```html
<!DOCTYPE html>
<html>
<head>
   <meta charset="UTF-8">
</head>
  <body>
      <!--content-->

   <script>
      /* JavaScript code placed at the end of the body section */
   </script>
  </body>
</html>
```

## The `<body>` Element
The `<body>` element contains the visible content of the web page. It defines the main content area that users interact with. All visible elements, such as headings, paragraphs, images, and links, are placed within the `<body>` element:
```html
<!DOCTYPE html>
<html>
<head>
   <meta charset="UTF-8">
</head>
  <body> <!--start of the content--> 
      <!--content-->
  </body> <!--end of the content-->
</html>
```

## The `<style>` Element
The `<style>` element contains inline CSS rules for styling the document. CSS (Cascading Style Sheets) is used to define the appearance and layout of HTML elements:
```html
<!DOCTYPE html>
<html>
<head>
   <meta charset="UTF-8">
   <style> 
       /* Define CSS rules for styling the document */
            body {
         font-family: Arial, sans-serif;
         background-color: #f0f0f0;
         margin: 0;
         padding: 0;
      }
      /* Add more CSS rules as needed */
   </style>
</head>
</html>
```
However `style` can be applied directly to individual HTML elements using inline styling. This method is useful when you want to style specific elements without using an external stylesheet or the `<style>` element, it will look like this:
```html
<!DOCTYPE html>
<html>
 <head>
   <meta charset="UTF-8">
 </head>
   <body>
     <h1 style="color: #333; font-size: 24px;">Welcome to My Web Page</h1> <!--Using styling directly to the HTML h1 element-->
   </body>>
</html>
```
































