Activity 1: Arithmetic Operators
Instructions:

Write a PHP script that takes two numbers (e.g., 15 and 4) and performs the following operations:
What will be the output? Screenshot your code and the results and paste it in the activity sheet.

Addition (+)
Subtraction (-)
Multiplication (*)
Division (/)
Modulus (%)
Output the results of each operation.

php
Copy
Edit
<?php
$num1 = 15;
$num2 = 4;

echo "Addition: " . ($num1 + $num2) . "<br>";
echo "Subtraction: " . ($num1 - $num2) . "<br>";
echo "Multiplication: " . ($num1 * $num2) . "<br>";
echo "Division: " . ($num1 / $num2) . "<br>";
echo "Modulus: " . ($num1 % $num2) . "<be>";
?>

---
Activity 2: Assignment Operators
Instructions:

Create a PHP script that declares a variable $total with an initial value of 50.

Use different assignment operators to modify the value of $total:

Addition assignment (+=)
Subtraction assignment (-=)
Multiplication assignment (*=)
Division assignment (/=)
Output the value of $total after each operation.

php
Copy
Edit
<?php
$total = 50;

$total += 10;  // Addition assignment
echo "After addition: $total<br>";

$total -= 5;   // Subtraction assignment
echo "After subtraction: $total<br>";

$total *= 2;   // Multiplication assignment
echo "After multiplication: $total<br>";

$total /= 4;   // Division assignment
echo "After division: $total<be>";
?>

---
Activity 3: Comparison Operators
Instructions:

Write a PHP script that declares two variables, $a = 7 and $b = 10.

Use comparison operators to check the following conditions:

Whether $a is equal to $b (==)
Whether $a is not equal to $b (!=)
Whether $a is greater than $b (>)
Whether $a is less than $b (<)
Whether $a is greater than or equal to $b (>=)
Whether $a is less than or equal to $b (<=)
Output the results for each comparison.

php
Copy
Edit
<?php
$a = 7;
$b = 10;

echo "$a == $b: " . ($a == $b ? "True" : "False") . "<br>";
echo "$a != $b: " . ($a != $b ? "True" : "False") . "<br>";
echo "$a > $b: " . ($a > $b ? "True" : "False") . "<br>";
echo "$a < $b: " . ($a < $b ? "True" : "False") . "<br>";
echo "$a >= $b: " . ($a >= $b ? "True" : "False") . "<br>";
echo "$a <= $b: " . ($a <= $b ? "True" : "False") . "<br>";
?>
---
Activity 4: Logical Operators
Instructions:

Write a PHP script that declares two boolean variables:
$x = true
$y = false
Use logical operators to perform the following:
Logical AND (&&)
Logical OR (||)
Logical NOT (!)
Output the result of each logical operation.
php
Copy
Edit
<?php
$x = true;
$y = false;

echo "$x AND $y: " . ($x && $y ? "True" : "False") . "<br>";
echo "$x OR $y: " . ($x || $y ? "True" : "False") . "<br>";
echo "NOT $x: " . (!$x ? "True" : "False") . "<br>";
echo "NOT $y: " . (!$y ? "True" : "False") . "<br>";
?>
---

Activity 5: Combination of Operators
Instructions:

Declare two variables, $a = 15 and $b = 5.
Use a combination of arithmetic, assignment, comparison, and logical operators to evaluate the following:
Check if the sum of $a and $b is greater than 20.
If true, multiply the result by 2; if false, subtract 3 from the result.
Output the final result.
php
Copy
Edit
<?php
$a = 15;
$b = 5;

$result = ($a + $b) > 20 ? ($a + $b) * 2 : ($a + $b) - 3;
echo "Final result: $result<be>";
?>
---
### **KEY ANSWERS** ###

No. 1 
Addition: 19
Subtraction: 11
Multiplication: 60
Division: 3.75
Modulus: 3
---
No. 2 
After addition: 60
After subtraction: 55
After multiplication: 110
After division: 27.5
---
No. 3
7 == 10: False
7 != 10: True
7 > 10: False
7 < 10: True
7 >= 10: False
7 <= 10: True
---
No. 4
1 AND 0: False
1 OR 0: True
NOT 1: False
NOT 0: True
---
No. 5
Final result: 17


