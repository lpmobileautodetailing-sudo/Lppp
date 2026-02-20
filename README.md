# Lppp<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>LP Mobile Auto Detailing</title>

<style>
body{
margin:0;
font-family:Helvetica,Arial,sans-serif;
background:#0a0a0a;
color:white;
}

header{
text-align:center;
padding:60px 20px;
background:black;
border-bottom:1px solid #222;
}

.logo{
width:220px;
margin-bottom:20px;
}

h1{
font-size:44px;
margin:0;
letter-spacing:1px;
}

.subtitle{
opacity:.7;
margin-top:10px;
}

.section{
max-width:1150px;
margin:auto;
padding:70px 20px;
}

.packages{
display:flex;
flex-wrap:wrap;
gap:35px;
justify-content:center;
}

.card{
background:#141414;
border:1px solid #2a2a2a;
padding:40px;
width:320px;
border-radius:16px;
text-align:center;
transition:.35s;
}

.card:hover{
transform:translateY(-8px);
border-color:#d4af37;
}

.price{
font-size:44px;
margin:22px 0;
color:#d4af37;
font-weight:bold;
}

button{
background:#d4af37;
border:none;
padding:16px 26px;
font-size:17px;
border-radius:10px;
cursor:pointer;
}

button:hover{opacity:.85;}

.booking{
background:#141414;
padding:45px;
border-radius:16px;
max-width:560px;
margin:auto;
border:1px solid #2a2a2a;
}

input,select{
width:100%;
padding:16px;
margin:12px 0;
border-radius:10px;
border:1px solid #444;
background:#0e0e0e;
color:white;
font-size:15px;
}

.note{
opacity:.65;
font-size:14px;
margin-top:18px;
}

footer{
text-align:center;
padding:45px;
border-top:1px solid #222;
margin-top:60px;
}
</style>
</head>

<body>

<header>

<!-- TU LOGO HD -->
<img src="lp-logo.png" class="logo">

<h1>LP Mobile Auto Detailing</h1>
<div class="subtitle">Luxury Mobile Detailing — We Come To You</div>

</header>


<div class="section">

<h2 style="text-align:center;font-size:34px;">Luxury Packages</h2>

<div class="packages">

<div class="card">
<h3>Exterior Detail</h3>
<div class="price">$60</div>
Foam wash<br>
Wheel deep clean<br>
Hand dry<br><br>
<button onclick="go()">Reserve</button>
</div>

<div class="card">
<h3>Premium Detail</h3>
