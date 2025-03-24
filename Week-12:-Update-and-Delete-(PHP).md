Simple PHP web application that allows UPDATING and DELETING records from a MySQL database. 
This example assumes you have a MySQL database with a table named `users`.  

### **How It Works**
- The `index.php` page fetches user records from the database and displays them.
- Each row has:
  - An **update** form that allows modifying the name and email.
  - A **delete** button that removes the user from the database.
- The `db.php` file connects to the MySQL database.
- The update and delete operations are handled when the corresponding button is clicked.

### **Steps to Follow**  
1. **Create a MySQL Database**  
   ```sql
   CREATE DATABASE mydatabase;
   USE mydatabase;
   
   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(100) NOT NULL,
       email VARCHAR(100) NOT NULL UNIQUE
   );
   
   INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com'), ('Jane Smith', 'jane@example.com');
   ```

2. **Connect to the Database (`db.php`)**
   ```php
   <?php
   $host = "localhost";
   $user = "root"; // Change if necessary
   $password = "";
   $dbname = "mydatabase";

   $conn = new mysqli($host, $user, $password, $dbname);

   if ($conn->connect_error) {
       die("Connection failed: " . $conn->connect_error);
   }
   ?>
   ```

3. **Display and Manage Users (`index.php`)**
   ```php
   <?php
   include 'db.php';

   if (isset($_POST['delete'])) {
       $id = $_POST['id'];
       $conn->query("DELETE FROM users WHERE id = $id");
   }

   if (isset($_POST['update'])) {
       $id = $_POST['id'];
       $name = $_POST['name'];
       $email = $_POST['email'];
       $conn->query("UPDATE users SET name='$name', email='$email' WHERE id=$id");
   }

   $result = $conn->query("SELECT * FROM users");
   ?>

   <!DOCTYPE html>
   <html lang="en">
   <head>
       <meta charset="UTF-8">
       <meta name="viewport" content="width=device-width, initial-scale=1.0">
       <title>Update & Delete Users</title>
   </head>
   <body>
       <h2>User List</h2>
       <table border="1">
           <tr>
               <th>ID</th>
               <th>Name</th>
               <th>Email</th>
               <th>Action</th>
           </tr>
           <?php while ($row = $result->fetch_assoc()): ?>
           <tr>
               <td><?= $row['id'] ?></td>
               <td><?= $row['name'] ?></td>
               <td><?= $row['email'] ?></td>
               <td>
                   <form method="post" style="display:inline;">
                       <input type="hidden" name="id" value="<?= $row['id'] ?>">
                       <input type="text" name="name" value="<?= $row['name'] ?>" required>
                       <input type="email" name="email" value="<?= $row['email'] ?>" required>
                       <button type="submit" name="update">Update</button>
                   </form>
                   <form method="post" style="display:inline;">
                       <input type="hidden" name="id" value="<?= $row['id'] ?>">
                       <button type="submit" name="delete" onclick="return confirm('Are you sure?');">Delete</button>
                   </form>
               </td>
           </tr>
           <?php endwhile; ?>
       </table>
   </body>
   </html>
   ```


