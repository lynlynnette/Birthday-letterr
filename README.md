<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy 19th Birthday 💛</title>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Fredoka', sans-serif;
      background: linear-gradient(180deg, #fff7cc, #ffe680);
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }.card {
  background: #fffbe6;
  border-radius: 25px;
  padding: 30px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  text-align: center;
  position: relative;
}

.pompom {
  width: 120px;
  margin-bottom: 10px;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

h1 {
  font-size: 22px;
  color: #b38600;
}

p {
  font-size: 15px;
  color: #5a4a00;
  line-height: 1.6;
}

.heart {
  position: absolute;
  font-size: 20px;
  animation: floatHearts 5s linear infinite;
  color: #ffcc00;
}

@keyframes floatHearts {
  0% {
    transform: translateY(100vh);
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    transform: translateY(-10vh);
    opacity: 0;
  }
}

button {
  margin-top: 15px;
  padding: 10px 20px;
  border: none;
  border-radius: 20px;
  background: #ffcc00;
  color: #5a4a00;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #ffd633;
}

.hidden {
  display: none;
  margin-top: 15px;
}

  </style>
</head>
<body>
  <div class="card">
    <img class="pompom" src="https://i.imgur.com/6M513cC.png" alt="Pompompurin">
    <h1>Happy 19th Birthday, Love 💛</h1>
    <p>
      Hi baby, today is your special day and I just want to remind you
      how incredibly loved you are. You make my world softer, brighter,
      and warmer—just like this little yellow theme hehe.
    </p><button onclick="showMessage()">Click me 💌</button>

<p id="extra" class="hidden">
  I’m so grateful to have you in my life. Through every laugh,
  every small moment, and even the hard days—you’re always
  the person I choose.
  
  I hope this year brings you closer to your dreams, and I promise
  I’ll be right here loving you every step of the way.
  
  I love you so much. Happy 19th birthday, my girl 💛
</p>

  </div>  <script>
    function showMessage() {
      document.getElementById("extra").classList.remove("hidden");
    }

    function createHeart() {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.innerHTML = "💛";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (Math.random() * 2 + 3) + "s";
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 5000);
    }

    setInterval(createHeart, 300);
  </script></body>
</html>
