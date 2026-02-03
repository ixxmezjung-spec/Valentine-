<!DOCTYPE html>
<html>
<head>
  <title>Valentine 💖</title>
  <style>
    body {
      background: #f9c5d1;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: Arial;
    }
    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      width: 300px;
    }
    button {
      padding: 12px 25px;
      border-radius: 25px;
      border: none;
      font-size: 16px;
      margin: 10px;
    }
    #yes {
      background: #ff4d6d;
      color: white;
    }
    #no {
      background: #eee;
      position: absolute;
    }
  </style>
</head>

<body>
  <div class="card">
    <h2>Mutu, will you be my Valentine? 💘</h2>
    <button id="yes" onclick="alert('Yay Mutu 💖🥰')">Yes</button>
    <button id="no">No</button>
  </div>

  <script>
    const noBtn = document.getElementById("no");
    noBtn.addEventListener("touchstart", () => {
      const x = Math.random() * window.innerWidth;
      const y = Math.random() * window.innerHeight;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    });
  </script>
</body>
</html>
