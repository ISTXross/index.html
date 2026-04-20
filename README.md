<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ross | Developer</title>

  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Fira+Code&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      background: #020617;
      color: #00ffcc;
      font-family: 'Fira Code', monospace;
      overflow-x: hidden;
    }

    /* Fundo animado */
    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
    }

    header {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    h1 {
      font-size: 50px;
      font-family: 'Orbitron', sans-serif;
    }

    .typing {
      border-right: 2px solid #00ffcc;
      white-space: nowrap;
      overflow: hidden;
      width: 0;
      animation: typing 4s steps(40, end) forwards, blink 1s infinite;
    }

    @keyframes typing {
      to { width: 100%; }
    }

    @keyframes blink {
      50% { border-color: transparent; }
    }

    section {
      padding: 80px 20px;
      max-width: 1000px;
      margin: auto;
    }

    h2 {
      border-bottom: 1px solid #00ffcc;
      padding-bottom: 10px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: rgba(0,255,204,0.05);
      border: 1px solid #00ffcc;
      padding: 20px;
      border-radius: 10px;
      transition: 0.3s;
    }

    .card:hover {
      transform: scale(1.05);
      background: rgba(0,255,204,0.1);
    }

    footer {
      text-align: center;
      padding: 30px;
      color: #00ffcc;
    }
  </style>
</head>

<body>

<canvas id="matrix"></canvas>

<header>
  <div>
    <h1>Ross 👨‍💻</h1>
    <p class="typing">Aspiring developer focused on learning and building...</p>
  </div>
</header>

<section>
  <h2>🧠 Sobre mim</h2>
  <p>
    Desenvolvedor iniciante em constante evolução, focado em aprender na prática e construir projetos reais.
  </p>
</section>

<section>
  <h2>🚀 Objetivos</h2>
  <div class="cards">
    <div class="card">Aprender programação</div>
    <div class="card">Criar projetos práticos</div>
    <div class="card">Evoluir com consistência</div>
  </div>
</section>

<section>
  <h2>📚 Estudos</h2>
  <div class="cards">
    <div class="card">Lógica de programação</div>
    <div class="card">Git & GitHub</div>
  </div>
</section>

<section>
  <h2>💻 Projetos</h2>
  <div class="cards">
    <div class="card">
      <h3>First Project</h3>
      <p>Projeto inicial publicado no GitHub.</p>
    </div>
  </div>
</section>

<footer>
  © 2026 Ross ⚡
</footer>

<script>
  // Efeito Matrix
  const canvas = document.getElementById("matrix");
  const ctx = canvas.getContext("2d");

  canvas.height = window.innerHeight;
  canvas.width = window.innerWidth;

  const letters = "01";
  const fontSize = 14;
  const columns = canvas.width / fontSize;

  const drops = [];
  for (let i = 0; i < columns; i++) {
    drops[i] = 1;
  }

  function draw() {
    ctx.fillStyle = "rgba(2, 6, 23, 0.1)";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = "#00ffcc";
    ctx.font = fontSize + "px monospace";

    for (let i = 0; i < drops.length; i++) {
      const text = letters[Math.floor(Math.random() * letters.length)];
      ctx.fillText(text, i * fontSize, drops[i] * fontSize);

      if (drops[i] * fontSize > canvas.height && Math.random() > 0.95) {
        drops[i] = 0;
      }

      drops[i]++;
    }
  }

  setInterval(draw, 33);
</script>

</body>
</html>
