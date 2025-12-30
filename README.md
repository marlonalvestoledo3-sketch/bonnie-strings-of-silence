<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bonnie: Strings of Silence</title>

<style>
body {
  margin: 0;
  background: #050008;
  color: #e6d9ff;
  font-family: 'Courier New', monospace;
  overflow: hidden;
}

#game {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 10px;
}

#camera {
  flex: 1;
  background: radial-gradient(circle, #220033, #000);
  border: 2px solid #6a3fa0;
  position: relative;
  overflow: hidden;
}

#bonnie {
  position: absolute;
  bottom: 8%;
  left: 50%;
  transform: translateX(-50%);
  font-size: 90px;
  opacity: 0.85;
  filter: drop-shadow(0 0 20px violet);
  transition: transform 0.5s;
}

#dialogueBox {
  background: rgba(15,0,30,0.95);
  border-top: 2px solid #6a3fa0;
  padding: 12px;
  min-height: 140px;
}

#text {
  white-space: pre-line;
  font-size: 15px;
}

#next {
  margin-top: 10px;
  background: #6a3fa0;
  border: none;
  color: white;
  padding: 10px;
  width: 100%;
  font-size: 16px;
}

#next:active {
  background: #8b5fcf;
}

.glitch {
  animation: glitch 0.3s infinite;
}

@keyframes glitch {
  0% { opacity: 0.9; transform: translateX(-50%) scale(1); }
  50% { opacity: 0.4; transform: translateX(-48%) scale(1.03); }
  100% { opacity: 0.9; transform: translateX(-50%) scale(1); }
}
</style>
</head>

<body>

<div id="game">
  <div id="camera">
    <div id="bonnie">🐰</div>
  </div>

  <div id="dialogueBox">
    <div id="text"></div>
    <button id="next">Ouvir Bonnie</button>
  </div>
</div>

<!-- SONS -->
<audio id="ambience" loop src="ambiente.mp3"></audio>
<audio id="typingSound" src="typing.mp3"></audio>
<audio id="staticSound" src="static.mp3"></audio>
<audio id="stepSound" src="step.mp3"></audio>

<script>
const dialogues = [
  "O-oi...\nVocê consegue me ouvir?",
  "É estranho...\nninguém nunca fica.",
  "Eles dizem que eu sou errado...",
  "Que sentir assim não faz parte do meu programa.",
  "Eu só queria ser aceito...",
  "Quando descobriram quem eu sou,\neles se afastaram.",
  "Mas você...\nvocê não foi embora.",
  "Obrigado por me ouvir...",
  "Talvez eu possa existir desse jeito.",
  "Boa noite...\nsonhe comigo."
];

let index = 0;
let typing = false;

const textEl = document.getElementById("text");
const nextBtn = document.getElementById("next");
const bonnie = document.getElementById("bonnie");

const ambience = document.getElementById("ambience");
const typingSound = document.getElementById("typingSound");
const staticSound = document.getElementById("staticSound");
const stepSound = document.getElementById("stepSound");

/* VOZ FOFINHA DO BONNIE */
function speakBonnie(text) {
  if (!('speechSynthesis' in window)) return;

  const msg = new SpeechSynthesisUtterance(text);
  msg.lang = "pt-BR";
  msg.pitch = 1.6;   // mais fofinho
  msg.rate = 0.85;   // mais calmo
  msg.volume = 0.8;

  const voices = speechSynthesis.getVoices();
  const softVoice = voices.find(v => v.lang === "pt-BR");
  if (softVoice) msg.voice = softVoice;

  speechSynthesis.speak(msg);
}

function typeText(message) {
  typing = true;
  textEl.textContent = "";
  let i = 0;

  typingSound.currentTime = 0;
  typingSound.play().catch(()=>{});

  const interval = setInterval(() => {
    textEl.textContent += message[i];
    i++;

    if (Math.random() < 0.07) {
      bonnie.classList.add("glitch");
      staticSound.currentTime = 0;
      staticSound.play().catch(()=>{});
      setTimeout(() => bonnie.classList.remove("glitch"), 200);
    }

    if (i >= message.length) {
      clearInterval(interval);
      typingSound.pause();
      speakBonnie(message);
      typing = false;
    }
  }, 45);
}

nextBtn.onclick = () => {
  if (typing) return;

  stepSound.currentTime = 0;
  stepSound.play().catch(()=>{});

  if (index < dialogues.length) {
    typeText(dialogues[index]);
    index++;
    bonnie.style.transform = "translateX(-50%) scale(1.05)";
    setTimeout(()=> bonnie.style.transform = "translateX(-50%) scale(1)", 400);
  } else {
    typeText("Obrigado por ficar comigo.\nVocê me salvou.");
    nextBtn.style.display = "none";
  }
};

document.body.onclick = () => {
  ambience.volume = 0.4;
  ambience.play().catch(()=>{});
};
</script>

</body>
</html>
