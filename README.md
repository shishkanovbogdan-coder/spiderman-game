<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Spider-Man Run</title>
<style>
body {
  margin: 0;
  background: #eaf4fa;
  font-family: Arial;
  text-align: center;
  color: #222;
}
h1 { color: #d92735; }
canvas {
  width: 96%;
  max-width: 800px;
  background: #eaf4fa;
  border-bottom: 4px solid #33485a;
  touch-action: manipulation;
}
button {
  padding: 16px 25px;
  margin: 8px;
  border: none;
  border-radius: 12px;
  background: #d92735;
  color: white;
  font-weight: bold;
  font-size: 18px;
}
#score { font-size: 22px; font-weight: bold; }
</style>
</head>
<body>

<h1>🕷️ SPIDER-MAN RUN</h1>
<p>Прыгай через препятствия!</p>
<div id="score">Счёт: 0</div>
<canvas id="game" width="800" height="330"></canvas>
<br>
<button onclick="jump()">🕸️ ПРЫЖОК</button>
<button onclick="restart()">↻ ЗАНОВО</button>
<p id="message">Нажми прыжок, чтобы начать!</p>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let player, obstacles, score, speed, frame, gameOver;

const ground = 270;

function restart() {
  player = { x: 100, y: 200, vy: 0 };
  obstacles = [];
  score = 0;
  speed = 6;
  frame = 0;
  gameOver = false;
  document.getElementById("message").textContent = "Вперёд, Человек-паук!";
  requestAnimationFrame(loop);
}

function jump() {
  if (gameOver) {
    restart();
    return;
  }
  if (player.y >= ground - 70) {
    player.vy = -15;
  }
}

document.addEventListener("keydown", e => {
  if (e.code === "Space" || e.code === "ArrowUp") {
    e.preventDefault();
    jump();
  }
});

function drawSpider(x, y) {
  ctx.save();
  ctx.translate(x, y);

  // Руки
  ctx.strokeStyle = "#c91e30";
  ctx.lineWidth = 10;
  ctx.lineCap = "round";
  ctx.beginPath();
  ctx.moveTo(13, 27);
  ctx.lineTo(0, 43);
  ctx.lineTo(-3, 51);
  ctx.moveTo(37, 27);
  ctx.lineTo(51, 42);
  ctx.lineTo(54, 50);
  ctx.stroke();

  // Туловище
  ctx.fillStyle = "#1457b5";
  ctx.fillRect(11, 22, 27, 31);
  ctx.fillStyle = "#d92735";
  ctx.fillRect(16, 25, 17, 20);

  // Эмблема паука
  ctx.strokeStyle = "black";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(24,29);
  ctx.lineTo(24,40);
  ctx.moveTo(24,32);
  ctx.lineTo(19,30);
  ctx.moveTo(24,32);
  ctx.lineTo(29,30);
  ctx.moveTo(24,36);
  ctx.lineTo(19,40);
  ctx.moveTo(24,36);
  ctx.lineTo(29,40);
  ctx.stroke();

  // Ноги
  ctx.strokeStyle = "#1457b5";
  ctx.lineWidth = 11;
  ctx.beginPath();
  ctx.moveTo(17,49);
  ctx.lineTo(12,62);
  ctx.lineTo(8,67);
  ctx.moveTo(32,49);
  ctx.lineTo(37,62);
  ctx.lineTo(42,67);
  ctx.stroke();

  // Голова
  ctx.fillStyle = "#d92735";
  ctx.beginPath();
  ctx.ellipse(25,10,14,16,0,0,Math.PI*2);
  ctx.fill();

  // Паутина на маске
  ctx.strokeStyle = "#71121d";
  ctx.lineWidth = 0.8;
  ctx.beginPath();
  ctx.moveTo(25,-5);
  ctx.lineTo(25,24);
  ctx.moveTo(12,9);
  ctx.lineTo(38,9);
  ctx.moveTo(14,0);
  ctx.lineTo(36,19);
  ctx.moveTo(36,0);
  ctx.lineTo(14,19);
  ctx.stroke();

  // Глаза
  ctx.fillStyle = "white";
  ctx.beginPath();
  ctx.moveTo(13,7);
  ctx.lineTo(22,9);
  ctx.lineTo(19,14);
  ctx.lineTo(13,12);
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(28,9);
  ctx.lineTo(37,7);
  ctx.lineTo(37,12);
  ctx.lineTo(31,14);
  ctx.fill();

  ctx.restore();
}

function draw() {
  ctx.clearRect(0,0,800,330);
  ctx.fillStyle = "#eaf4fa";
  ctx.fillRect(0,0,800,330);

  // Облака
  ctx.fillStyle = "white";
  [[130,65],[430,90],[650,48]].forEach(([x,y])=>{
    ctx.beginPath();
    ctx.arc(x,y,17,0,7);
    ctx.arc(x+19,y-7,20,0,7);
    ctx.arc(x+39,y,15,0,7);
    ctx.fill();
  });

  // Город
  ctx.fillStyle = "#c5d8e6";
  for(let i=0;i<800;i+=75){
    let h=35+(i*7%55);
    ctx.fillRect(i,ground-h,48,h);
  }

  // Земля
  ctx.fillStyle="#33485a";
  ctx.fillRect(0,ground,800,4);

  drawSpider(player.x,player.y);

  // Препятствия
  obstacles.forEach(o=>{
    ctx.fillStyle="#397d40";
    ctx.fillRect(o.x,o.y,o.w,o.h);
    ctx.fillRect(o.x-9,o.y+14,9,12);
    ctx.fillRect(o.x+o.w,o.y+8,8,12);
  });
}

function endGame() {
  gameOver = true;
  document.getElementById("message").textContent =
    "💥 Игра окончена! Счёт: " + Math.floor(score/5);
  draw();
  ctx.fillStyle="rgba(0,0,0,.6)";
  ctx.fillRect(0,0,800,330);
  ctx.fillStyle="white";
  ctx.textAlign="center";
  ctx.font="bold 39px Arial";
  ctx.fillText("ИГРА ОКОНЧЕНА",400,145);
  ctx.font="23px Arial";
  ctx.fillText("Счёт: "+Math.floor(score/5),400,185);
}

function loop() {
  if(gameOver) return;

  frame++;
  score++;
  speed += 0.001;

  player.vy += 0.75;
  player.y += player.vy;

  if(player.y > ground-70){
    player.y=ground-70;
    player.vy=0;
  }

  if(frame > 95){
    obstacles.push({
      x:810,
      y:ground-43,
      w:23,
      h:43
    });
    frame=0;
  }

  obstacles.forEach(o=>o.x-=speed);
  obstacles=obstacles.filter(o=>o.x>-40);

  for(const o of obstacles){
    if(
      player.x+37>o.x+3 &&
      player.x+9<o.x+o.w-2 &&
      player.y+67>o.y+3
    ){
      endGame();
      return;
    }
  }

  document.getElementById("score").textContent =
    "Счёт: "+Math.floor(score/5);

  draw();
  requestAnimationFrame(loop);
}

canvas.addEventListener("touchstart", e=>{
  e.preventDefault();
  jump();
},{passive:false});

restart();
</script>
</body>
</html>
