
### **PHP Syntax**
PHP (Hypertext Preprocessor) is a server-side scripting language embedded within HTML to create dynamic web content.  
- **Basic Syntax**: PHP scripts are enclosed within `<?php ... ?>` tags.  
    ```php
    <?php
    echo "Hello, World!";
    ?>
    ```
- **Case Sensitivity**: Keywords (e.g., `if`, `else`) are not case-sensitive, but variables are.  
    ```php
    $var = 10;
    echo $VAR; // Will throw an error.
    ```

---

### **External Scripts**
- **Including Scripts**: PHP allows including external files to reuse code, making programs modular and maintainable.  
  - **Functions**:  
    ```php
    include 'file.php';  // Issues a warning if the file is missing.
    require 'file.php';  // Stops execution if the file is missing.
    ```
  - **Variants**: Use `include_once` or `require_once` to ensure the file is included only once.

---

### **Comments**
PHP supports three types of comments:  
- **Single-line Comments**:  
  ```php
  // This is a single-line comment
  # This is also a single-line comment
  ```
- **Multi-line Comments**:  
  ```php
  /* This is a 
     multi-line comment */
  ```

---

### **Variables**
Variables in PHP are used to store data and are prefixed with a `$`.  
- **Declaration**: Variables are loosely typed and don't require explicit declaration of the data type.  
    ```php
    $name = "John";
    $age = 25;
    ```
- **Rules**: Variable names must start with a letter or underscore and cannot contain spaces.

---

### **Data Types**
PHP supports several data types:  
- **String**: A sequence of characters, e.g., `$str = "Hello";`.  
- **Integer**: Whole numbers, e.g., `$int = 10;`.  
- **Float**: Decimal numbers, e.g., `$float = 10.5;`.  
- **Boolean**: True or false values, e.g., `$is_active = true;`.  
- **Array**: Collection of values, e.g., `$arr = [1, 2, 3];`.  
- **Object**: User-defined data types.  
- **NULL**: Variable with no value.

---

### **Alerts**
Alerts are typically achieved in PHP using JavaScript. For example:  
```php
echo "<script>alert('This is an alert!');</script>";
```

---

### **Functions**
Functions are blocks of reusable code that perform specific tasks.  
- **Syntax**:  
    ```php
    function greet($name) {
        return "Hello, $name!";
    }
    echo greet("John");
    ```
- **Default Parameters**:  
    ```php
    function greet($name = "Guest") {
        return "Hello, $name!";
    }
    echo greet(); // Outputs: Hello, Guest!
    ```

---

### **Scopes (Global and Local Functions)**  
- **Global Scope**: Variables declared outside a function are globally scoped and accessible using the `global` keyword.  
    ```php
    $x = 5;
    function test() {
        global $x;
        echo $x; // Accesses global variable.
    }
    ```
- **Local Scope**: Variables declared within a function are locally scoped to that function.  
    ```php
    function test() {
        $y = 10;
        echo $y;
    }
    test();
    echo $y; // Will throw an error.
    ```
- **Static Variables**: Retain their values between function calls.  
    ```php
    function counter() {
        static $count = 0;
        $count++;
        echo $count;
    }
    counter(); // 1
    counter(); // 2
    ```

---