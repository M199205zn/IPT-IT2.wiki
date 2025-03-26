# **File Management in PHP**
PHP provides robust file management capabilities, allowing users to **upload, download, read, write, and manage files and directories**. Let's go through each of these topics in detail.

---

## **1. Uploading Files in PHP**
File uploads allow users to store images, documents, and other files on a server.

### **Steps for File Uploading**
1. Create an **HTML form** to select a file.
2. Configure **PHP settings** to allow file uploads.
3. Use **PHP to handle the uploaded file**.

### **HTML Form for File Upload**
```html
<form action="upload.php" method="POST" enctype="multipart/form-data">
    Select file: <input type="file" name="fileToUpload">
    <input type="submit" value="Upload File" name="submit">
</form>
```

### **PHP Script to Handle File Upload (upload.php)**
```php
<?php
$targetDir = "uploads/"; // Directory to save files
$targetFile = $targetDir . basename($_FILES["fileToUpload"]["name"]);
$fileType = strtolower(pathinfo($targetFile, PATHINFO_EXTENSION));

// Check if the file already exists
if (file_exists($targetFile)) {
    echo "Sorry, file already exists.";
} elseif ($_FILES["fileToUpload"]["size"] > 500000) { // Limit file size
    echo "Sorry, your file is too large.";
} elseif ($fileType != "jpg" && $fileType != "png" && $fileType != "pdf") { // Allow only specific file types
    echo "Sorry, only JPG, PNG, and PDF files are allowed.";
} else {
    if (move_uploaded_file($_FILES["fileToUpload"]["tmp_name"], $targetFile)) {
        echo "The file " . htmlspecialchars(basename($_FILES["fileToUpload"]["name"])) . " has been uploaded.";
    } else {
        echo "Error uploading file.";
    }
}
?>
```

---

## **2. Downloading Files in PHP**
Downloading files from the server can be done using PHP's `header()` function.

### **PHP Script to Handle File Download (download.php)**
```php
<?php
$file = "uploads/example.pdf"; // Path to the file

if (file_exists($file)) {
    header('Content-Description: File Transfer');
    header('Content-Type: application/octet-stream');
    header('Content-Disposition: attachment; filename="' . basename($file) . '"');
    header('Expires: 0');
    header('Cache-Control: must-revalidate');
    header('Pragma: public');
    header('Content-Length: ' . filesize($file));
    readfile($file);
    exit;
} else {
    echo "File not found.";
}
?>
```
**Usage:** Clicking a download button with the following link:
```html
<a href="download.php">Download File</a>
```

---

## **3. Reading and Writing Entire Files**
PHP offers multiple ways to **read and write files**, either in full or line by line.

### **Reading an Entire File (`file_get_contents`)**
```php
<?php
$contents = file_get_contents("example.txt");
echo nl2br($contents); // Converts newlines to <br>
?>
```

### **Writing an Entire File (`file_put_contents`)**
```php
<?php
file_put_contents("example.txt", "This is the new content of the file.");
?>
```

### **Appending Data to a File**
```php
<?php
file_put_contents("example.txt", "Appended text.\n", FILE_APPEND);
?>
```

### **Reading a File Line by Line (`fgets`)**
```php
<?php
$file = fopen("example.txt", "r");
while (!feof($file)) {
    echo fgets($file) . "<br>";
}
fclose($file);
?>
```

---

## **4. Managing Files and Directories**
### **Checking If a File or Directory Exists**
```php
<?php
if (file_exists("example.txt")) {
    echo "File exists.";
} else {
    echo "File does not exist.";
}
?>
```

### **Getting File Information**
```php
<?php
echo "File size: " . filesize("example.txt") . " bytes";
echo "File type: " . filetype("example.txt");
?>
```

### **Renaming a File**
```php
<?php
rename("oldname.txt", "newname.txt");
?>
```

### **Deleting a File**
```php
<?php
unlink("example.txt");
?>
```

### **Creating a Directory**
```php
<?php
mkdir("new_folder");
?>
```

### **Deleting a Directory**
```php
<?php
rmdir("new_folder");
?>
```

### **Listing All Files in a Directory**
```php
<?php
$files = scandir("uploads/");
foreach ($files as $file) {
    if ($file != "." && $file != "..") {
        echo $file . "<br>";
    }
}
?>
```

---

## **Conclusion**
- **Uploading Files**: Use `move_uploaded_file()` with validation.
- **Downloading Files**: Use `header()` and `readfile()`.
- **Reading and Writing Files**: Use `file_get_contents()`, `file_put_contents()`, `fread()`, and `fwrite()`.
- **Managing Files and Directories**: Use `file_exists()`, `rename()`, `unlink()`, `mkdir()`, and `rmdir()`.
