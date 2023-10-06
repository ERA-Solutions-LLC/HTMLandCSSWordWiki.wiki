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
   - [The `<script>` Element](#the-script-element)
   - [The `<body>` Element](#the-body-element)
   - [Structural Elements (HTML5)](#structural-elements-html5)

## Introduction

This section provides an introduction to HTML document structure and its importance in web development.

## HTML Document Structure

HTML document structure forms the foundation of web pages. Understanding its components is crucial for creating well-organized and accessible content.

### The `<!DOCTYPE>` Declaration
The `<!DOCTYPE>` declaration specifies the document type and version of HTML being used in your web page:
```html
<!DOCTYPE html>
```

## The `<html>` Element
The `<html>` element is the root element of an HTML document, enclosing all other elements. Meaning a html will be declared to start a html page and then closed at the very end:
```html
<!DOCTYPE html>
<html>
   <head>
      <body>
      </body>
   </head>
</html>
```

## The `<head>` Element
The `<head>` element contains metadata about the document, such as character encoding, title, and linked resources:
```html
<!DOCTYPE html>
<html>
  <head> 
     <meta charset="UTF-8">
     <title>My Web Page</title>
     <link rel="stylesheet" href="styles.css">
  </head>
</html>
```

## The `<meta>` Element
The `<meta>` element provides metadata about the document, including character encoding and authorship information: 
```html
<!DOCTYPE html>
<html>
  <head> 
     <meta charset="UTF-8">
  </head>
</html>
```

## The `<title>` Element
The `<title>` element sets the title of the web page, displayed in the browser's title bar or tab:

























