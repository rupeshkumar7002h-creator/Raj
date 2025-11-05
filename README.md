<!doctype html>
<html>
<head>
  <meta charset="utf-8"/>
  <title>Private Page</title>
</head>
<body>
  <div id="locked">
    <h2>Page Locked</h2>
    <p>Is page ko dekhne ke liye URL me password add karo, jaise:</p>
    <code>?password=12345</code>
  </div>

  <div id="content" style="display:none;">
    <h1>Welcome 👋</h1>
    <p>Yeh page password enter karne ke baad dikhta hai.</p>
  </div>

  <script>
    const secret = "12345"; // Apna password yahan likho
    const params = new URLSearchParams(window.location.search);
    const pass = params.get('password');

    if (pass === secret) {
      document.getElementById('locked').style.display = 'none';
      document.getElementById('content').style.display = 'block';
    }
  </script>
</body>
</html>
