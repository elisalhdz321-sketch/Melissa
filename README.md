<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Melissa 💖</title>

<style>
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #8b0000; /* rojo fijo SIEMPRE */
  font-family: Arial, sans-serif;
  color: white;
}

/* capa extra por si iPhone falla */
#fondo {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #8b0000, #ff1a1a);
  z-index: -1;
}

/* contador */
#contador {
  font-size: 90px;
  margin-top: 200px;
  text-align: center;
}

/* contenido oculto */
#contenido {
  display: none;
}

/* nombre grande */
#nombre {
  position: absolute;
  top: 40%;
  width: 100%;
  text-align: center;
  font-size: 65px;
  font-weight: bold;
  color: white;
  text-shadow: 0 0 20px black; /* hace que SI se vea */
}

/* palabras */
.palabra {
  position: absolute;
  font-size: 26px;
  animation: flotar 10s linear infinite;
}

@keyframes flotar {
  0% { transform: translateY(100vh); opacity: 0; }
  50% { opacity: 1; }
  100% { transform: translateY(-10vh); opacity: 0; }
}

/* globos */
.globo {
  position: absolute;
  width: 85px;
  height: 105px;
  border-radius: 50%;
  cursor: pointer;
  animation: subir 8s linear infinite;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  text-align: center;
  padding: 10px;
}

@keyframes subir {
  0% { transform: translateY(100vh); }
  100% { transform: translateY(-20vh); }
}

/* corazones */
.corazon {
  position: absolute;
  font-size: 22px;
  animation: explotar 1s ease-out forwards;
}

@keyframes explotar {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(2) translateY(-50px); opacity: 0; }
}
</style>
</head>

<body>

<div id="fondo"></div>

<div id="contador">3</div>

<div id="contenido">
  <div id="nombre">
    Melissa 💖 Melissa 💖 Melissa 💖
  </div>
</div>

<script>
let tiempo = 3;
let contador = document.getElementById("contador");
let contenido = document.getElementById("contenido");

let intervalo = setInterval(() => {
  tiempo--;
  contador.innerHTML = tiempo;

  if (tiempo === 0) {
    clearInterval(intervalo);
    contador.style.display = "none";
    contenido.style.display = "block";

    crearPalabras();
    crearGlobos();
  }
}, 1000);

const palabras = [
  "Te extraño 💔",
  "Eres hermosa 😍",
  "Me gustas 💘",
  "Cómo me gustas mujer 😏",
  "Eres perfecta ✨"
];

function crearPalabras() {
  setInterval(() => {
    let p = document.createElement("div");
    p.className = "palabra";
    p.innerHTML = palabras[Math.floor(Math.random() * palabras.length)];
    p.style.left = Math.random() * window.innerWidth + "px";

    document.body.appendChild(p);

    setTimeout(() => p.remove(), 10000);
  }, 700);
}

function crearGlobos() {
  setInterval(() => {
    let globo = document.createElement("div");
    globo.className = "globo";

    let colores = ["#ff4d6d", "#ffcc00", "#00ccff", "#66ff66"];
    globo.style.background = colores[Math.floor(Math.random() * colores.length)];
    globo.style.left = Math.random() * window.innerWidth + "px";

    let textos = [
      "Me gustas 💖",
      "Eres hermosa 😍",
      "Te quiero 💘",
      "Melissa 💕"
    ];

    globo.innerHTML = textos[Math.floor(Math.random() * textos.length)];

    globo.onclick = () => {
      for (let i = 0; i < 12; i++) {
        let corazon = document.createElement("div");
        corazon.className = "corazon";
        corazon.innerHTML = "❤️";
        corazon.style.left = globo.offsetLeft + "px";
        corazon.style.top = globo.offsetTop + "px";
        document.body.appendChild(corazon);

        setTimeout(() => corazon.remove(), 1000);
      }
      globo.remove();
    };

    document.body.appendChild(globo);

    setTimeout(() => globo.remove(), 8000);
  }, 900);
}
</script>

</body>
</html>
