<!---بسم الله الرحمن الرحيم 
ده امتحان علشان امقدم في جائزة الدوله للمبدع الصغير اسمي حسين عادل انا عملت  الذكاء الاصطناعي-->
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <script>
        document.addEventListener('DOMContentLoaded', function () {
          const checkbox = document.getElementById('theme-switch');
          if (!checkbox) return;

          // Ensure .darkmode rules exist (fixes missing selector issue)
          const s = document.createElement('style');
          s.textContent = `
            .darkmode { background-color: #000000 !important; color: #fff !important; }
            .darkmode body, .darkmode #chat { background-color: #000 !important; color: #fff !important; }
          `;
          document.head.appendChild(s);

          const apply = (on) => {
            document.documentElement.classList.toggle('darkmode', on);
            localStorage.setItem('darkmode', on ? '1' : '0');
          };

          const saved = localStorage.getItem('darkmode');
          if (saved === '1') {
            checkbox.checked = true;
            apply(true);
          }

          checkbox.addEventListener('change', () => apply(checkbox.checked));
        });
        </script>
        <style>
    :root.darkmode {
      background-color: #000000;
      color: #fff;
    }
    body {
      background-color: #fff;
      color: #374151;
      transition: background-color 0.3s ease;
    }
.toggle-checkbox{
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

.toggle-slot{
  font-size: 10px;
  position: relative;
  height: 3.5em;
  width: 7em;
  border: 0px solid transparent;
  border-radius: 10em;
  background-color: rgb(255, 255, 255);
  transition: background-color 250ms;
}

.toggle-checkbox:checked ~ .toggle-slot{
  background-color: #374151;
}

.toggle-button{
  transform: translate(0.3em, 0.25em);
  position: absolute;
  height: 3em;
  width: 3em;
  border-radius: 50%;
  background-color: #ffeccf;
  box-shadow: inset 0px 0px 0px 0.75em #ffbb52;
  transition: background-color 250ms, border-color 250ms, transform 500ms cubic-bezier(.26,2,.46,.71);
}

.toggle-checkbox:checked ~ .toggle-slot .toggle-button {
  background-color: #485367;
  box-shadow: inset 0px 0px 0px 0.75em white;
  transform: translate(3.65em, 0.25em);
}

.sun-icon {
  position: absolute;
  height: 6em;
  width: 6em;
  color: #ffbb52;
}

.sun-icon-wrapper {
  position: absolute;
  height: 6em;
  width: 6em;
  opacity: 1;
  transform: translate(2em, 2em) rotate(15deg);
  transform-origin: 50% 50%;
  transition: opacity 150ms, transform 500ms cubic-bezier(.26,2,.46,.71);
}

.toggle-checkbox:checked ~ .toggle-slot .sun-icon-wrapper {
  opacity: 0;
  transform: translate(3em, 2em) rotate(0deg);
}

.moon-icon {
  position: absolute;
  height: 6em;
  width: 6em;
  color: white;
}

.moon-icon-wrapper {
  position: absolute;
  height: 6em;
  width: 6em;
  opacity: 0;
  transform: translate(11em, 2em) rotate(0deg);
  transform-origin: 50% 50%;
  transition: opacity 150ms, transform 500ms cubic-bezier(.26,2.5,.46,.71);
}

.toggle-checkbox:checked ~ .toggle-slot .moon-icon-wrapper {
  opacity: 1;
  transform: translate(2em, 2em) rotate(-15deg);
}
        </style>
     <style>
.txt {
  position: relative;
  font-family: sans-serif;
  font-size: 50px;
  top: 30%;
  left: 30%;
  letter-spacing: 4px;
  overflow: hidden;
  background: linear-gradient(90deg, #fff 10%, #4d4d4d 20%);
  background-repeat: no-repeat;
  background-size: 80%;
  animation: animate 3s linear infinite;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: rgba(255, 255, 255, 0);
}

@keyframes animate {
  0% {
    background-position: -500%;
  }
  100% {
    background-position: 500%;
  }
}
 </style>
<script>
document.addEventListener('DOMContentLoaded', function () {
   // Simple client-side AI (rule-based). Expand rules as needed.
        const chat = document.getElementById('chat');
        const input = document.getElementById('input');
        const send = document.getElementById('send');

        function appendMessage(text, who = 'ai') {
            const wrap = document.createElement('div');
            wrap.className = 'msg ' + (who === 'user' ? 'user' : 'ai');
            const bubble = document.createElement('div');
            bubble.className = 'bubble ' + (who === 'user' ? 'user' : 'ai');
            bubble.textContent = text;
            wrap.appendChild(bubble);
            if (chat) {
                chat.appendChild(wrap);
                chat.scrollTop = chat.scrollHeight;
            }
        }

        function simulateTypingAndReply(userText) {
            appendMessage(userText, 'user');
            if (input) input.value = '';
            // show "typing" indicator
            if (!chat) return;
            const typing = document.createElement('div');
            typing.className = 'msg ai';
            const bubble = document.createElement('div');
            bubble.className = 'bubble ai';
            bubble.textContent = '...';
            typing.appendChild(bubble);
            chat.appendChild(typing);
            chat.scrollTop = chat.scrollHeight;

            setTimeout(() => {
                if (chat && chat.contains(typing)) chat.removeChild(typing);
                const reply = aiReply(userText.trim());
                appendMessage(reply, 'ai');
            }, 600 + Math.min(userText.length * 20, 1200));
        }

        function aiReply(text) {
            if (!text) return "I didn't get anything — type a question or command.";
            const lower = text.toLowerCase();

            // language English
            if (/(hello|hi|hey|yo|greetings)\b/.test(lower)) {
                return "Hello! nice to meet you";
            }
            // language Arabic
            if (/(مرحبا|اهلا|ازيك)\b/.test(text)) {
              return "مرحبا، سعدني مقابلتك";
            }
            // language Mandarin Chinese
            if (/(你好|喂)\b/.test(text)) {
              return "很高兴见到你";
            }
            // language Russian
            if (/(привет|здороваться)\b/i.test(text)) {
              return "рад встрече";
            }
            // language Japanese
            if (/(こんにちは|今日は)\b/.test(text)) {
              return "はじめまして";
            }
            // language French
            if (/(bonjour|tiens|salut)\b/i.test(text)) {
              return "ravi de vous rencontrer";
            }
            // language German
            if (/(hallo|guten tag)\b/i.test(text)){
              return "Schön, dich kennenzulernen";
            }
            // language Spanish
            if (/(hola|caramba|oiga)\b/i.test(text)){
              return "Encantada de conocerte";
            }
            if (/(how are you))\b/i.test(text)) {
              return "im fine thank you";
            }
            if (lower.includes('help')) {
                return "Commands:\n- time — show current time\n- calculate <expression> — do basic math (e.g., calculate 12/4+3)\n- echo <text> — I repeat what you say\n- hello — greeting";
            }

            if (lower.includes('time')) {
                return "Current time: " + new Date().toLocaleString();
            }

            if (lower.startsWith('echo ')) {
                return text.slice(5);
            }
            // small talk / default
            if (lower.includes('what today')) {
                // Return the current weekday in a safe way instead of using undefined identifiers
                const today = new Date();
                const weekday = today.toLocaleDateString(undefined, { weekday: 'long' });
                return `Today is ${weekday}.`;
            }
            if (lower.includes('weather')) {
                // Provide a simple canned response instead of relying on external data or undefined values
                const sampleTemps = [18, 18, 17, 16, 19, 22, 25, 27, 28, 29];
                return `I can't fetch live weather here, but sample temperatures are: ${sampleTemps.join(', ')}°C.`;
            }

            // fallback: basic transformation and suggestions
            if (lower.endsWith('?')) {
                return "Interesting question. I don't have external data, but I can do simple tasks. Try 'help'.";
            }

            return "how I can help you";
        }

        if (send) {
            send.addEventListener('click', () => {
                const v = input && input.value ? input.value.trim() : '';
                if (!v) return;
                simulateTypingAndReply(v);
            });
        }

        if (input) {
            input.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    if (send) send.click();
                }
            });
        }

        // welcome message
        if (chat) appendMessage("Hello there My name Cyber how I can help you");
        if (input) input.focus();
});
</script>
  </head>
  <body>
    <label>
    <input id="theme-switch" class="toggle-checkbox" type="checkbox">
    <div class="toggle-slot">
      <div class="sun-icon-wrapper">
      <div class="iconify sun-icon" data-icon="feather-sun" data-inline="false">☀️</div>
      </div>
      <div class="toggle-button"></div>
      <div class="moon-icon-wrapper">
      <div class="iconify moon-icon" data-icon="feather-moon" data-inline="false">🌙</div>
      </div>
    </div>
    </label>
    <p class="txt">AI is here</p>
 <div class="app">
    <!-- Chat area -->
    <div class="grid"></div>
    <div id="chat" style="max-width:400px;margin:20px auto 0 auto;padding:10px;border-radius:8px;background:#222;color:#fff;min-height:120px;overflow-y:auto;"></div>
