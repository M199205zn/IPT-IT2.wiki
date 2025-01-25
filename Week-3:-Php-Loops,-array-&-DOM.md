### PHP Loops
Loops are used to execute a block of code repeatedly based on a condition. PHP supports several types of loops:

#### 1. **for Loop**:
The `for` loop is used when you know in advance how many times you want to execute a statement or a block of statements.

- **Syntax**:
  ```php
  for (initialization; condition; increment/decrement) {
      // Code to be executed
  }
  ```

- **Example**:
  ```php
  for ($i = 0; $i < 5; $i++) {
      echo "Iteration $i<br>";
  }
  ```

#### 2. **while Loop**:
The `while` loop is used when you want to repeat a block of code as long as the condition is true.

- **Syntax**:
  ```php
  while (condition) {
      // Code to be executed
  }
  ```

- **Example**:
  ```php
  $i = 0;
  while ($i < 5) {
      echo "Iteration $i<br>";
      $i++;
  }
  ```

#### 3. **do-while Loop**:
The `do-while` loop is similar to the `while` loop, but it guarantees that the code will execute at least once, even if the condition is false initially.

- **Syntax**:
  ```php
  do {
      // Code to be executed
  } while (condition);
  ```

- **Example**:
  ```php
  $i = 0;
  do {
      echo "Iteration $i<br>";
      $i++;
  } while ($i < 5);
  ```

#### 4. **foreach Loop**:
The `foreach` loop is used to loop through arrays. It simplifies iterating over each element of an array.

- **Syntax**:
  ```php
  foreach ($array as $value) {
      // Code to be executed
  }
  ```

- **Example**:
  ```php
  $fruits = ["apple", "banana", "cherry"];
  foreach ($fruits as $fruit) {
      echo $fruit . "<br>";
  }
  ```

### PHP Arrays
Arrays are used to store multiple values in a single variable. There are two main types of arrays in PHP:

#### 1. **Indexed Arrays**:
These arrays are indexed by numbers. PHP assigns a numeric index to each element.

- **Example**:
  ```php
  $fruits = ["apple", "banana", "cherry"];
  echo $fruits[0]; // Output: apple
  ```

#### 2. **Associative Arrays**:
In associative arrays, each element is identified by a custom key rather than a numeric index.

- **Example**:
  ```php
  $person = [
      "name" => "John",
      "age" => 25,
      "city" => "New York"
  ];
  echo $person["name"]; // Output: John
  ```

#### 3. **Multidimensional Arrays**:
These arrays contain other arrays as their elements, allowing you to create more complex data structures.

- **Example**:
  ```php
  $contacts = [
      ["name" => "John", "email" => "john@example.com"],
      ["name" => "Jane", "email" => "jane@example.com"]
  ];
  echo $contacts[0]["name"]; // Output: John
  ```

#### Array Functions:
PHP provides a variety of functions to work with arrays, such as:
- `count($array)` - Counts the elements in an array.
- `array_push($array, $value)` - Adds an element to the end of an array.
- `array_pop($array)` - Removes the last element from an array.
- `array_merge($array1, $array2)` - Merges two or more arrays.

### Document Object Model (DOM) in PHP
The DOM represents the structure of a web document as a tree of nodes. In PHP, the DOM extension provides methods to manipulate and traverse XML and HTML documents.

#### 1. **Creating a New DOM Document**:
You can create and manipulate an HTML or XML document using PHP's DOM extension.

- **Example**:
  ```php
  $doc = new DOMDocument();
  $doc->loadHTML('<html><body><h1>Hello, World!</h1></body></html>');
  echo $doc->saveHTML();  // Output: <html><body><h1>Hello, World!</h1></body></html>
  ```

#### 2. **Manipulating Elements**:
The DOM extension allows you to manipulate HTML or XML elements by accessing them through various methods.

- **Example**:
  ```php
  $doc = new DOMDocument();
  $doc->loadHTML('<html><body><h1>Hello</h1></body></html>');
  $h1 = $doc->getElementsByTagName('h1')->item(0);
  $h1->nodeValue = "Hello, PHP!";
  echo $doc->saveHTML();  // Output: <html><body><h1>Hello, PHP!</h1></body></html>
  ```

#### 3. **Traversing the DOM**:
You can traverse the DOM tree to access nodes, elements, or attributes.

- **Example**:
  ```php
  $doc = new DOMDocument();
  $doc->loadHTML('<html><body><p>This is a paragraph.</p></body></html>');
  $p = $doc->getElementsByTagName('p')->item(0);
  echo $p->nodeValue;  // Output: This is a paragraph.
  ```

#### 4. **Adding New Elements**:
You can create new elements and append them to the document.

- **Example**:
  ```php
  $doc = new DOMDocument();
  $doc->loadHTML('<html><body></body></html>');
  $newElement = $doc->createElement('h2', 'This is a new heading');
  $doc->getElementsByTagName('body')->item(0)->appendChild($newElement);
  echo $doc->saveHTML();
  // Output: <html><body><h2>This is a new heading</h2></body></html>
  ```

#### 5. **Manipulating Attributes**:
You can also manipulate attributes of HTML or XML elements.

- **Example**:
  ```php
  $doc = new DOMDocument();
  $doc->loadHTML('<html><body><a href="https://example.com">Click here</a></body></html>');
  $a = $doc->getElementsByTagName('a')->item(0);
  $a->setAttribute('href', 'https://new-url.com');
  echo $doc->saveHTML();
  // Output: <html><body><a href="https://new-url.com">Click here</a></body></html>
  ```

The DOM extension in PHP allows for powerful manipulation of HTML or XML documents, enabling you to read, modify, and generate documents dynamically.
