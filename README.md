# ALS-digital
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title> adarsh Gaming studio</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Orbitron', sans-serif;
}

body{
color:cyan;
background:linear-gradient(45deg,#000000,#0a0a2a,#000000);
background-size:400% 400%;
animation:bgMove 10s infinite alternate;
overflow-x:hidden;
}

@keyframes bgMove{
0%{background-position:0% 50%;}
100%{background-position:100% 50%;}
}

/* Navbar */
nav{
display:flex;
justify-content:space-between;
padding:20px 50px;
background:#000;
box-shadow:0 0 20px cyan;
}

nav h1{
color:cyan;
text-shadow:0 0 20px cyan;
}

nav ul{
display:flex;
gap:25px;
list-style:none;
}

nav ul li{
cursor:pointer;
transition:0.3s;
}

nav ul li:hover{
color:magenta;
text-shadow:0 0 15px magenta;
}

/* Hero */
.hero{
height:90vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

.hero h2{
font-size:50px;
color:cyan;
text-shadow:0 0 30px cyan;
animation:glow 2s infinite alternate;
}

@keyframes glow{
from{text-shadow:0 0 10px cyan;}
to{text-shadow:0 0 40px magenta;}
}

.btn{
margin-top:25px;
padding:12px 30px;
border:2px solid cyan;
background:transparent;
color:cyan;
cursor:pointer;
transition:0.4s;
}

.btn:hover{
background:cyan;
color:black;
box-shadow:0 0 25px cyan;
}

/* Sections */
section{
padding:60px 20px;
text-align:center;
}

h2{
color:magenta;
text-shadow:0 0 20px magenta;
margin-bottom:30px;
}

/* Cards */
.card-container{
display:flex;
justify-content:center;
gap:30px;
flex-wrap:wrap;
}

.card{
background:#111;
padding:25px;
width:260px;
border-radius:15px;
box-shadow:0 0 20px cyan;
transition:0.4s;
}

.card:hover{
transform:scale(1.05);
box-shadow:0 0 35px magenta;
}

/* Score Chart */
.score-box{
width:80%;
margin:auto;
max-width:600px;
}

.score{
margin:20px 0;
text-align:left;
}

.bar{
background:#222;
border-radius:20px;
overflow:hidden;
box-shadow:0 0 10px cyan;
}

.progress{
background:linear-gradient(90deg,cyan,magenta);
padding:10px;
color:black;
font-weight:bold;
text-align:right;
animation:load 2s ease-in-out;
}

@keyframes load{from{width:0;}
}

/* Social */
.social a{
display:inline-block;
margin:10px;
padding:10px 20px;
border:1px solid cyan;
color:cyan;
text-decoration:none;
transition:0.3s;
}

.social a:hover{
background:cyan;
color:black;
box-shadow:0 0 20px cyan;
}

/* Footer */

footer{
padding:20px;
background:black;
box-shadow:0 0 15px cyan;
}

@media(max-width:768px){
nav{
flex-direction:column;
align-items:center;
gap:15px;
}
.hero h2{
font-size:30px;
}
}
</style>
</head>

<body>

<nav>
<h1>Cyber Neno</h1>
<ul>
<li>Home</li>
<li>Games</li>
<li>Live</li>
<li>Contact</li>
</ul>
</nav>

<section class="hero">
<div>
<h2>Welcome to adarsh gameing studio ⚡</h2>
<p>| Pro Gamer | Streamer |Teach_Gamer_x |</p>
<button class="btn" onclick="subscribe()">Subscribe</button>
</div>
</section>

<section>
<h2>Featured Games</h2>
<div class="card-container">
<div class="card">
<h3>BGMI</h3>
<p>Competitive gameplay.</p>
</div>
<div class="card">
<h3>Free Fire</h3>
<p>Fast battle royale action.</p>
</div>
<div class="card">
<h3>Valorant</h3>
<p>Cyber tactical shooter.</p>
</div>
</div>
</section>

<section>
<h2>Game Score Chart</h2>
<div class="score-box">

<div class="score">
<span>Free Fire</span>
<div class="bar"><div class="progress" style="width:91%">91%</div></div>
</div>

<div class="score">
<span>BGMI</span>
<div class="bar"><div class="progress" style="width:86%">86%</div></div>
</div>

<div class="score">
<span>Valorant</span>
<div class="bar"><div class="progress" style="width:75%">75%</div></div>
</div>

</div>
</section>

<section>
<h2>adarsh gameing studio</h2>
<iframe width="500" height="250" 
src="https://www.youtube.com/embed/live_stream?channel=YOUR_CHANNEL_ID"
frameborder="0" allowfullscreen>
</iframe>
</section>

<section>
<h2>Follow for more</h2>
<div class="social">
<a href="#">TEACH-GAMER_X</a>
<a href="#">adarsh_thakur_x4</a>
<a href="#">Discord</a>
</div>
</section>

<footer>
© 2026 Cyber Neno Gaming | All Rights Reserved
</footer>

<script>
function subscribe(){
alert("🔥 WELCOME TO ADARSH  Gameing studio!");
}
</script>

</body>
</html>