<div id="poda">
  <div class="glow"></div>
  <div class="darkBorderBg"></div>
  <div class="darkBorderBg"></div>
  <div class="darkBorderBg"></div>

 <div class="white"></div>

 <div class="border"></div>
    <div id="main">
      <input id="input" placeholder="Search..." type="text" name="text" class="input" />
      <button id="send" type="button" aria-label="Send" class="send-button"></button>
      <!-- keep your existing decorative input controls -->
      <div id="input-mask"></div>
      <div id="pink-mask"></div>
      <div class="filterBorder"></div>
      <div id="filter-icon">
    <div class="filter-inner">
        <svg
        preserveAspectRatio="none"
        height="27"
        width="27"
        viewBox="4.8 4.56 14.832 15.408"
        fill="none"
      >
        <!-- file / voice labels and icons kept for appearance -->
        <!-- ...existing decorative HTML retained (SVGs, labels, .ai etc.)... -->
        <path
          d="M8.16 6.65002H15.83C16.47 6.65002 16.99 7.17002 16.99 7.81002V9.09002C16.99 9.56002 16.7 10.14 16.41 10.43L13.91 12.64C13.56 12.93 13.33 13.51 13.33 13.98V16.48C13.33 16.83 13.1 17.29 12.81 17.47L12 17.98C11.24 18.45 10.2 17.92 10.2 16.99V13.91C10.2 13.5 9.97 12.98 9.73 12.69L7.52 10.36C7.23 10.08 7 9.55002 7 9.20002V7.87002C7 7.17002 7.52 6.65002 8.16 6.65002Z"
          stroke="#d6d6e6"
          stroke-width="1"
          stroke-miterlimit="10"
          stroke-linecap="round"
          stroke-linejoin="round"
        ></path>
         </svg>
    </div>
    <div id="search-icon">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        viewBox="0 0 24 24"
        stroke-width="2"
        stroke-linejoin="round"
        stroke-linecap="round"
        height="24"
        fill="none"
        class="feather feather-search"
      >
       <circle stroke="url(#search)" r="8" cy="11" cx="11"></circle>
        <line
          stroke="url(#searchl)"
          y2="16.65"
          y1="22"
          x2="16.65"
          x1="22"
        ></line>
        <defs>
          <linearGradient gradientTransform="rotate(50)" id="search">
            <stop stop-color="#f8e7f8" offset="0%"></stop>
            <stop stop-color="#b6a9b7" offset="50%"></stop>
          </linearGradient>
          <linearGradient id="searchl">
            <stop stop-color="#b6a9b7" offset="0%"></stop>
            <stop stop-color="#837484" offset="50%"></stop>
          </linearGradient>
        </defs>
      </svg>
    </div>
  </div>
