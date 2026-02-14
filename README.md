<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Feliz San Valentín 💌</title>
<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(to bottom, #ffd6e0, #fff0f3);
  font-family: 'Cursive', sans-serif;
}

/* Carta */
.carta {
  position: relative;
  width: 400px;
  background: #fff0f5;
  border-radius: 20px;
  padding: 30px 20px;
  box-shadow: 0 15px 25px rgba(0,0,0,0.3);
  text-align: center;
  overflow: hidden;
  animation: cartaAparece 1s ease forwards;
}

/* Animación de aparición */
@keyframes cartaAparece {
  0% { transform: scale(0.7); opacity:0; }
  100% { transform: scale(1); opacity:1; }
}

/* Título */
.carta h1 {
  font-size: 2rem;
  color: #ff4d6d;
  margin-bottom: 5px;
}

/* Remitente */
.carta h3 {
  font-size: 1.2rem;
  color: #b3002d;
  margin-bottom: 20px;
  font-weight: normal;
}

/* Frases románticas */
.frases {
  position: relative;
  min-height: 120px;
}

.frases p {
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 0.5s, transform 0.5s;
  margin: 10px 0;
  font-size: 1rem;
  color: #ff3366;
}

/* Mostrar frase */
.frases p.show {
  opacity: 1;
  transform: translateY(0);
}

/* Corazones flotando */
.corazon {
  position: absolute;
  font-size: 1.5rem;
  animation: flotar 4s infinite;
}

.corazon:nth-child(1) { top: 10px; left: 10px; animation-delay:0s; }
.corazon:nth-child(2) { top: 20px; right: 15px; animation-delay:1s; }
.corazon:nth-child(3) { bottom: 20px; left: 50px; animation-delay:2s; }
.corazon:nth-child(4) { bottom: 10px; right: 30px; animation-delay:3s; }

@keyframes flotar {
  0% { transform: translateY(0); opacity:0; }
  25% { opacity:1; }
  75% { transform: translateY(-20px); opacity:1; }
  100% { transform: translateY(-40px); opacity:0; }
}

/* Botón para mostrar frases */
.boton {
  margin-top: 20px;
  background: #ff4d6d;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 15px;
  cursor: pointer;
  font-size: 1rem;
  box-shadow: 0 5px 10px rgba(0,0,0,0.2);
  transition: transform 0.2s;
}

.boton:hover {
  transform: scale(1.05);
}

</style>
</head>
<body>

<div class="carta">
  <div class="corazon">❤️</div>
  <div class="corazon">❤️</div>
  <div class="corazon">❤️</div>
  <div class="corazon">❤️</div>

  <h1>Feliz San Valentín 💌</h1>
  <h3>De Edwin para mi madre </h3>

  <div class="frases">
    <p>Gracias por existir ✨</p>
    <p>Eres mi persona favorita 💖</p>
    <p>Gracias por todo madre🌹</p>
    <p>Tu sonrisa ilumina mi mundo ☀️</p>
    <p>Siempre quiero estar a tu lado 💞</p>
    <p>Mi corazón late por ti 💓</p>
    <p>Mi lugar favorito es a tu lado 💕</p>
  </div>

  <button class="boton">Mostrar frases 💖</button>
</div>

<script>
// Mostrar las frases una por una al hacer click
const boton = document.querySelector('.boton');
const frases = document.querySelectorAll('.frases p');
let index = 0;

boton.addEventListener('click', () => {
  if(index < frases.length){
    frases[index].classList.add('show');
    index++;
  } else {
    // reiniciar si quieres
    frases.forEach(f => f.classList.remove('show'));
    index = 0;
  }
});
</script>

</body>
</html>
