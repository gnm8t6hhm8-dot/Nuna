<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Nuna 💗</title>  
  
<style>  
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial;}  
  
body{  
background: linear-gradient(135deg,#ffb6c1,#ff69b4);  
overflow:hidden;  
color:white;  
}  
  
/* Pages */  
.page{  
position:absolute;  
width:100%;  
height:100%;  
display:none;  
justify-content:center;  
align-items:center;  
flex-direction:column;  
text-align:center;  
padding:20px;  
}  
  
.page.active{  
display:flex;  
animation: fade 1s ease;  
}  
  
@keyframes fade{  
from{opacity:0}  
to{opacity:1}  
}  
  
/* Button */  
button{  
padding:20px 40px;  
font-size:22px;  
border:none;  
border-radius:50px;  
background:white;  
color:#ff1493;  
cursor:pointer;  
box-shadow:0 10px 20px rgba(0,0,0,0.2);  
transition:0.3s;  
}  
  
button:hover{  
transform:scale(1.1);  
}  
  
/* Hearts */  
.heart{  
position:absolute;  
color:white;  
animation: float 6s linear infinite;  
opacity:0.7;  
}  
  
@keyframes float{  
0%{transform:translateY(100vh) scale(0.5);}  
100%{transform:translateY(-10vh) scale(1.2);}  
}  
  
/* Text */  
p{  
font-size:22px;  
max-width:80%;  
line-height:1.6;  
}  
  
img{  
width:250px;  
border-radius:20px;  
margin-top:20px;  
box-shadow:0 10px 20px rgba(0,0,0,0.3);  
}  
  
</style>  
</head>  
  
<body>  
  
<!-- Page 1 -->  
<div class="page active" id="p1">  
<h1>💗 Welcome Nuna 💗</h1>  
<button onclick="nextPage()">Click Here ❤️</button>  
</div>  
  
<!-- Page 2 -->  
<div class="page" id="p2">  
<p>  
Nuna sorry enu asaret maaek ho lywamen bs ente btaarfine enu ana bheb elaab cs...  
</p>  
<button onclick="nextPage()">Next 💗</button>  
</div>  
  
<!-- Page 3 -->  
<div class="page" id="p3">  
<p>  
bhebek ana ktir w lezm ente taarfe hal shi li anu ana aktr hadan bytkhata bser3a...  
</p>  
<button onclick="nextPage()">Next 💕</button>  
</div>  
  
<!-- Page 4 -->  
<div class="page" id="p4">  
<h2>Sorryyyyy Habibii ❤️❤️</h2>  
<p>I love you so much, Nuna 💗</p>  
  
<!-- صورة (اختياري ضع رابطها هنا) -->  
<img src="https://via.placeholder.com/250" alt="image">  
</div>  
  
<script>  
  
let current = 1;  
  
function nextPage(){  
document.getElementById("p"+current).classList.remove("active");  
current++;  
if(current>4) current=4;  
document.getElementById("p"+current).classList.add("active");  
}  
  
// floating hearts  
function createHeart(){  
const heart=document.createElement("div");  
heart.classList.add("heart");  
heart.innerHTML="💗";  
heart.style.left=Math.random()*100+"vw";  
heart.style.fontSize=Math.random()*20+10+"px";  
heart.style.animationDuration=Math.random()*3+3+"s";  
document.body.appendChild(heart);  
  
setTimeout(()=>{heart.remove()},6000);  
}  
  
setInterval(createHeart,300);  
  
</script>  
  
</body>  
</html>  