</div>
<style>
.grid {
  height: 800px;
  width: 800px;
  background-image: linear-gradient(to right, #0f0f10 1px, transparent 1px),
    linear-gradient(to bottom, #0f0f10 1px, transparent 1px);
  background-size: 1rem 1rem;
  background-position: center center;
  position: absolute;
  z-index: -1;
  filter: blur(1px);
}
.white,
.border,
.darkBorderBg,
.glow {
  max-height: 70px;
  max-width: 314px;
  height: 100%;
  width: 100%;
  position: absolute;
  overflow: hidden;
  z-index: -1;
  /* Border Radius */
  border-radius: 12px;
  filter: blur(3px);
}
.input {
  background-color: #010201;
  border: none;
  /* padding:7px; */
  width: 301px;
  height: 56px;
  border-radius: 10px;
  color: white;
  padding-inline: 59px;
  font-size: 18px;
}
#poda {
  display: flex;
  align-items: center;
  justify-content: center;
}
.input::placeholder {
  color: #c0b9c0;
}

.input:focus {
  outline: none;
}

#main:focus-within > #input-mask {
  display: none;
}

#input-mask {
  pointer-events: none;
  width: 100px;
  height: 20px;
  position: absolute;
  background: linear-gradient(90deg, transparent, black);
  top: 18px;
  left: 70px;
}
#pink-mask {
  pointer-events: none;
  width: 30px;
  height: 20px;
  position: absolute;
  background: #cf30aa;
  top: 10px;
  left: 5px;
  filter: blur(20px);
  opacity: 0.8;
  /* animation: leftright 4s ease-in infinite; */
  transition: all 2s;
}
#main:hover > #pink-mask {
  /* animation: rotate 4s linear infinite; */
  opacity: 0;
}

