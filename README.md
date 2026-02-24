# practical3
<!DOCTYPE html>
<html>
<head>
    <title>Practical 3 - Student Registration Form</title>
</head>
<body>

    <h2>Student Registration Form</h2>

    <form>
        <label>Full Name:</label><br>
        <input type="text" name="fullname" required><br><br>

        <label>Email:</label><br>
        <input type="email" name="email" required><br><br>

        <label>Password:</label><br>
        <input type="password" name="password" required><br><br>

        <label>Gender:</label><br>
        <input type="radio" name="gender" value="Male"> Male
        <input type="radio" name="gender" value="Female"> Female
        <br><br>

        <label>Course:</label><br>
        <select name="course">
            <option>MCA</option>
            <option>BCA</option>
            <option>BSc IT</option>
        </select>
        <br><br>

        <label>Address:</label><br>
        <textarea rows="4" cols="30"></textarea>
        <br><br>

        <input type="submit" value="Register">
        <input type="reset" value="Clear">

    </form>

</body>
</html>
