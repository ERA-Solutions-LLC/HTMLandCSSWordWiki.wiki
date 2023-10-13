# Table of Contents
1. [Introduction](#introduction)
2. [Forms and Input](#Forms-and-Input) 
   - [`<form>`](#form)
     -fjbgrf
   - [`<label>`](#label)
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

## `<label>`
The `<label>` element is used to create a label for form elements such as input fields, radio buttons, checkboxes, and more. Labels provide a clear and accessible description of what the associated input element represents, making forms more user-friendly and accessible.
```html
<form> 
  <label for="username">Username:</label> <!-- Creating a title/label for the input. Allowing to see what the input type wants --> 
  <input type="text" id="username" name="username" required>

  <input type="submit" value="Submit">
</form>
```

## `<input>` 
The `<input>` element is the most versatile form element, used for various input types, including text, password, checkbox, radio buttons, and more.
```html
<form>
   <label for="email">Email:</label>
   <input type="email" id="email" name="email" required> <!-- Makes a input form allowing a email to be put in--> 
</form>
```

## `<textarea>` 
The `<textarea>` element is used to create a multi-line text input field, allowing users to enter longer text or comments.
```html
<form>
   <label for="comments">Comments:</label>
   <textarea id="comments" name="comments" rows="4" cols="50"></textarea> <!-- Creates a form where text can be entered--> 
</form>
```

## `<select>` 
The `<select>` element is used to define a drop-down menu with a list of options. It is often used in combination with `<option>` elements.
```html
<form>
   <label for="country">Country:</label>
     <select id="country" name="country"> <!-- Creates a drop down selection according to the options -->
        <option value="usa">USA</option>
        <option value="canada">Canada</option> <!-- Creating a option for the drop down created by select -->
        <option value="uk">UK</option>
     </select>
</form>
```

## `<button>` 
The `<button>` element is used to create a clickable button, often used for form submission or triggering JavaScript functions.
```html
<form>
  <button type="submit">Submit</button> <!-- Creates a button that can be clicked on --> 
</form>
```














