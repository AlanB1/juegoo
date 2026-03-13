<!DOCTYPE html>
<html>
<head>
<title>Misión Pensamiento Computacional</title>
<style>
body{
font-family: Arial;
text-align:center;
background:#1e1e2f;
color:white;
}

button{
padding:10px 20px;
margin:10px;
font-size:16px;
border:none;
border-radius:10px;
cursor:pointer;
}

.correcto{background:green;color:white;}
.incorrecto{background:red;color:white;}

.caja{
background:#2e2e4f;
padding:20px;
margin:20px auto;
width:400px;
border-radius:15px;
}

.hidden{display:none;}
</style>
</head>

<body>

<h1>🤖 Misión Pensamiento Computacional</h1>

<div id="nivel1" class="caja">
<h2>Nivel 1: Ordena el algoritmo</h2>
<p>¿Cuál es el orden correcto para hacer un sándwich?</p>

<button onclick="correcto(1)">Pan → Jamón → Queso → Cerrar</button>
<button onclick="incorrecto()">Jamón → Pan → Queso → Cerrar</button>
<button onclick="incorrecto()">Queso → Jamón → Pan</button>

<p id="msg1"></p>
</div>

<div id="nivel2" class="caja hidden">
<h2>Nivel 2: Reconoce el patrón</h2>
<p>🔵 🔴 🔵 🔴 🔵 ❓</p>

<button onclick="correcto(2)">🔴</button>
<button onclick="incorrecto()">🟢</button>
<button onclick="incorrecto()">🔵</button>

<p id="msg2"></p>
</div>

<div id="nivel3" class="caja hidden">
<h2>Nivel 3: Abstracción</h2>
<p>¿Qué elementos son importantes para llegar a la meta?</p>

<button onclick="correcto(3)">Camino - Río - Meta</button>
<button onclick="incorrecto()">Árbol - Nubes - Piedra</button>
<button onclick="incorrecto()">Nubes - Árbol</button>

<p id="msg3"></p>
</div>

<div id="nivel4" class="caja hidden">
<h2>Nivel 4: Algoritmo</h2>
<p>¿Cuál algoritmo lleva al robot a la meta?</p>

<button onclick="ganar()">⬆ ⬆ ➡ ⬆ ⬆</button>
<button onclick="incorrecto()">➡ ⬆ ⬆ ⬅</button>
<button onclick="incorrecto()">⬆ ➡ ➡ ⬇</button>

<p id="msg4"></p>
</div>

<div id="final" class="caja hidden">
<h2>🎉 ¡Ganaste!</h2>
<p>Has completado la misión del pensamiento computacional.</p>
</div>

<script>

function correcto(n){
document.getElementById("msg"+n).innerHTML="✅ Correcto";

setTimeout(function(){
document.getElementById("nivel"+n).classList.add("hidden");
document.getElementById("nivel"+(n+1)).classList.remove("hidden");
},1000);
}

function incorrecto(){
alert("❌ Intenta de nuevo");
}

function ganar(){
document.getElementById("nivel4").classList.add("hidden");
document.getElementById("final").classList.remove("hidden");
}

</script>

</body>
</html>
