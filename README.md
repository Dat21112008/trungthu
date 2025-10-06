# trungthu
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trung Thu Bé Linh 💖</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: url('https://i.imgur.com/erjhMIz.png') no-repeat center/cover;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      font-family: "Segoe UI", sans-serif;
    }
    .message {
      font-size: 26px;
      font-weight: bold;
      color: #4b2e05;
      text-shadow: 1px 1px 3px rgba(255, 255, 255, 0.6);
      background: rgba(255, 247, 220, 0.85);
      padding: 25px 40px;
      border-radius: 20px;
      text-align: center;
      width: 80%;
      max-width: 700px;
      line-height: 1.6;
      box-shadow: 0 0 15px rgba(255, 255, 255, 0.7);
    }
    .heart {
      position: absolute;
      color: #ff4d6d;
      font-size: 20px;
      animation: float 5s linear infinite;
      opacity: 0.8;
      pointer-events: none;
    }
    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-800px) scale(1.5); opacity: 0; }
    }
  </style>
</head>
<body>
  <div class="message" id="text"></div>
  <script>
    window.onload = function () {
      const textElement = document.getElementById("text");
      const message =
        "Chúc em bé của tôi! 🌕\nTết Trung Thu luôn vui vẻ, hạnh phúc nhaaa...\nMãi yêu em, bé Linh 💖";
      let index = 0;
      function typeText() {
        if (index < message.length) {
          let char = message[index] === "\n" ? "<br>" : message[index];
          textElement.innerHTML += char;
          index++;
          setTimeout(typeText, 70);
        }
      }
      typeText();
      function createHeart() {
        const heart = document.createElement("div");
        heart.classList.add("heart");
        heart.textContent = "💖";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = 4 + Math.random() * 3 + "s";
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 7000);
      }
      setInterval(createHeart, 400);
    };
  </script>
</body>
</html>
