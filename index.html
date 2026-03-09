<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Nida</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family: "Segoe UI", sans-serif;
}

body{
background:linear-gradient(135deg,#ff9a9e,#fad0c4);
height:100vh;
display:flex;
justify-content:center;
align-items:center;
overflow:hidden;
color:#333;
}

/* opening */

.opening{
text-align:center;
}

.opening h1{
font-size:28px;
margin-bottom:10px;
}

button{
padding:12px 26px;
border:none;
border-radius:30px;
background:#ff4d6d;
color:white;
cursor:pointer;
font-size:15px;
transition:.3s;
}

button:hover{
transform:scale(1.08);
}

/* main card */

.main{
display:none;
background:white;
padding:40px;
border-radius:20px;
box-shadow:0 10px 30px rgba(0,0,0,0.2);
text-align:center;
max-width:550px;
animation:fade 1.5s ease;
}

.name{
font-size:28px;
font-weight:600;
}

.age{
color:#ff4d6d;
margin-bottom:20px;
}

.actions{
margin-top:25px;
display:flex;
gap:10px;
flex-wrap:wrap;
justify-content:center;
}

/* chat message */

.chat{
display:none;
margin-top:25px;
animation:fade .8s ease;
}

.bubble{
background:#ff4d6d;
color:white;
padding:15px 18px;
border-radius:18px;
max-width:400px;
margin:auto;
line-height:1.6;
position:relative;
}

.bubble:after{
content:"";
position:absolute;
bottom:-8px;
left:20px;
border-left:10px solid transparent;
border-right:10px solid transparent;
border-top:10px solid #ff4d6d;
}

/* animation */

@keyframes fade{
from{opacity:0; transform:translateY(20px);}
to{opacity:1; transform:translateY(0);}
}

/* balloons */

.balloon{
position:absolute;
bottom:-100px;
font-size:28px;
animation:float 6s linear forwards;
}

@keyframes float{
0%{transform:translateY(0)}
100%{transform:translateY(-110vh)}
}

/* confetti */

canvas{
position:fixed;
top:0;
left:0;
pointer-events:none;
}

</style>
</head>

<body>

<canvas id="confetti"></canvas>

<!-- opening -->

<div class="opening" id="start">

<h1>Hey Nida 👋</h1>
<p>Ada pesan kecil untukmu</p>
<br>

<button onclick="openPage()">Buka Pesan</button>

</div>

<!-- main -->

<div class="main" id="main">

<div class="name">Happy Birthday</div>
<h2>Nida Nur Hafidah</h2>

<div class="age">22 years old today 🎂</div>

<div class="actions">

<button onclick="showChat(1)">Baca Pesan</button>
<button onclick="showChat(2)">Make a Wish</button>
<button onclick="celebrate()">Celebrate 🎉</button>

</div>

<!-- message 1 -->

<div class="chat" id="c1">
<div class="bubble">
Happy birthday ya, Teh Nida 🎂  
Hari ini kamu resmi 22 tahun.

Semoga di umur yang baru ini,
banyak hal baik datang ke hidup kamu.
Lebih banyak tawa, lebih banyak cerita seru,
dan semoga apa pun yang kamu usahakan
pelan-pelan bisa tercapai.

Semoga hari ini jadi hari yang spesial buat kamu ✨
</div>
</div>

<!-- message 2 -->

<div class="chat" id="c2">
<div class="bubble">
Di umur yang ke-22 ini,
Semoga hidup Teh Nida ke depannya
dipenuhi banyak hal-hal baik,
hal kecil yang bikin senyum
dan hari-hari yang terasa lebih ringan.

Semoga juga semua yang lagi Teh Nida perjuangin
pelan-pelan nemuin jalannya.
Nggak harus buru-buru,
yang penting tetap jalan ✨ 🌙
</div>
</div>

</div>

<!-- music -->

<audio id="music" loop>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_5b2c9b5c09.mp3?filename=happy-birthday-to-you-piano-version-13976.mp3">
</audio>

<script>

/* open page */

function openPage(){

document.getElementById("start").style.display="none"
document.getElementById("main").style.display="block"

document.getElementById("music").play()

}

/* show message */

function showChat(n){

document.querySelectorAll(".chat").forEach(c=>c.style.display="none")

document.getElementById("c"+n).style.display="block"

}

/* balloons */

function balloons(){

for(let i=0;i<15;i++){

let b=document.createElement("div")
b.className="balloon"
b.style.left=Math.random()*100+"vw"
b.innerHTML="🎈"

document.body.appendChild(b)

setTimeout(()=>b.remove(),6000)

}

}

/* confetti */

let canvas=document.getElementById("confetti")
let ctx=canvas.getContext("2d")

canvas.width=window.innerWidth
canvas.height=window.innerHeight

let pieces=[]

function celebrate(){

balloons()

for(let i=0;i<120;i++){

pieces.push({
x:Math.random()*canvas.width,
y:-10,
size:Math.random()*6+3,
speed:Math.random()*3+1
})

}

}

function update(){

ctx.clearRect(0,0,canvas.width,canvas.height)

pieces.forEach((p,i)=>{

p.y+=p.speed

ctx.fillStyle="hsl("+Math.random()*360+",100%,60%)"
ctx.fillRect(p.x,p.y,p.size,p.size)

if(p.y>canvas.height){
pieces.splice(i,1)
}

})

requestAnimationFrame(update)

}

update()

</script>

</body>
</html>