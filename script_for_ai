<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Game AI Chatbot</title>
<style>
body { font-family: Arial; background:#121212; color:white; display:flex; justify-content:center; align-items:center; height:100vh; margin:0;}
.chat-container { width:400px; background:#1f1f1f; border-radius:10px; padding:20px; display:flex; flex-direction:column;}
#chat-box { height:300px; overflow-y:auto; border:1px solid #333; padding:10px; border-radius:5px; margin-bottom:10px;}
.message { margin:5px 0; }
.user { color:#4caf50; }
.bot { color:#ff9800; }
#user-input { padding:10px; border-radius:5px; border:none; width:calc(100% - 90px);}
#send-btn { padding:10px; margin-left:10px; border-radius:5px; border:none; background:#4caf50; color:white; cursor:pointer;}
</style>
</head>
<body>
<div class="chat-container">
  <div id="chat-box"></div>
  <div style="display:flex;">
    <input type="text" id="user-input" placeholder="Typ hier je vraag..."/>
    <button id="send-btn">Stuur</button>
  </div>
</div>

<script>
// Referenties
const chatBox = document.getElementById('chat-box');
const userInput = document.getElementById('user-input');
const sendBtn = document.getElementById('send-btn');

// Simuleert AI antwoorden
function getAIResponse(msg) {
    const text = msg.toLowerCase();
    if(text.includes('tip')) return "Probeer altijd je resources te sparen in het begin!";
    if(text.includes('level up')) return "Focus op quests en dagelijkse challenges om snel te levelen.";
    if(text.includes('boss')) return "Gebruik sterke wapens en bekijk de zwakke punten van de boss.";
    if(text.includes('game')) return "Vertel me welke game je speelt, dan kan ik je tips geven!";
    return "Hmm, ik weet dat niet zeker. Kun je het iets specifieker maken over je game?";
}

// Bericht toevoegen
function addMessage(sender, text) {
    const msgDiv = document.createElement('div');
    msgDiv.classList.add('message', sender);
    msgDiv.textContent = text;
    chatBox.appendChild(msgDiv);
    chatBox.scrollTop = chatBox.scrollHeight;
}

// Verzenden
sendBtn.addEventListener('click', () => {
    const msg = userInput.value.trim();
    if(!msg) return;
    addMessage('user', 'Jij: ' + msg);
    userInput.value = '';
    setTimeout(() => {
        const botReply = getAIResponse(msg);
        addMessage('bot', 'AI: ' + botReply);
    }, 500);
});

userInput.addEventListener('keypress', e => {
    if(e.key==='Enter') sendBtn.click();
});
</script>
</body>
</html>
