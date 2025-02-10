Using the given codes, you will be creating a Valentine's day invitation.

### HTML (index.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine's Day Invitation</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="envelope" onclick="toggleEnvelope()">
        <div class="flap"></div>
        <div class="body"></div>
        <div class="letter">
            <h1>Will You Be My Valentine?</h1>
            <p>Dear [Name],</p>
            <p>I would be honored if you would be my Valentine this year. Let's make this day special together!</p>
            <p>Love, [Your Name]</p>
        </div>
    </div>

    <script>
        function toggleEnvelope() {
            const envelope = document.querySelector('.envelope');
            envelope.classList.toggle('open');
        }
    </script>
</body>
</html>
```

### CSS (styles.css)
```css
body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #f9f9f9;
    margin: 0;
    font-family: 'Arial', sans-serif;
}

.envelope {
    position: relative;
    width: 300px;
    height: 200px;
    cursor: pointer;
    transition: transform 0.5s ease-in-out;
}

.envelope.open {
    transform: translateY(-50px);
}

.flap {
    position: absolute;
    top: 0;
    left: 0;
    width: 0;
    height: 0;
    border-left: 150px solid transparent;
    border-right: 150px solid transparent;
    border-bottom: 100px solid #d9534f;
    transform-origin: top;
    transition: transform 0.5s ease-in-out;
}

.envelope.open .flap {
    transform: rotateX(180deg);
}

.body {
    position: absolute;
    top: 100px;
    left: 0;
    width: 300px;
    height: 100px;
    background-color: #d9534f;
}

.letter {
    position: absolute;
    top: 120px;
    left: 20px;
    width: 260px;
    height: 180px;
    background-color: white;
    padding: 20px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    transform: scaleY(0);
    transform-origin: top;
    transition: transform 0.5s ease-in-out;
}

.envelope.open .letter {
    transform: scaleY(1);
}

h1 {
    font-size: 24px;
    color: #d9534f;
    margin-bottom: 10px;
}

p {
    font-size: 16px;
    color: #333;
    line-height: 1.5;
}
```

### Explanation:
1. **HTML Structure**:
   - The `.envelope` div contains the envelope flap, body, and the letter inside.
   - The `.letter` div contains the invitation message.

2. **CSS Styling**:
   - The envelope is styled using CSS shapes (triangles for the flap and a rectangle for the body).
   - The `.letter` is initially hidden using `transform: scaleY(0)` and is revealed when the envelope is opened.

3. **JavaScript Interaction**:
   - The `toggleEnvelope()` function toggles the `open` class on the envelope, which triggers the CSS transitions to open the envelope and reveal the letter.

### How It Works:
- When the user clicks on the envelope, the `toggleEnvelope()` function is triggered, adding the `open` class to the envelope.
- The CSS transitions then animate the flap opening and the letter being revealed.

### Instructions for submission:
- Screenshot the output of the before and after.
- Screenshot your codes for after editing.

### Tasks:
- DAY 1: Customize the text, colors, and dimensions to fit your needs.
- DAY 1: Add moving objects like flowers, hearts, and so on. 
- DAY 2: Personalized the invitation by adding names (Reciever and Sender) by adding PHP commands.
