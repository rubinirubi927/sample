<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Static webpage</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #111827, #312e81);
  color: white;
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 750px;
  margin: auto;
}

header {
  text-align: center;
  margin-bottom: 25px;
}

header h1 {
  color: #38bdf8;
  font-size: 32px;
}

.panel {
  background: #1e293b;
  padding: 22px;
  border-radius: 16px;
  margin-bottom: 18px;
  box-shadow: 0 5px 20px #0005;
}

.progress {
  height: 12px;
  background: #475569;
  border-radius: 20px;
  overflow: hidden;
  margin-top: 12px;
}

#progressBar {
  height: 100%;
  width: 0%;
  background: #22c55e;
  transition: 0.3s;
}

textarea {
  width: 100%;
  height: 130px;
  background: #0f172a;
  color: #4ade80;
  border: 2px solid #475569;
  border-radius: 10px;
  padding: 15px;
  font-size: 15px;
  resize: vertical;
}

button {
  padding: 12px 18px;
  border: none;
  border-radius: 9px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  margin: 8px 5px 0 0;
  transition: 0.2s;
}

button:hover {
  transform: scale(1.04);
}

.check {
  background: #22c55e;
  color: #052e16;
}

.hint {
  background: #facc15;
  color: #422006;
}

.next {
  background: #38bdf8;
  color: #082f49;
}

.reset {
  background: #ef4444;
  color: white;
}

#message {
  font-weight: bold;
  margin-top: 15px;
  min-height: 25px;
}

#preview {
  background: white;
  color: #111827;
  min-height: 100px;
  padding: 15px;
  border-radius: 10px;
  margin-top: 12px;
}

.stats {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
}

.stat {
  background: #334155;
  padding: 12px;
  border-radius: 10px;
  flex: 1;
  text-align: center;
}

.level {
  color: #facc15;
  font-weight: bold;
}

</style>
</head>

<body>

<div class="container">

<header>
  <h1>🎮 Static webpage</h1>
  <p>Learn HTML by playing!</p>
</header>

<div class="panel">
  <div class="stats">
    <div class="stat">
      ⭐ Score: <span id="score">0</span>
    </div>
    <div class="stat">
      🏆 Level: <span id="level">1</span>/5
    </div>
  </div>

  <p>Game Progress</p>
  <div class="progress">
    <div id="progressBar"></div>
  </div>
</div>

<div class="panel">
  <p class="level" id="levelTitle">LEVEL 1</p>
  <h2 id="question">Create a heading</h2>
  <p id="description">
    Write HTML code to create a heading that says Hello World.
  </p>

  <textarea id="code" placeholder="Write your HTML code here..."></textarea>

  <button class="check" onclick="checkAnswer()">
    ✓ Check Answer
  </button>

  <button class="hint" onclick="showHint()">
    💡 Hint
  </button>

  <button class="next" id="nextBtn" onclick="nextLevel()" hidden>
    Next Level →
  </button>

  <p id="message"></p>
  <p id="hintText"></p>
</div>

<div class="panel">
  <h3>🌐 Live Preview</h3>
  <div id="preview">
    Your webpage will appear here!
  </div>
</div>

<div class="panel">
  <button class="reset" onclick="restartGame()">
    ↻ Restart Game
  </button>
</div>

</div>

<script>

const challenges = [
  {
    title: "Create a heading",
    description: 'Write a heading that says "Hello World".',
    answer: /<h1[^>]*>\s*Hello World\s*<\/h1>/i,
    hint: "Use <h1>Hello World</h1>"
  },
  {
    title: "Create a paragraph",
    description: 'Create a paragraph saying "I love HTML".',
    answer: /<p[^>]*>\s*I love HTML\s*<\/p>/i,
    hint: "Use the <p> tag."
  },
  {
    title: "Make bold text",
    description: 'Make the word "Coding" bold.',
    answer: /<(b|strong)[^>]*>\s*Coding\s*<\/(b|strong)>/i,
    hint: "Use <b>Coding</b> or <strong>Coding</strong>."
  },
  {
    title: "Create a link",
    description: 'Create a link with the text "Google" pointing to https://google.com.',
    answer: /<a\b[^>]*href\s*=\s*["']https:\/\/google\.com\/?["'][^>]*>\s*Google\s*<\/a>/i,
    hint: 'Use <a href="https://google.com">Google</a>'
  },
  {
    title: "Create a list",
    description: 'Create an unordered list containing "HTML" and "CSS".',
    answer: /<ul[^>]*>(?=[\s\S]*<li[^>]*>\s*HTML\s*<\/li>)(?=[\s\S]*<li[^>]*>\s*CSS\s*<\/li>)[\s\S]*<\/ul>/i,
    hint: "Use <ul> with two <li> elements."
  }
];

let currentLevel = 0;
let score = 0;
let completed = false;

function loadLevel() {
  const challenge = challenges[currentLevel];

  document.getElementById("level").textContent =
    currentLevel + 1;

  document.getElementById("levelTitle").textContent =
    "LEVEL " + (currentLevel + 1);

  document.getElementById("question").textContent =
    challenge.title;

  document.getElementById("description").textContent =
    challenge.description;

  document.getElementById("code").value = "";

  document.getElementById("message").textContent = "";
  document.getElementById("hintText").textContent = "";

  document.getElementById("preview").textContent =
    "Your webpage will appear here!";

  document.getElementById("nextBtn").hidden = true;

  completed = false;
  updateProgress();
}

function checkAnswer() {
  const code = document.getElementById("code").value;
  const challenge = challenges[currentLevel];

  document.getElementById("preview").innerHTML =
    code;

  if (challenge.answer.test(code)) {

    if (!completed) {
      score += 10;
      completed = true;
    }

    document.getElementById("score").textContent = score;

    document.getElementById("message").textContent =
      "🎉 Excellent! Correct Answer! +10 Points";

    document.getElementById("message").style.color =
      "#4ade80";

    document.getElementById("nextBtn").hidden = false;

    updateProgress();

  } else {

    document.getElementById("message").textContent =
      "❌ Not quite! Try again.";

    document.getElementById("message").style.color =
      "#f87171";
  }
}

function showHint() {
  document.getElementById("hintText").textContent =
    "💡 " + challenges[currentLevel].hint;
}

function nextLevel() {

  if (!completed) return;

  if (currentLevel < challenges.length - 1) {
    currentLevel++;
    loadLevel();
  } else {
    showWinner();
  }
}

function showWinner() {
  document.getElementById("question").textContent =
    "🏆 Congratulations!";

  document.getElementById("description").textContent =
    "You completed all 5 HTML coding levels!";

  document.getElementById("code").value = "";

  document.getElementById("message").textContent =
    "Your final score: " + score + " / 50";

  document.getElementById("message").style.color =
    "#4ade80";

  document.getElementById("nextBtn").hidden = true;

  document.getElementById("preview").textContent =
    "🎉 You are an HTML Coding Master!";

  currentLevel = challenges.length;
  updateProgress();
}

function updateProgress() {
  document.getElementById("progressBar").style.width =
    (currentLevel / challenges.length * 100) + "%";
}

function restartGame() {
  currentLevel = 0;
  score = 0;

  document.getElementById("score").textContent = "0";

  loadLevel();
}

loadLevel();

</script>

</body>
</html>
