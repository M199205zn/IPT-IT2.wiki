
###  **Explanation**
1. **Database Connection**: Connects to MySQL using `mysqli`.
2. **Create Function (`createUser`)**: Inserts a user into the `users` table using prepared statements.
3. **Read Function (`readUsers`)**: Fetches and displays all users from the database.
4. **Example Usage**:
   - Calls `createUser("John Doe", "john@example.com")` to insert a record.
   - Calls `readUsers()` to fetch and display records.

###  **Database Schema**
```sql
CREATE DATABASE test_db;
USE test_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);
```

---

###  **PHP Code for Create and Read Functions**
```php
<?php
// Database Connection
$host = "localhost";
$username = "root"; // Change if needed
$password = ""; // Change if needed
$database = "test_db";

$conn = new mysqli($host, $username, $password, $database);

// Check Connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// CREATE Function
function createUser($name, $email) {
    global $conn;
    $sql = "INSERT INTO users (name, email) VALUES (?, ?)";
    $stmt = $conn->prepare($sql);
    $stmt->bind_param("ss", $name, $email);

    if ($stmt->execute()) {
        echo "User created successfully!<br>";
    } else {
        echo "Error: " . $stmt->error . "<br>";
    }
    $stmt->close();
}

// READ Function
function readUsers() {
    global $conn;
    $sql = "SELECT * FROM users";
    $result = $conn->query($sql);

    if ($result->num_rows > 0) {
        while ($row = $result->fetch_assoc()) {
            echo "ID: " . $row["id"] . " - Name: " . $row["name"] . " - Email: " . $row["email"] . "<br>";
        }
    } else {
        echo "No users found.<br>";
    }
}

// Example Usage
createUser("John Doe", "john@example.com"); // Create a user
readUsers(); // Display users

// Close Connection
$conn->close();
?>
```

---

