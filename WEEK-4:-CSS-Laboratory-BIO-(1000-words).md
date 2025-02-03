On your previews BIO activity, write add the following features:

New CSS features to enhance the current `layout.php` page:  

### **New Features to Add:**  
1. **Gradient Background for Header and Footer** – Instead of a solid color, use a gradient.  
2. **Hover Effects on Sidebar Links** – Make sidebar elements interactive.  
3. **Box Shadow for Content and Sidebar** – Add a shadow effect for a modern look.  
4. **Rounded Corners for Sections** – Soften the appearance of elements.  
5. **Responsive Design** – Ensure the layout adjusts on smaller screens.  

---

### **Updated `layout.php` with Enhanced CSS:**  
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enhanced CSS Layout in PHP</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: #f8f9fa; /* Light background */
        }
        .header, .footer {
            background: linear-gradient(90deg, #0044cc, #0099ff);
            color: white;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            margin: 10px;
        }
        .container {
            display: flex;
            flex-wrap: wrap; /* Makes it responsive */
            margin: 10px;
        }
        .sidebar {
            width: 25%;
            background: #eeeeee;
            padding: 15px;
            box-shadow: 2px 2px 10px rgba(0, 0, 0, 0.2);
            border-radius: 10px;
        }
        .content {
            width: 70%;
            padding: 15px;
            background: white;
            box-shadow: 2px 2px 10px rgba(0, 0, 0, 0.2);
            border-radius: 10px;
            margin-left: 5%;
        }
        .footer {
            text-align: center;
            margin-top: 20px;
        }
        /* Sidebar Link Styling */
        .sidebar a {
            display: block;
            padding: 10px;
            margin: 5px 0;
            background: #ddd;
            text-decoration: none;
            color: black;
            border-radius: 5px;
            transition: 0.3s;
        }
        .sidebar a:hover {
            background: #0044cc;
            color: white;
        }
        /* Responsive Layout */
        @media screen and (max-width: 768px) {
            .container {
                flex-direction: column;
            }
            .sidebar, .content {
                width: 100%;
                margin-left: 0;
            }
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>My PHP Page Layout</h1>
    </div>

    <div class="container">
        <div class="sidebar">
            <h3>Navigation</h3>
            <?php 
                echo "<a href='#'>Home</a>";
                echo "<a href='#'>About</a>";
                echo "<a href='#'>Services</a>";
                echo "<a href='#'>Contact</a>";
            ?>
        </div>
        <div class="content">
            <?php echo "<h2>Welcome to the Main Content</h2>"; ?>
            <?php echo "<p>This is a sample page demonstrating CSS enhancements.</p>"; ?>
        </div>
    </div>

    <div class="footer">
        <?php echo "<p>Footer Section - Enhanced Design</p>"; ?>
    </div>

</body>
</html>
```

---

### **New Features in Action:**  
✅ **Gradient Header/Footer** – Gives a modern look.  
✅ **Sidebar Hover Effects** – Makes navigation interactive.  
✅ **Box Shadows** – Adds depth to the sidebar and content sections.  
✅ **Rounded Corners** – Softens the UI elements.  
✅ **Responsive Design** – Works well on mobile devices.  

---

📌 **Next Steps:**  
1. **Try modifying colors or font styles.**  
2. **Add more sections like a sidebar menu with icons.**  
3. **Use animations (e.g., smooth transitions on hover).**  
