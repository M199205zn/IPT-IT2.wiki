### PHP Operators

Operators in PHP are used to perform operations on variables and values. PHP supports several types of operators:

#### 1. **Arithmetic Operators**:
These are used to perform basic arithmetic operations.

- **Addition (+)**: Adds two operands.
  ```php
  $sum = 5 + 3; // 8
  ```
- **Subtraction (-)**: Subtracts the second operand from the first.
  ```php
  $diff = 5 - 3; // 2
  ```
- **Multiplication (*)**: Multiplies two operands.
  ```php
  $prod = 5 * 3; // 15
  ```
- **Division (/)**: Divides the first operand by the second.
  ```php
  $quotient = 6 / 3; // 2
  ```
- **Modulus (%)**: Returns the remainder of a division.
  ```php
  $remainder = 5 % 3; // 2
  ```
- **Exponentiation (**)**: Raises the first operand to the power of the second.
  ```php
  $power = 2 ** 3; // 8
  ```

#### 2. **Assignment Operators**:
Used to assign values to variables.

- **Assignment (=)**: Assigns a value to a variable.
  ```php
  $x = 10; // Assigns 10 to $x
  ```
- **Add and Assign (+=)**: Adds a value to a variable.
  ```php
  $x += 5; // $x is now 15
  ```
- **Subtract and Assign (-=)**: Subtracts a value from a variable.
  ```php
  $x -= 3; // $x is now 12
  ```
- **Multiply and Assign (*=)**: Multiplies a variable by a value.
  ```php
  $x *= 2; // $x is now 24
  ```
- **Divide and Assign (/=)**: Divides a variable by a value.
  ```php
  $x /= 4; // $x is now 6
  ```

#### 3. **Comparison Operators**:
These are used to compare two values and return a boolean (true or false).

- **Equal (==)**: Returns true if both operands are equal.
  ```php
  $result = (5 == 5); // true
  ```
- **Identical (===)**: Returns true if both operands are equal and of the same type.
  ```php
  $result = (5 === '5'); // false (different types)
  ```
- **Not Equal (!= or <> )**: Returns true if operands are not equal.
  ```php
  $result = (5 != 6); // true
  ```
- **Not Identical (!==)**: Returns true if operands are not equal or not of the same type.
  ```php
  $result = (5 !== '5'); // true
  ```
- **Greater than (>)**: Returns true if the left operand is greater than the right.
  ```php
  $result = (5 > 3); // true
  ```
- **Less than (<)**: Returns true if the left operand is less than the right.
  ```php
  $result = (3 < 5); // true
  ```
- **Greater than or equal to (>=)**: Returns true if the left operand is greater than or equal to the right.
  ```php
  $result = (5 >= 5); // true
  ```
- **Less than or equal to (<=)**: Returns true if the left operand is less than or equal to the right.
  ```php
  $result = (3 <= 5); // true
  ```

#### 4. **Logical Operators**:
Used to perform logical operations between boolean values.

- **AND (&&)**: Returns true if both operands are true.
  ```php
  $result = (true && false); // false
  ```
- **OR (||)**: Returns true if at least one operand is true.
  ```php
  $result = (true || false); // true
  ```
- **NOT (!)**: Inverts the boolean value.
  ```php
  $result = !true; // false
  ```
- **XOR**: Returns true if one operand is true and the other is false.
  ```php
  $result = (true xor false); // true
  ```

---

### PHP Conditionals

Conditionals are used to make decisions in your code. PHP provides a few different ways to handle conditional logic.

#### 1. **if Statement**:
The `if` statement is used to execute a block of code if a condition is true.

- **Syntax**:
  ```php
  if (condition) {
      // Code to be executed if condition is true
  }
  ```

- **Example**:
  ```php
  $age = 18;
  if ($age >= 18) {
      echo "You are an adult.";
  }
  ```

#### 2. **if-else Statement**:
This allows you to specify an alternative code block if the condition is false.

- **Syntax**:
  ```php
  if (condition) {
      // Code to be executed if condition is true
  } else {
      // Code to be executed if condition is false
  }
  ```

- **Example**:
  ```php
  $age = 16;
  if ($age >= 18) {
      echo "You are an adult.";
  } else {
      echo "You are not an adult.";
  }
  ```

#### 3. **else if Statement**:
Used to check multiple conditions. It can be chained after an `if` statement.

- **Syntax**:
  ```php
  if (condition1) {
      // Code for condition1
  } else if (condition2) {
      // Code for condition2
  } else {
      // Code if none of the conditions are true
  }
  ```

- **Example**:
  ```php
  $age = 18;
  if ($age < 18) {
      echo "You are a minor.";
  } else if ($age == 18) {
      echo "You just became an adult.";
  } else {
      echo "You are an adult.";
  }
  ```

#### 4. **switch Statement**:
The `switch` statement is used to evaluate multiple possible conditions. It is an alternative to multiple `if-else` conditions when checking a single variable.

- **Syntax**:
  ```php
  switch (variable) {
      case value1:
          // Code to be executed if variable == value1;
          break;
      case value2:
          // Code to be executed if variable == value2;
          break;
      default:
          // Code to be executed if variable doesn't match any case;
  }
  ```

- **Example**:
  ```php
  $day = "Monday";
  switch ($day) {
      case "Monday":
          echo "Start of the week!";
          break;
      case "Tuesday":
          echo "Second day of the week.";
          break;
      default:
          echo "It's not Monday or Tuesday!";
  }
  ```