.white {
  max-height: 63px;
  max-width: 307px;
  border-radius: 10px;
  filter: blur(2px);
}

.white::before {
  content: "";
  z-index: -2;
  text-align: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(83deg);
  position: absolute;
  width: 600px;
  height: 600px;
  background-repeat: no-repeat;
  background-position: 0 0;
  filter: brightness(1.4);
  background-image: conic-gradient(
    rgba(0, 0, 0, 0) 0%,
    #a099d8,
    rgba(0, 0, 0, 0) 8%,
    rgba(0, 0, 0, 0) 50%,
    #dfa2da,
    rgba(0, 0, 0, 0) 58%
  );
  /* animation: rotate 4s linear infinite; */
  transition: all 2s;
}
.border {
  max-height: 59px;
  max-width: 303px;
  border-radius: 11px;
  filter: blur(0.5px);
}
.border::before {
  content: "";
  z-index: -2;
  text-align: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(70deg);
  position: absolute;
  width: 600px;
  height: 600px;
  filter: brightness(1.3);
  background-repeat: no-repeat;
  background-position: 0 0;
  background-image: conic-gradient(
    #1c191c,
    #402fb5 5%,
    #1c191c 14%,
    #1c191c 50%,
    #cf30aa 60%,
    #1c191c 64%
  );
  /* animation: rotate 4s 0.1s linear infinite; */
  transition: all 2s;
}
.darkBorderBg {
  max-height: 65px;
  max-width: 312px;
}
.darkBorderBg::before {
  content: "";
  z-index: -2;
  text-align: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(82deg);
  position: absolute;
  width: 600px;
  height: 600px;
  background-repeat: no-repeat;
  background-position: 0 0;
  background-image: conic-gradient(
    rgba(0, 0, 0, 0),
    #18116a,
    rgba(0, 0, 0, 0) 10%,
    rgba(0, 0, 0, 0) 50%,
    #6e1b60,
    rgba(0, 0, 0, 0) 60%
  );
  transition: all 2s;
}
#poda:hover > .darkBorderBg::before {
  transform: translate(-50%, -50%) rotate(262deg);
}
#poda:hover > .glow::before {
  transform: translate(-50%, -50%) rotate(240deg);
}
#poda:hover > .white::before {
  transform: translate(-50%, -50%) rotate(263deg);
}
#poda:hover > .border::before {
  transform: translate(-50%, -50%) rotate(250deg);
}

