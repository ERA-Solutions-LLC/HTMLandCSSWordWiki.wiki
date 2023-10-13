# Table of Contents
1. [Introduction](#introduction)
2. [Forms and Input](#Forms-and-Input) 
   - [`<form>`](#form)
   - [`<input>`](#input)
   - [`<textarea>`](#textarea)
   - [`<select>`](#select)
   - [`<button>`](#button)

---
## `<form>` >
The `<form>` element is used to define a container for form elements and user input. It is a crucial element for creating interactive forms on web pages.
```html
<form> <!-- Creates a container for form elements and user inputs allowing them to be used-->
  <label for="username">Username:</label>
  <input type="text" id="username" name="username" required>

  <input type="submit" value="Submit">
</form>
```

## `<input>` 
The `<input>` element is the most versatile form element, used for various input types, including text, password, checkbox, radio buttons, and more.

## `<textarea>` 
The `<textarea>` element is used to create a multi-line text input field, allowing users to enter longer text or comments.

## `<select>` 
The `<select>` element is used to define a drop-down menu with a list of options. It is often used in combination with `<option>` elements.

## `<button>` 
The `<button>` element is used to create a clickable button, often used for form submission or triggering JavaScript functions.