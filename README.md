
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CAMPAÑA ANTI H</title>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, sans-serif;
  background: #111;
  color: white;
}

header {
  background: #171717;
  padding: 20px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 4px solid red;
  gap: 15px;
}

.logo { font-size: 25px; font-weight: 900; }
.logo span { color: red; }

.counter {
  background: #e52222;
  padding: 10px 18px;
  border-radius: 12px;
  text-align: center;
  min-width: 90px;
}

.counter strong { display: block; font-size: 27px; }
.counter small { font-size: 11px; font-weight: bold; }

.hero {
  text-align: center;
  padding: 65px 20px;
}

.hero h1 {
  font-size: clamp(40px, 8vw, 75px);
  font-weight: 900;
}

.hero h1 span { color: #ff2929; }

.subtitle {
  font-size: 19px;
  color: #ffca28;
  margin-top: 8px;
}

.description {
  max-width: 650px;
  margin: 25px auto;
  font-size: 15px;
  line-height: 1.7;
  color: #ddd;
}

h2 { margin-bottom: 15px; }

.campaign {
  background: #f7f4ed;
  color: #171717;
  padding: 50px 20px;
}

.container {
  max-width: 750px;
  margin: auto;
}

.campaign h2 {
  font-size: 32px;
  text-align: center;
}

.highlight {
  color: #e52222;
  text-align: center;
  font-weight: bold;
  margin-bottom: 25px;
}

form {
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 3px 15px #0001;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 12px;
}

textarea {
  width: 100%;
  min-height: 120px;
  resize: vertical;
  padding: 15px;
  font: inherit;
  border: 2px solid #ddd;
  border-radius: 10px;
}

textarea:focus {
  outline: 2px solid #e52222;
}

button {
  background: #e52222;
  color: white;
  border: 0;
  padding: 16px;
  width: 100%;
  margin-top: 15px;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:hover { background: #bd1111; }

.messages { margin-top: 35px; }

.message {
  background: white;
  padding: 18px;
  margin-top: 12px;
  border-radius: 10px;
  border-left: 5px solid #e52222;
  overflow-wrap: anywhere;
}

.message small {
  color: #888;
  display: block;
  margin-bottom: 7px;
}

footer {
  padding: 30px;
  text-align: center;
  color: #aaa;
}

@media(max-width: 500px) {
  header { padding: 15px; }
  .logo { font-size: 19px; }
  .hero { padding: 45px 15px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">CAMPAÑA <span>ANTI H</span></div>

  <div class="counter">
    <strong id="total">0</strong>
    <small>MENSAJES</small>
  </div>
</header>

<section class="hero">
  <h1>CAMPAÑA <span>ANTI H</span></h1>

  <p class="subtitle">
    Campaña para eliminar las h mudas
  </p>

  <p class="description">
    Esta campaña es para eliminar las h mudas
    que consideramos inútiles. Deja tu mensaje
    explicando por qué no te gustan y envíalo.
    Cada mensaje es un puntito que nos ayudará
    a conseguir que se eliminen las h mudas.
  </p>
</section>

<section class="campaign">
  <div class="container">

    <h2>¡TU OPINIÓN CUENTA!</h2>

    <p class="highlight">
      Cada mensaje suma un punto a la campaña.
    </p>

    <form id="messageForm">
      <label for="opinion">
        ¿Por qué no te gustan las h mudas?
      </label>

      <textarea
        id="opinion"
        maxlength="500"
        placeholder="Escribe aquí tu opinión..."
        required
      ></textarea>

      <button type="submit">
        ENVIAR MENSAJE ↑
      </button>
    </form>

    <div class="messages">
      <h2>LO QUE OPINA LA GENTE</h2>
      <div id="messageList"></div>
    </div>

  </div>
</section>

<footer>
  CAMPAÑA ANTI H · ¡Cada opinión cuenta!
</footer>

<script>
const form = document.getElementById("messageForm");
const opinion = document.getElementById("opinion");
const total = document.getElementById("total");
const messageList = document.getElementById("messageList");

let messages = [];

try {
  messages = JSON.parse(
    localStorage.getItem("antiH_messages") || "[]"
  );
  if (!Array.isArray(messages)) messages = [];
} catch {
  messages = [];
}

function renderMessages() {
  total.textContent = messages.length;
  messageList.replaceChildren();

  if (messages.length === 0) {
    const empty = document.createElement("p");
    empty.textContent = "Todavía no hay mensajes. ¡Sé el primero!";
    messageList.appendChild(empty);
    return;
  }

  messages.slice().reverse().forEach((msg, index) => {
    const card = document.createElement("div");
    card.className = "message";

    const label = document.createElement("small");
    label.textContent = "Mensaje #" + (messages.length - index);

    const text = document.createElement("p");
    text.textContent = msg;

    card.append(label, text);
    messageList.appendChild(card);
  });
}

form.addEventListener("submit", function(event) {
  event.preventDefault();

  const text = opinion.value.trim();

  if (!text) return;

  messages.push(text);

  try {
    localStorage.setItem(
      "antiH_messages",
      JSON.stringify(messages)
    );
  } catch {
    messages.pop();
    alert("No se pudo guardar el mensaje.");
    return;
  }

  opinion.value = "";
  renderMessages();

  alert("¡Gracias por apoyar la campaña ANTI H!");
});

renderMessages();
</script>

</body>
</html>
