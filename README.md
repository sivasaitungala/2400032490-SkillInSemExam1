# 2400032490-SkillInSemExam1
<!DOCTYPE html>
<html>
<head>
  <title>Student Dashboard</title>
</head>
<body>
  <h1 id="welcome-message"></h1>

  <script>
    // Function to display personalized welcome message
    function showWelcome(name) {
      document.getElementById("welcome-message").textContent = `Welcome, ${name}!`;
    }

    // Example: dynamically render with different names
    const studentName = "Deepak"; // You can change this to any name
    showWelcome(studentName);
  </script>
</body>
</html>