#poda:hover > .darkBorderBg::before {
  transform: translate(-50%, -50%) rotate(-98deg);
}
#poda:hover > .glow::before {
  transform: translate(-50%, -50%) rotate(-120deg);
}
#poda:hover > .white::before {
  transform: translate(-50%, -50%) rotate(-97deg);
}
#poda:hover > .border::before {
  transform: translate(-50%, -50%) rotate(-110deg);
}

#poda:focus-within > .darkBorderBg::before {
  transform: translate(-50%, -50%) rotate(442deg);
  transition: all 4s;
}
#poda:focus-within > .glow::before {
  transform: translate(-50%, -50%) rotate(420deg);
  transition: all 4s;
}
#poda:focus-within > .white::before {
  transform: translate(-50%, -50%) rotate(443deg);
  transition: all 4s;
}
#poda:focus-within > .border::before {
  transform: translate(-50%, -50%) rotate(430deg);
  transition: all 4s;
}

.glow {
  overflow: hidden;
  filter: blur(30px);
  opacity: 0.4;
  max-height: 130px;
  max-width: 354px;
}
.glow:before {
  content: "";
  z-index: -2;
  text-align: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(60deg);
  position: absolute;
  width: 999px;
  height: 999px;
  background-repeat: no-repeat;
  background-position: 0 0;
  /*border color, change middle color*/
  background-image: conic-gradient(
    #000,
    #402fb5 5%,
    #000 38%,
    #000 50%,
    #cf30aa 60%,
    #000 87%
  );
  /* change speed here */
  /* animation: rotate 4s 0.3s linear infinite; */
  transition: all 2s;
}

@keyframes rotate {
  100% {
    transform: translate(-50%, -50%) rotate(450deg);
  }
}
@keyframes leftright {
  0% {
    transform: translate(0px, 0px);
    opacity: 1;
  }

  49% {
    transform: translate(250px, 0px);
    opacity: 0;
  }
  80% {
    transform: translate(-40px, 0px);
    opacity: 0;
  }

  100% {
    transform: translate(0px, 0px);
    opacity: 1;
  }
}

#filter-icon {
  position: absolute;
  top: 8px;
  right: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
  max-height: 40px;
  max-width: 38px;
  height: 100%;
  width: 100%;

  isolation: isolate;
  overflow: hidden;
  /* Border Radius */
  border-radius: 10px;
  background: linear-gradient(180deg, #161329, black, #1d1b4b);
  border: 1px solid transparent;
}
.filterBorder {
  height: 42px;
  width: 40px;
  position: absolute;
  overflow: hidden;
  top: 7px;
  right: 7px;
  border-radius: 10px;
}

.filterBorder::before {
  content: "";

  text-align: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(90deg);
  position: absolute;
  width: 600px;
  height: 600px;
  background-repeat: no-repeat;
  background-position: 0 0;
  filter: brightness(1.35);
  background-image: conic-gradient(
    rgba(0, 0, 0, 0),
    #3d3a4f,
    rgba(0, 0, 0, 0) 50%,
    rgba(0, 0, 0, 0) 50%,
    #3d3a4f,
    rgba(0, 0, 0, 0) 100%
  );
  animation: rotate 4s linear infinite;
}
#main {
  position: relative;
}
#search-icon {
  position: absolute;
  left: 20px;
  top: 15px;
}
</style>
      <div class="controls" style="flex:1">
      </div>
    </div>
  </div>
  </body>
</html>
