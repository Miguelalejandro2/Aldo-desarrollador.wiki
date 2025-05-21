
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Aldo Desarrollador</title>
<style>
  body, html {
    margin: 0; padding: 0; height: 100%;
    font-family: Arial, sans-serif;
    background: url('escudo-bebegrano.png') no-repeat center center fixed;
    background-size: cover;
    color: white;
  }
  #mensaje-fijo {
    position: fixed;
    bottom: 20px;
    left: 10px;
    font-size: 14px;
    opacity: 0.7;
    letter-spacing: 3px;
    user-select: none;
    z-index: 1000;
  }
  #chat {
    position: fixed;
    bottom: 60px;
    right: 20px;
    width: 320px;
    height: 400px;
    background-color: rgba(0,0,0,0.8);
    border-radius: 10px;
    display: flex;
    flex-direction: column;
    padding: 10px;
  }
  #chat-mensajes {
    flex: 1;
    overflow-y: auto;
    padding: 5px;
    border: 1px solid #555;
    margin-bottom: 10px;
    background: #222;
    border-radius: 5px;
  }
  #input-chat {
    display: flex;
  }
  #input-chat input {
    flex: 1;
    padding: 8px;
    border-radius: 5px 0 0 5px;
    border: none;
    font-size: 16px;
  }
  #input-chat button {
    padding: 8px 15px;
    background: #1e90ff;
    color: white;
    border: none;
    border-radius: 0 5px 5px 0;
    cursor: pointer;
  }
  #input-chat button:hover {
    background: #0d6efd;
  }
</style>
</head>
<body>

<div id="mensaje-fijo">Mari, te amo por siempre, yo Aldo</div>

<div id="chat">
  <div id="chat-mensajes"></div>
  <div id="input-chat">
    <input type="text" id="mensaje" placeholder="Escribí aquí..." autofocus />
    <button onclick="enviarMensaje()">Enviar</button>
  </div>
</div>

<script>
  const mensajes = document.getElementById('chat-mensajes');
  const input = document.getElementById('mensaje');

  function agregarMensaje(texto, esUsuario) {
    const div = document.createElement('div');
    div.textContent = texto;
    div.style.margin = '5px 0';
    div.style.padding = '6px';
    div.style.borderRadius = '5px';
    div.style.maxWidth = '80%';
    if(esUsuario) {
      div.style.background = '#1e90ff';
      div.style.color = 'white';
      div.style.marginLeft = 'auto';
    } else {
      div.style.background = '#444';
      div.style.color = 'white';
      div.style.marginRight = 'auto';
    }
    mensajes.appendChild(div);
    mensajes.scrollTop = mensajes.scrollHeight;
  }

  // Preguntas simples para guiar la conversación
  const preguntas = [
    "Hola Aldo, ¿qué tipo de app querés crear?",
    "¿Querés que la app genere código automáticamente?",
    "¿Te gustaría que tenga un botón para exportar APK?",
    "¿Querés que la app tenga un chat interactivo para ayudarte?",
    "¿Quieres agregar alguna función especial?"
  ];

  let indicePregunta = 0;

  function enviarMensaje() {
    const texto = input.value.trim();
    if(!texto) return;
    agregarMensaje(texto, true);
    input.value = '';
    setTimeout(() => {
      if(indicePregunta < preguntas.length) {
        agregarMensaje(preguntas[indicePregunta], false);
        indicePregunta++;
      } else {
        agregarMensaje("Gracias por contarme, Aldo. ¡Seguiremos mejorando!", false);
      }
    }, 1000);
  }

  // Mensaje inicial
  agregarMensaje("Hola Aldo, soy tu asistente Aldo Desarrollador. ¿En qué te puedo ayudar hoy?", false);
</script>

</body>
</html>