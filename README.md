# birthday-surprise
my birthday celebration website 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Birthday Surprise ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  text-align: center;
  color: white;
  background: linear-gradient(135deg,#180b45,#8c267f,#ff5795);
  overflow-x: hidden;
}

#intro {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

h1 {
  font-size: 35px;
  animation: glow 1.5s infinite alternate;
}

@keyframes glow {
  to {
    text-shadow: 0 0 20px yellow,0 0 35px pink;
  }
}

button {
  border: none;
  border-radius: 35px;
  padding: 16px 28px;
  background: #ffe66d;
  color: #85256f;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 0 20px #ffb5dd;
}

#party {
  display: none;
  padding: 45px 15px;
  min-height: 100vh;
}

.name {
  font-size: 30px;
  color: #ffe66d;
  margin: 20px;
}

.cake {
  font-size: 110px;
  animation: bounce 1s infinite alternate;
  margin: 25px;
}

@keyframes bounce {
  to { transform: translateY(-18px); }
}

.balloon {
  position: fixed;
  bottom: -100px;
  font-size: 40px;
  animation: fly 7s linear infinite;
  z-index: 1;
  pointer-events: none;
}

@keyframes fly {
  to { transform: translateY(-120vh) rotate(30deg); }
}

.heart {
  position: fixed;
  top: -40px;
  font-size: 25px;
  animation: fall 5s linear forwards;
  pointer-events: none;
}

@keyframes fall {
  to { transform: translateY(110vh) rotate(360deg); }
}

#surprise {
  display: none;
  font-size: 23px;
  margin: 25px;
}

</style>
</head>

<body>

<!-- START SCREEN -->

<div id="intro">
  <h1>🎁 A Special Surprise</h1>
  <p>Someone has a birthday surprise for you ❤️</p>
  <button onclick="startParty()">
    Open Surprise 💖
  </button>
</div>

<!-- BIRTHDAY SCREEN -->

<div id="party">

  <h1>🎉 HAPPY BIRTHDAY 🎉</h1>

  <div class="name">Dear Best Friend ❤️</div>

  <div class="cake">🎂</div>

  <p>
    May your life be full of happiness!<br>
    Stay blessed and keep smiling. ❤️
  </p>

  <button onclick="showSurprise()">
    Another Surprise 🎁
  </button>

  <div id="surprise">
    🎊 SURPRISE! 🎊
    <p>You are very special! ❤️</p>
    <p>Lots of love and best wishes! 🌹</p>
  </div>

</div>

<script>

let started = false;

function startParty() {

  if(started) return;
  started = true;

  document.getElementById("intro").style.display = "none";
  document.getElementById("party").style.display = "block";

  // Create balloons
  for(let i=0; i<20; i++) {

    let b = document.createElement("div");

    b.className = "balloon";
    b.innerHTML = ["🎈","🎈","🎀"][i%3];

    b.style.left = Math.random()*100+"%";
    b.style.animationDelay = Math.random()*6+"s";

    document.body.appendChild(b);
  }

  // Falling hearts
  setInterval(() => {

    let h = document.createElement("div");

    h.className = "heart";
    h.innerHTML = "❤️";
    h.style.left = Math.random()*100+"%";

    document.body.appendChild(h);

    setTimeout(() => h.remove(),5000);

  },400);
}

function showSurprise() {
  document.getElementById("surprise").style.display = "block";
}

</script>

</body>
</html>
