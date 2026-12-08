<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Snake and Ladder</title>
<style>
  body { font-family: Arial, sans-serif; text-align: center; margin: 8px; }
  #board { display: grid; grid-template-columns: repeat(10, minmax(0, 1fr)); max-width: 500px; margin: auto; }
  .cell { aspect-ratio: 1; border: 1px solid #999; font-size: 9px; line-height: 1.1; background: #fff4cc; color: #000; white-space: nowrap; overflow: hidden; }
  .ladder { background: #b8e6b8; }
  .snake { background: #ffb3b3; }
  button { font-size: 18px; padding: 10px 24px; margin: 5px; }
</style>
</head>
<body>
<h2>Snake and Ladder</h2>
<div id="board"></div>
<p id="waiting"></p>
<h3 id="msg">Red's turn</h3>
<button id="rollButton">Roll Dice</button>
<button id="restartButton">Restart</button>

<script>
const jumps = {4:14, 9:31, 21:42, 28:84, 51:67, 72:91, 80:99,
               17:7, 54:34, 62:19, 64:60, 87:24, 93:73, 95:75, 98:79};
const names = ["Red", "Blue"];
const icons = ["🔴", "🔵"];
let pos = [0, 0];
let turn = 0;
let over = false;

function draw() {
  let html = "";
  for (let row = 9; row >= 0; row--) {
    for (let col = 0; col < 10; col++) {
      const n = row * 10 + (row % 2 === 0 ? col + 1 : 10 - col);
      const to = jumps[n];
      const type = to ? (to > n ? "ladder" : "snake") : "";
      const jump = to ? (to > n ? "↑" : "↓") + to : "&nbsp;";
      const tokens = icons.filter((icon, i) => pos[i] === n).join("");
      html += `<div class="cell ${type}">${n}<br>${jump}<br>${tokens}</div>`;
    }
  }
  document.getElementById("board").innerHTML = html;
  document.getElementById("waiting").textContent =
    "Waiting to start: " + icons.filter((icon, i) => pos[i] === 0).join(" ");
}

function roll() {
  if (over) return;
  const dice = Math.floor(Math.random() * 6) + 1;
  let text = names[turn] + " rolled " + dice + ". ";

  if (pos[turn] + dice <= 100) {
    pos[turn] += dice;
    if (jumps[pos[turn]]) {
      pos[turn] = jumps[pos[turn]];
      text += "Jumped to " + pos[turn] + ". ";
    }
  } else {
    text += "Exact number needed. ";
  }

  if (pos[turn] === 100) {
    over = true;
    text += names[turn] + " wins! 🏆";
  } else {
    if (dice !== 6) turn = 1 - turn;
    text += names[turn] + "'s turn";
  }
  document.getElementById("msg").textContent = text;
  draw();
}

function restart() {
  pos = [0, 0];
  turn = 0;
  over = false;
  document.getElementById("msg").textContent = "Red's turn";
  draw();
}

document.getElementById("rollButton").addEventListener("click", roll);
document.getElementById("restartButton").addEventListener("click", restart);
draw();
</script>
</body>
</html>
