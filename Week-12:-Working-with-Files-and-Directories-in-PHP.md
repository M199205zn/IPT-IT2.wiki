# **Working with Files and Directories in PHP**

PHP provides built-in functions to handle files and directories, including reading, writing, modifying, and managing permissions.

---

## **1. Working with Files in PHP**
PHP allows you to create, read, write, and delete files using various file-handling functions.

### **Opening a File (`fopen`)**
- The `fopen()` function is used to open a file.
- Modes:
  - `"r"`: Read-only
  - `"w"`: Write-only (erases file contents)
  - `"a"`: Append to file
  - `"x"`: Create and open for writing (fails if the file exists)
  - `"r+"`: Read and write

```php
<?php
$file = fopen("example.txt", "r") or die("Unable to open file!");
?>
```

---

### **Reading a File (`fread`, `fgets`, `file_get_contents`)**
- **Using `fread()`** (reads a specified number of bytes)

```php
<?php
$file = fopen("example.txt", "r");
echo fread($file, filesize("example.txt")); // Reads the entire file
fclose($file);
?>
```

- **Using `fgets()`** (reads one line at a time)

```php
<?php
$file = fopen("example.txt", "r");
while (!feof($file)) {  // Loop through file line by line
    echo fgets($file) . "<br>";
}
fclose($file);
?>
```

- **Using `file_get_contents()`** (reads the entire file into a string)

```php
<?php
$content = file_get_contents("example.txt");
echo $content;
?>
```

---

### **Writing to a File (`fwrite`, `file_put_contents`)**
- **Using `fwrite()`**

```php
<?php
$file = fopen("example.txt", "w");
fwrite($file, "Hello, PHP File Handling!\n");
fclose($file);
?>
```

- **Using `file_put_contents()`** (writes directly)

```php
<?php
file_put_contents("example.txt", "Hello, World!\n");
?>
```

- **Appending to a File (`"a"` mode)**

```php
<?php
$file = fopen("example.txt", "a");
fwrite($file, "Appending this line.\n");
fclose($file);
?>
```

---

### **Checking If a File Exists**
```php
<?php
if (file_exists("example.txt")) {
    echo "File exists.";
} else {
    echo "File does not exist.";
}
?>
```

---

### **Deleting a File**
```php
<?php
if (file_exists("example.txt")) {
    unlink("example.txt");
    echo "File deleted.";
} else {
    echo "File not found.";
}
?>
```

---

## **2. Understanding File Types and Permissions**
Each file has a type and specific permissions that determine who can read, write, and execute it.

### **Checking File Type**
Use `filetype()` to determine whether a file is a directory, regular file, etc.

```php
<?php
echo filetype("example.txt"); // Output: file
echo filetype("/path/to/directory"); // Output: dir
?>
```

### **Checking File Permissions**
Use `fileperms()` to check a file's permissions.

```php
<?php
echo substr(sprintf('%o', fileperms("example.txt")), -4); // Output: 0644
?>
```

### **Changing File Permissions**
Use `chmod()` to change file permissions.

```php
<?php
chmod("example.txt", 0755); // Sets read, write, and execute permissions for owner, read/execute for others
?>
```

---

## **3. Working with Directories in PHP**
PHP provides functions to create, list, delete, and manage directories.

### **Creating a Directory**
```php
<?php
mkdir("new_folder");
?>
```

### **Checking If a Directory Exists**
```php
<?php
if (!file_exists("new_folder")) {
    mkdir("new_folder");
}
?>
```

### **Listing Files in a Directory (`scandir`)**
```php
<?php
$files = scandir(".");
foreach ($files as $file) {
    echo $file . "<br>";
}
?>
```

### **Deleting a Directory (`rmdir`)**
```php
<?php
if (is_dir("new_folder")) {
    rmdir("new_folder");
}
?>
```

### **Opening and Reading a Directory (`opendir`, `readdir`)**
```php
<?php
$dir = opendir(".");
while (($file = readdir($dir)) !== false) {
    echo "Filename: $file <br>";
}
closedir($dir);
?>
```

---

## **Conclusion**
- **File Handling**: Open, read, write, and delete files using `fopen()`, `fwrite()`, `fread()`, etc.
- **File Permissions**: Use `chmod()` and `fileperms()` to manage security.
- **Directory Management**: Create (`mkdir`), list (`scandir`), and remove (`rmdir`) directories.
