<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>FlowMindz - Analisar com IA</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f7f9fc;
      padding: 2rem;
    }
    h1 {
      color: #333;
    }
    label, input, textarea {
      display: block;
      width: 100%;
      margin-top: 10px;
    }
    button {
      margin-top: 20px;
      padding: 10px 20px;
      background: #1a73e8;
      color: #fff;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #1558b0;
    }
    #resultado {
      margin-top: 2rem;
      padding: 1rem;
      background: #e3f2fd;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1>🔍 Analisar Projeto com IA - FlowMindz</h1>

  <form id="formulario">
    <label>Nome do Projeto:</label>
    <input type="text" id="nome" required />

    <label>Pitch:</label>
    <textarea id="pitch" rows="4" required></textarea>

    <button type="submit">🚀 Analisar com IA</button>
  </form>

  <div id="resultado"></div>

  <script>
    document.getElementById("formulario").addEventListener("submit", async (e) => {
      e.preventDefault();
      const nome = document.getElementById("nome").value;
      const pitch = document.getElementById("pitch").value;

      const resposta = await fetch("https://flowmindz-backend.up.railway.app/avaliar_projeto", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ nome, pitch })
      });

      const resultado = await resposta.json();

      document.getElementById("resultado").innerHTML = `
        <h3>📊 Resultado da IA</h3>
        <strong>Pontuação:</strong> ${resultado.pontuacao}<br />
        <strong>Resumo:</strong> ${resultado.resumo}<br />
        <strong>Recomendação:</strong> ${resultado.recomendacao}
      `;
    });
  </script>
</body>
</html>

