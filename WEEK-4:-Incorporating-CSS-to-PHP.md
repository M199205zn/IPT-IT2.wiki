### Cascading Stylesheet (CSS)

CSS is used to style HTML elements. There are three ways to apply CSS: **inline**, **internal**, and **external**.

#### 1. Inline CSS
Inline CSS is applied directly within an HTML element using the `style` attribute.

**Syntax:**
```html
<p style="color: blue; font-size: 14px;">This is a paragraph with inline CSS.</p>
```

**Example:**
```html
<h1 style="color: red; text-align: center;">Welcome to My Website</h1>
```

#### 2. Internal CSS
Internal CSS is defined within the `<style>` tag in the `<head>` section of an HTML document. It applies to all elements on the page.

**Syntax:**
```html
<head>
  <style>
    p {
      color: green;
      font-size: 16px;
    }
  </style>
</head>
<body>
  <p>This is a paragraph with internal CSS.</p>
</body>
```

**Example:**
```html
<head>
  <style>
    body {
      background-color: lightgray;
    }
    h1 {
      color: navy;
    }
  </style>
</head>
<body>
  <h1>Hello World</h1>
</body>
```

#### 3. External CSS
External CSS is stored in a separate `.css` file and linked to the HTML document using the `<link>` tag. This is the most efficient way to apply styles across multiple pages.

**Syntax:**
```html
<head>
  <link rel="stylesheet" type="text/css" href="styles.css">
</head>
<body>
  <p>This is a paragraph with external CSS.</p>
</body>
```

**Example (styles.css):**
```css
p {
  color: purple;
  font-size: 18px;
}
```

---

### Layout

CSS layout refers to how elements are arranged on a webpage. Common layout techniques include **Flexbox** and **CSS Grid**.

#### Flexbox
Flexbox is a one-dimensional layout model that allows you to align items in rows or columns.

**Syntax:**
```css
.container {
  display: flex;
  justify-content: space-between;
}
```

**Example:**
```html
<div class="container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

#### CSS Grid
CSS Grid is a two-dimensional layout system that allows you to create complex layouts with rows and columns.

**Syntax:**
```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

**Example:**
```html
<div class="container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

---

### Cross-browser Compatibility

Cross-browser compatibility ensures that a website works consistently across different browsers (e.g., Chrome, Firefox, Safari, Edge). This can be achieved by:

1. Using **vendor prefixes** for CSS properties.
2. Testing on multiple browsers.
3. Using tools like **Autoprefixer** to automatically add prefixes.

**Example:**
```css
.box {
  -webkit-border-radius: 10px; /* Safari, Chrome */
  -moz-border-radius: 10px;    /* Firefox */
  border-radius: 10px;         /* Standard */
}
```

---

### Rounded Corners

Rounded corners are created using the `border-radius` property.

**Syntax:**
```css
.rounded {
  border-radius: 10px;
}
```

**Example:**
```html
<div style="border: 2px solid black; border-radius: 15px; padding: 20px;">
  This is a box with rounded corners.
</div>
```

---

### Box Shadows

Box shadows add depth to elements by creating a shadow effect around them.

**Syntax:**
```css
.shadow {
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.5);
}
```

**Example:**
```html
<div style="box-shadow: 3px 3px 5px gray; padding: 20px;">
  This is a box with a shadow.
</div>
```

---

### Text Shadows

Text shadows add a shadow effect to text.

**Syntax:**
```css
.text-shadow {
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
```

**Example:**
```html
<h1 style="text-shadow: 1px 1px 2px black; color: white;">Shadowed Text</h1>
```

---

### Summary

- **Inline CSS**: Applied directly to HTML elements.
- **Internal CSS**: Defined in the `<style>` tag within the `<head>`.
- **External CSS**: Stored in a separate `.css` file and linked to the HTML.
- **Layout**: Use Flexbox or CSS Grid for arranging elements.
- **Cross-browser Compatibility**: Use vendor prefixes and test on multiple browsers.
- **Rounded Corners**: Use `border-radius` to create rounded edges.
- **Box Shadows**: Use `box-shadow` to add depth to elements.
- **Text Shadows**: Use `text-shadow` to add shadows to text.

These techniques are essential for creating modern, responsive, and visually appealing web designs.