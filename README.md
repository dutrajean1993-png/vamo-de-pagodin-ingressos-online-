
<!DOCTYPE html>

<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Vamo de Pagodin - Evento Oficial</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{

font-family:Arial, Helvetica, sans-serif;

background:
linear-gradient(rgba(0,0,0,0.85),rgba(0,0,0,0.95)),
url("https://images.unsplash.com/photo-1514525253161-7a46d19cd819");

background-size:cover;
background-position:center;

color:white;
text-align:center;

}

/* LOGO EVENTO */

.logo-evento{

margin-top:70px;

}

.logo-evento img{

width:520px;
max-width:90%;

filter:drop-shadow(0 0 25px rgba(255,255,255,0.35));

}

/* CARD EVENTO */

.card{

width:420px;
max-width:92%;

margin:60px auto;

padding:40px;

border-radius:16px;

background:linear-gradient(145deg,#111,#000);

box-shadow:
0 0 40px #ff00ff,
0 0 40px #00ffff inset;

transition:0.4s;

}

.card:hover{

transform:scale(1.05);

}

.info{

font-size:22px;
margin:15px 0;

}

/* BOTÃO */

.botao{

display:inline-block;

margin-top:25px;

padding:18px 45px;

font-size:22px;

background:linear-gradient(45deg,#ff00ff,#00ffff);

border-radius:10px;

text-decoration:none;

color:white;

box-shadow:
0 0 15px #ff00ff,
0 0 30px #00ffff;

transition:0.3s;

}

.botao:hover{

transform:scale(1.1);

}

/* CONTADOR */

#contador{

font-size:26px;

margin-top:20px;

color:#00ffff;

}

/* ORGANIZADORES */

.organizadores{

margin-top:80px;

padding:40px;

background:#000000cc;

}

.organizadores h2{

margin-bottom:30px;

font-size:28px;

}

.logos{

display:flex;

justify-content:center;

gap:60px;

flex-wrap:wrap;

}

.logos img{

height:90px;

opacity:0.9;

}

/* FOOTER */

footer{

margin-top:20px;

padding:20px;

opacity:0.6;

font-size:14px;

}

</style>

</head>

<body>

<!-- LOGO EVENTO -->

<div class="logo-evento">

<img src="https://i.imgur.com/7kq9K5Q.png" alt="Vamo de Pagodin">

</div>

<!-- CARD EVENTO -->

<div class="card">

<div class="info">
📅 11 de Abril de 2026
</div>

<div class="info">
📍 BOT BAR
</div>

<div class="info">
🎧 Pagode + DJs
</div>

<div class="info">
💰 Ingressos R$30
</div>

<div id="contador"></div>

<a class="botao" href="https://wa.me/message/BX3HOJQLSLZCN1" target="_blank">
COMPRAR INGRESSO
</a>

</div>

<!-- ORGANIZADORES -->

<div class="organizadores">

<h2>Realização</h2>

<div class="logos">

<img src="https://i.imgur.com/4P3b3xT.png" alt="Diário Caxiense">

<img src="https://i.imgur.com/B7WJq1V.png" alt="BOT BAR">

</div>

</div>

<footer>

Evento oficial • Vamo de Pagodin • Caxias do Sul

</footer>

<script>

/* CONTADOR REGRESSIVO */

var dataEvento = new Date("Apr 11, 2026 22:00:00").getTime();

var x = setInterval(function(){

var agora = new Date().getTime();

var distancia = dataEvento - agora;

var dias = Math.floor(distancia / (1000 * 60 * 60 * 24));

var horas = Math.floor((distancia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));

var minutos = Math.floor((distancia % (1000 * 60 * 60)) / (1000 * 60));

document.getElementById("contador").innerHTML =
"⏳ Faltam " + dias + " dias " + horas + "h " + minutos + "m";

},1000);

</script>

</body>
</html>
