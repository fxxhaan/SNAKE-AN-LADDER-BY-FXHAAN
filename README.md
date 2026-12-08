<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Snake and Ladder</title>
<style>
  body { font-family: Arial; text-align: center; margin: 10px; }
  #board { display: grid; grid-template-columns: repeat(10, 1fr); max-width: 500px; margin: auto; }
  .cell { aspect-ratio: 1; border: 1px solid #999; font-size: 11px; color: #000; background: #fff4cc; overflow: hidden; }
  .ladder { background: #b8e6b8; }
  .snake { background: #ffb3b3; }
  button { font-size: 20px; padding: 10px 30px; margin: 10px; }
</style>
</head>
<body>
<h2>Snake and Ladder</h2>
<div id="board"></div>
<h3 id="msg">Red's turn</h3>
<button onclick="roll()">Roll Dice</button>
<button onclick="location.reload()">Restart</button>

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
      let n = row * 10 + (row % 2 == 0 ? col + 1 : 10 - col);
      let type = "", label = n;
      if (jumps[n]) {
        type = jumps[n] > n ? "ladder" : "snake";
        label += (jumps[n] > n ? " 🪜" : " 🐍") + jumps[n];
      }
      let tokens = icons.filter((icon, i) => pos[i] == n).join("");
      html += `<div class="cell ${type}">${label}<br>${tokens}</div>`;
    }
  }
  document.getElementById("board").innerHTML = html;
}

function roll() {
  if (over) return;
  let dice = Math.floor(Math.random() * 6) + 1;
  let text = names[turn] + " rolled " + dice + ". ";

  if (pos[turn] + dice <= 100) {
    pos[turn] += dice;
    if (jumps[pos[turn]]) {
      pos[turn] = jumps[pos[turn]];
      text += "Moved to " + pos[turn] + ". ";
    }
  }

  if (pos[turn] == 100) {
    over = true;
    text += names[turn] + " wins! 🏆";
  } else {
    if (dice != 6) turn = 1 - turn;
    text += names[turn] + "'s turn";
  }
  document.getElementById("msg").textContent = text;
  draw();
}

draw();
</script>
</body>
</html>
