<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bluespire</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
overflow:hidden;
background:linear-gradient(-45deg,#24f551,#d900ff,#10ebff,#eb6601,#03ff25);
background-size:500% 500%;
animation:bg 12s ease infinite;
}

@keyframes bg{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

.circle{
position:absolute;
border-radius:50%;
filter:blur(80px);
animation:float 8s ease-in-out infinite;
}

.circle:nth-child(1){
width:220px;
height:220px;
background:#e50bde;
top:10%;
left:5%;
}

.circle:nth-child(2){
width:250px;
height:250px;
background:#00f7ff;
bottom:10%;
right:10%;
animation-delay:2s;
}

.circle:nth-child(3){
width:180px;
height:180px;
background:#ffe600;
top:50%;
left:70%;
animation-delay:4s;
}

@keyframes float{
50%{
transform:translateY(-40px) scale(1.2);
}
}

.container{
position:relative;
z-index:2;
width:900px;
max-width:95%;
padding:40px;
border-radius:35px;
background:rgba(255,255,255,.08);
backdrop-filter:blur(20px);
border:1px solid rgba(255,255,255,.2);
box-shadow:0 25px 60px rgba(0,0,0,.4);
}

h1{
color:white;
font-size:42px;
text-align:center;
margin-bottom:12px;
letter-spacing:2px;
}

p{
color:#ddd;
text-align:center;
margin-bottom:40px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:25px;
}

.card{
position:relative;
padding:30px;
border-radius:25px;
overflow:hidden;
cursor:pointer;
transition:.5s;
background:rgba(255,255,255,.08);
border:1px solid rgba(255,255,255,.2);
}

.card:hover{
transform:translateY(-15px) rotate(-2deg) scale(1.05);
box-shadow:0 20px 50px rgba(0,0,0,.5);
}

.card::before{
content:"";
position:absolute;
width:180%;
height:180%;
background:linear-gradient(45deg,transparent,#ffffff55,transparent);
top:-40%;
left:-140%;
transform:rotate(30deg);
transition:.7s;
}

.card:hover::before{
left:120%;
}

.icon{
font-size:70px;
margin-bottom:20px;
display:block;
}

.snap{
color:#FFD400;
text-shadow:0 0 25px #FFD400;
}

.insta{
color:#ff2ea6;
text-shadow:0 0 25px #ff2ea6;
}

.mail{
color:#00e5ff;
text-shadow:0 0 25px #00e5ff;
}

h2{
color:white;
margin-bottom:10px;
}

.info{
color:#ddd;
font-size:15px;
margin-bottom:20px;
}

button{
width:100%;
padding:13px;
border:none;
border-radius:40px;
font-size:16px;
font-weight:600;
cursor:pointer;
transition:.4s;
color:white;
background:linear-gradient(45deg,#ff00c8,#6a00ff);
}

button:hover{
transform:scale(1.05);
letter-spacing:1px;
box-shadow:0 0 20px #ff00c8;
}

.footer{
margin-top:35px;
text-align:center;
color:#ccc;
font-size:14px;
}

.glow{
position:absolute;
width:300px;
height:300px;
background:white;
filter:blur(100px);
opacity:.08;
top:-120px;
right:-100px;
}

@media(max-width:700px){

.container{
padding:25px;
}

h1{
font-size:30px;
}

}

</style>

</head>

<body>

<div class="circle"></div>
<div class="circle"></div>
<div class="circle"></div>

<div class="container">

<div class="glow"></div>

<h1>Snappy's World</h1>

<p>Connect with Snappyyy!!!</p>

<div class="cards">

<div class="card">

<div class="icon snap">👻</div>

<h2>Open Snapchat</h2>

<div class="info">Snappy__Snapchat</div>


<a href="https://www.snapchat.com/@kartik_k0391">
  <button> Open Snapchat</button>
</a>

</div>

<div class="card">

<div class="icon insta">📸</div>

<h2>Open Instagram</h2>

<div class="info">Snappyyy_Instagram</div>

<a href="https://www.instagram.com/kartik_fx.1">
  <button> Open Instagram</button>
</a>

</div>


</div>

<script>

function openSnap(){
window.open("https://www.snapchat.com","_blank");
}

function openInsta(){
window.open("https://www.instagram.com","_blank");
}

function sendMail(){
window.location.href="mailto:your@email.com";
}

// Mouse glow effect

document.addEventListener("mousemove",(e)=>{

const glow=document.querySelector(".glow");

glow.style.left=e.clientX-150+"px";
glow.style.top=e.clientY-150+"px";

});

</script>

</body>
</html>
