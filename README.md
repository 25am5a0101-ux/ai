


<!DOCTYPE html>
<html>
<head>
<title>Neon Snake</title>
<style>
body {
  background: #080b18;
  color: white;
  text-align: center;
  font-family: Arial;
}
h1 { color: #22ff99; }
canvas {
  background: #151b2c;
  border: 3px solid #22ff99;
  max-width: 90vw;
}
button {
  background: #22ff99;
  border: none;
  padding: 12px 20px;
  margin: 10px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}
</style>
</head>
<body>

<h1>🐍 NEON SNAKE</h1>
<h3>Score: <span id="score">0</span></h3>

<canvas id="game" width="400" height="400"></canvas>
<br>
<button onclick="startGame()">START GAME</button>
<button onclick="pauseGame()">PAUSE</button>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const size = 20;
let snake, food, dx, dy, score;
let running = false;
let timer;

function startGame() {
  clearInterval(timer);

  snake = [{x: 200, y: 200}];
  food = {x: 100, y: 100};
  dx = size;
  dy = 0;
  score = 0;

  running = true;
  document.getElementById("score").innerText = score;

  timer = setInterval(update, 120);
  draw();
}

function pauseGame() {
  running = !running;
  if (running) {
    timer = setInterval(update, 120);
  } else {
    clearInterval(timer);
  }
}

document.addEventListener("keydown", e => {
  if (e.key === "ArrowUp" && dy === 0) {
    dx = 0; dy = -size;
  }
  if (e.key === "ArrowDown" && dy === 0) {
    dx = 0; dy = size;
  }
  if (e.key === "ArrowLeft" && dx === 0) {
    dx = -size; dy = 0;
  }
  if (e.key === "ArrowRight" && dx === 0) {
    dx = size; dy = 0;
  }
});

function update() {
  let head = {
    x: snake[0].x + dx,
    y: snake[0].y + dy
  };

  if (
    head.x < 0 || head.x >= 400 ||
    head.y < 0 || head.y >= 400 ||
    snake.some(p => p.x === head.x && p.y === head.y)
  ) {
    clearInterval(timer);
    running = false;
    alert("Game Over! Score: " + score);
    return;
  }

  snake.unshift(head);

  if (head.x === food.x && head.y === food.y) {
    score += 10;
    document.getElementById("score").innerText = score;
    placeFood();
  } else {
    snake.pop();
  }

  draw();
}

function placeFood() {
  food = {
    x: Math.floor(Math.random() * 20) * size,
    y: Math.floor(Math.random() * 20) * size
  };
}

function draw() {
  ctx.fillStyle = "#151b2c";
  ctx.fillRect(0, 0, 400, 400);

  ctx.fillStyle = "#22ff99";
  snake.forEach(p => {
    ctx.fillRect(p.x, p.y, size-2, size-2);
  });

  ctx.fillStyle = "#ff3355";
  ctx.fillRect(food.x, food.y, size-2, size-2);
}
</script>

</body>
</html>
