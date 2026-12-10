

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nexus Gaming</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #090b18;
  color: white;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 8%;
  background: #111329;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #a855f7;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
}

.hero {
  text-align: center;
  padding: 100px 20px;
  background: linear-gradient(135deg, #17133d, #35105a, #10152e);
}

.hero h1 {
  font-size: 48px;
  margin-bottom: 15px;
}

.hero p {
  color: #ccc;
  margin-bottom: 25px;
}

button {
  background: #a855f7;
  border: none;
  color: white;
  padding: 13px 25px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #7e22ce;
}

section {
  padding: 50px 8%;
}

.games {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
  margin-top: 25px;
}

.card {
  background: #171a30;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  border: 1px solid #30304d;
}

.card h3 {
  margin: 15px 0;
}

.icon {
  font-size: 55px;
}

.game-box {
  background: #171a30;
  text-align: center;
  padding: 35px 15px;
  border-radius: 15px;
  margin-top: 20px;
}

#target {
  width: 65px;
  height: 65px;
  border-radius: 50%;
  background: #a855f7;
  border: 3px solid white;
  cursor: pointer;
  display: none;
  margin: 25px auto;
  box-shadow: 0 0 25px #a855f7;
}

footer {
  text-align: center;
  padding: 25px;
  background: #111329;
  color: #aaa;
}

@media(max-width:600px) {
  .hero h1 {
    font-size: 34px;
  }

  header {
    padding: 18px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">🎮 NEXUS</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#games">Games</a>
    <a href="#play">Play</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>LEVEL UP YOUR GAME</h1>
  <p>Discover games. Challenge yourself. Become a legend.</p>
  <button onclick="document.getElementById('games').scrollIntoView()">
    Explore Games
  </button>
</div>

<section id="games">
  <h2>🔥 Featured Games</h2>

  <div class="games">
    <div class="card">
      <div class="icon">🚀</div>
      <h3>Space Battle</h3>
      <p>Coming soon!</p>
    </div>

    <div class="card">
      <div class="icon">🏎️</div>
      <h3>Cyber Racing</h3>
      <p>Coming soon!</p>
    </div>

    <div class="card">
      <div class="icon">⚡</div>
      <h3>Neon Tap</h3>
      <p>Test your reaction speed!</p>
      <button onclick="startGame()">Play Now</button>
    </div>
  </div>
</section>

<section id="play">
  <h2>🎯 Play Neon Tap</h2>

  <div class="game-box">
    <h3>Score: <span id="score">0</span></h3>
    <h3>Time: <span id="time">20</span>s</h3>

    <p id="message">Press Start to play!</p>

    <button id="start" onclick="startGame()">Start Game</button>

    <div id="target" onclick="hitTarget()"></div>
  </div>
</section>

<footer>
  <p>© 2026 Nexus Gaming | All Rights Reserved</p>
</footer>

<script>
let score = 0;
let time = 20;
let timer;
let playing = false;

function startGame() {
  clearInterval(timer);

  score = 0;
  time = 20;
  playing = true;

  document.getElementById("score").innerText = score;
  document.getElementById("time").innerText = time;
  document.getElementById("message").innerText =
    "Tap the purple target!";
  document.getElementById("target").style.display = "block";
  document.getElementById("start").innerText = "Restart";

  timer = setInterval(function() {
    time--;
    document.getElementById("time").innerText = time;

    if (time <= 0) {
      clearInterval(timer);
      playing = false;
      document.getElementById("target").style.display = "none";
      document.getElementById("message").innerText =
        "Game Over! Final Score: " + score;
      document.getElementById("start").innerText = "Play Again";
    }
  }, 1000);
}

function hitTarget() {
  if (!playing) return;

  score++;

  document.getElementById("score").innerText = score;

  let target = document.getElementById("target");
  let x = Math.random() * 160 - 80;
  let y = Math.random() * 70 - 35;

  target.style.transform =
    `translate(${x}px, ${y}px)`;
}
</script>

</body>
</html>

