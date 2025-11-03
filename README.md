<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=noetovar5.Displaying-Date-and-Time"/>
# Displaying-Date-and-Time
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=js,html,css,java" />
  </a>
</p>
Displaying Date and Time in HTML Landing Page
Displaying Date and Time in HTML Landing Page

Thursday, October 30, 2025
3:09 PM

Step-by-Step Instructions
1. Open your HTML file in Visual Studio or any text editor.
2. Inside the <body> tag, preferably at the top, add the following code snippet.
HTML and JavaScript Code
<div style="position: absolute; top: 10px; right: 20px; font-family: Arial; font-size: 14px;" id="datetime"></div>

<script>
  function updateDateTime() {
    const now = new Date();
    const formatted = now.toLocaleString();
    document.getElementById('datetime').innerText = formatted;
  }

  setInterval(updateDateTime, 1000); // Update every second
  updateDateTime(); // Initial call
</script>
Explanation
- The <div> element is positioned in the top-right corner of the page using inline styles.
- The JavaScript function updateDateTime() gets the current date and time and updates the content of the <div> every second.
- The time is displayed in the user's local format using toLocaleString().<img width="692" height="467" alt="image" src="https://github.com/user-attachments/assets/df62e4f5-b499-4bd6-8be4-d4f55ef3b4a7" />
