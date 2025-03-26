### **Functions and Control Structures in PHP**

PHP, like other programming languages, allows developers to use functions, scope, and decision-making structures to write efficient code.

---

## **1. Working with Functions in PHP**
Functions in PHP are reusable blocks of code that can accept parameters and return values.

### **Defining a Function**
Functions in PHP are defined using the `function` keyword.

```php
<?php
function greet($name) {
    return "Hello, $name!";
}
echo greet("Alice"); // Output: Hello, Alice!
?>
```

### **Function with Default Parameters**
You can define default values for parameters.

```php
<?php
function greet($name = "Guest") {
    return "Hello, $name!";
}
echo greet();         // Output: Hello, Guest!
echo greet("Alice");  // Output: Hello, Alice!
?>
```

### **Returning a Value**
A function can return a value using the `return` keyword.

```php
<?php
function add($a, $b) {
    return $a + $b;
}
echo add(5, 10); // Output: 15
?>
```

### **Built-in vs. User-defined Functions**
- **Built-in functions**: `strlen()`, `count()`, `array_push()`, etc.
- **User-defined functions**: Created by the programmer using `function`.

---

## **2. Scope in PHP**
Scope determines the visibility and lifespan of variables.

### **Local Scope**
A variable declared inside a function is local to that function.

```php
<?php
function test() {
    $x = 10; // Local variable
    echo $x;
}
test();
// echo $x; // This will cause an error since $x is not accessible outside the function
?>
```

### **Global Scope**
Variables declared outside a function are globally accessible but cannot be modified inside a function unless explicitly declared `global`.

```php
<?php
$y = 20; // Global variable

function display() {
    global $y; // Allows access to the global variable inside the function
    echo $y;
}

display(); // Output: 20
?>
```

### **Static Variables**
A static variable retains its value between function calls.

```php
<?php
function counter() {
    static $count = 0; // Static variable
    $count++;
    echo $count;
}

counter(); // Output: 1
counter(); // Output: 2
counter(); // Output: 3
?>
```

---

## **3. Making Decisions (Conditional Statements)**
PHP supports various conditional structures.

### **If Statement**
Executes a block of code if a condition is true.

```php
<?php
$age = 18;
if ($age >= 18) {
    echo "You are eligible to vote.";
}
?>
```

### **If-Else Statement**
Executes one block of code if the condition is true, otherwise executes another.

```php
<?php
$number = 10;
if ($number % 2 == 0) {
    echo "Even number";
} else {
    echo "Odd number";
}
?>
```

### **If-Elif-Else Statement**
Used for multiple conditions.

```php
<?php
$score = 85;
if ($score >= 90) {
    echo "Grade: A";
} elseif ($score >= 80) {
    echo "Grade: B";
} elseif ($score >= 70) {
    echo "Grade: C";
} else {
    echo "Grade: F";
}
?>
```

### **Switch Statement**
Used when checking a single variable against multiple possible values.

```php
<?php
$day = "Tuesday";

switch ($day) {
    case "Monday":
        echo "Start of the workweek.";
        break;
    case "Tuesday":
        echo "It's Tuesday!";
        break;
    case "Friday":
        echo "Weekend is near.";
        break;
    default:
        echo "Just another day.";
}
?>
```

---

