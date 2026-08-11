# PHP-and-HTML-basic-programs
program:
1. Welcome to HTML

<!DOCTYPE html>
<html>
<head>
    <title>Welcome Page</title>
</head>
<body>

<h1>Welcome to HTML</h1>

</body>
</html>

2. Headings, Paragraphs and Line Breaks

<!DOCTYPE html>
<html>
<head>
    <title>Headings and Paragraphs</title>
</head>
<body>

<h1>My Web Page</h1>

<h2>Introduction</h2>

<p>
HTML stands for HyperText Markup Language.<br>
It is used to create web pages.<br>
HTML provides the structure of a webpage.
</p>

<h3>About HTML</h3>

<p>
HTML uses different tags to display content on a webpage.
</p>

</body>
</html>

3. Ordered and Unordered List

<!DOCTYPE html>
<html>
<head>
    <title>HTML Lists</title>
</head>
<body>

<h2>Ordered List</h2>

<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>PHP</li>
</ol>

<h2>Unordered List</h2>

<ul>
    <li>Python</li>
    <li>Java</li>
    <li>C++</li>
    <li>PHP</li>
</ul>

</body>
</html>

4. Student Details Table

<!DOCTYPE html>
<html>
<head>
    <title>Student Details</title>
</head>
<body>

<h2>Student Details</h2>

<table border="1" cellpadding="8">

<tr>
    <th>Register No</th>
    <th>Name</th>
    <th>Course</th>
    <th>Marks</th>
</tr>

<tr>
    <td>101</td>
    <td>Anitha</td>
    <td>B.Sc Computer Science</td>
    <td>85</td>
</tr>

<tr>
    <td>102</td>
    <td>Priya</td>
    <td>B.Sc Computer Science</td>
    <td>90</td>
</tr>

<tr>
    <td>103</td>
    <td>Divya</td>
    <td>B.Sc Computer Science</td>
    <td>88</td>
</tr>

</table>

</body>
</html>

5. Text Formatting Tags

<!DOCTYPE html>
<html>
<head>
    <title>Text Formatting</title>
</head>
<body>

<h2>Text Formatting Tags</h2>

<p><b>This text is Bold</b></p>

<p><i>This text is Italic</i></p>

<p><u>This text is Underlined</u></p>

<p>Water formula is H<sub>2</sub>O</p>

<p>Mathematical expression: X<sup>2</sup> + Y<sup>2</sup></p>

</body>
</html>

6. Image and Hyperlink

<!DOCTYPE html>
<html>
<head>
    <title>Image and Hyperlink</title>
</head>
<body>

<h2>My Webpage</h2>

<h3>College Image</h3>

<img src="college.jpg" alt="College Image" width="300" height="200">

<br><br>

<a href="https://www.google.com" target="_blank">
    Visit Google
</a>

</body>
</html>

7. Registration Form Using HTML and PHP

<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>

<h2>Student Registration Form</h2>

<form method="post" action="">

Name:
<input type="text" name="name" required>
<br><br>

Email:
<input type="email" name="email" required>
<br><br>

Password:
<input type="password" name="password" required>
<br><br>

Gender:
<input type="radio" name="gender" value="Male" required>
Male

<input type="radio" name="gender" value="Female">
Female
<br><br>

Date of Birth:
<input type="date" name="dob" required>
<br><br>

Course:
<select name="course" required>
    <option value="">Select Course</option>
    <option value="B.Sc Computer Science">
        B.Sc Computer Science
    </option>
    <option value="BCA">
        BCA
    </option>
    <option value="B.Sc IT">
        B.Sc Information Technology
    </option>
</select>
<br><br>

<input type="submit" name="submit" value="Submit">

</form>

<?php

if (isset($_POST['submit'])) {

    $name = $_POST['name'];
    $email = $_POST['email'];
    $gender = $_POST['gender'];
    $dob = $_POST['dob'];
    $course = $_POST['course'];

    echo "<h2>Registration Details</h2>";
    echo "Name: " . htmlspecialchars($name) . "<br>";
    echo "Email: " . htmlspecialchars($email) . "<br>";
    echo "Gender: " . htmlspecialchars($gender) . "<br>";
    echo "Date of Birth: " . htmlspecialchars($dob) . "<br>";
    echo "Course: " . htmlspecialchars($course) . "<br>";
}

?>

</body>
</html>
output:
https://onecompiler.com/html#draft-ksc6
