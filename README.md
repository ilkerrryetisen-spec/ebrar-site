<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ebrar için özel sürpriz 💛</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
/* GENEL TASARIM */
body {
    margin: 0;
    padding: 0;
    height: 100vh;
    background: url("A65E0ACE-71A4-4DBA-8DB9-4C7A29A74F00.jpeg") no-repeat center center/cover;
    backdrop-filter: brightness(0.55);
    font-family: 'Poppins', sans-serif;
    overflow: hidden;
}

/* ALTIN PARÇACIKLAR ARKA PLAN */
#particles {
    position: fixed;
    width: 100%;
    height: 100%;
    z-index: 1;
    pointer-events: none;
}

.top-text {
    position: absolute;
    top: 20px;
    width: 100%;
    text-align: center;
    font-size: 26px;
    color: #fff2f8;
    font-family: 'Great Vibes', cursive;
    text-shadow: 0 0 25px #ffb6d6;
    z-index: 5;
    opacity: 0;
    animation: fadeIn 2s forwards;
}

.container {
    background: rgba(0,0,0,0.45);
    padding: 35px;
    border-radius: 20px;
    color: white;
    z-index: 5;
    text-align: center;
    position: relative;
    top: 50px;
    animation: fadeUp 2s forwards;
    opacity: 0;
}

@keyframes fadeUp {
    from { transform: translateY(60px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
}

h1 {
    font-size: 32px;
    margin-bottom: 25px;
}

/* BUTONLAR */
.btn {
    font-size: 22px;
    padding: 12px 28px;
    margin: 10px;
    border: none;
    border-radius: 14px;
    cursor: pointer;
    transition: 0.3s;
}

#yesBtn {
    background-color: #00e676;
    color: white;
    box-shadow: 0 0 15px #00e676;
}

#noBtn {
    background-color: #ff1744;
    color: white;
}

/* HAYIR KAÇAN BUTON */
#noBtn:hover {
    position: absolute;
    left: calc(20% + 30px - 100px + 200px * (Math.random() - 0.5));
    top: calc(30% + 30px - 100px + 200px * (Math.random() - 0.5));
}

/* KALP YAĞMURU */
.heart {
    position: fixed;
    bottom: -20px;
    font-size: 28px;
    animation: floatUp 4s linear infinite;
    color: #ffbfd6;
    opacity: 0.85;
    z-index: 3;
}

@keyframes floatUp {
    0% { transform: translateY(0) scale(1); opacity: 1; }
    100% { transform: translateY(-120vh) scale(1.6); opacity: 0; }
}

/* EBRAR KALP ANİMASYONU */
#bigHeart {
    display: none;
    position: fixed;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 120px;
    color: #ff80ab;
    text-shadow: 0 0 40px #ff4081;
    animation: pulse 2s infinite;
    z-index: 10;
}

@keyframes pulse {
    0% { transform: translate(-50%, -50%) scale(1); }
    50% { transform: translate(-50%, -50%) scale(1.25); }
    100% { transform: translate(-50%, -50%) scale(1); }
}

/* HARF HARF "SENİ SEVİYORUM EBRAR" */
#typeText {
    display: none;
    margin-top: 40px;
    font-size: 34px;
    color: #ffebf3;
    font-family: 'Great Vibes', cursive;
    text-shadow: 0 0 20px #ff9abd;
}

/* SON MESAJ */
#finalMessage {
    display: none;
    font-size: 26px;
    margin-top: 35px;
    color: #fff0f8;
    text-shadow: 0 0 20px #ff94c2;
}
</style>

</head>
<body>

<audio autoplay loop>
    <source src="Ahmet-Kaya-Siire-Gazele.mp3" type="audio/mpeg">
</audio>

<canvas id="particles"></canvas>

<div class="top-text">Bu site senin için hazırlandı Ebrar 💛</div>

<div class="container">
    <h1>Ebrar, benimle sevgili olur musun? 💛</h1>
    <button id="yesBtn" class="btn" onclick="yes()">Evet</button>
    <button id="noBtn" class="btn">Hayır</button>
    <p id="answer" style="font-size:22px; margin-top:20px;"></p>
</div>

<div id="bigHeart">💛</div>
<div id="typeText"></div>
<div id="finalMessage">Bu kalp hep seninle olacak Ebrar 💛</div>

<script>
/* ALTIN PARÇACIKLAR */
const canvas = document.getElementById("particles");
const ctx = canvas.getContext("2d");
canvas.width = innerWidth;
canvas.height = innerHeight;

let particles = [];
for (let i = 0; i < 80; i++) {
    particles.push({
        x: Math.random()*canvas.width,
        y: Math.random()*canvas.height,
        r: Math.random()*3,
        dx: Math.random()*1,
        dy: Math.random()*1
    });
}

function animateParticles(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particles.forEach(p=>{
        ctx.beginPath();
        ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
        ctx.fillStyle="rgba(255,215,180,0.7)";
        ctx.fill();

        p.x += p.dx;
        p.y += p.dy;

        if(p.x>canvas.width) p.x=0;
        if(p.y>canvas.height) p.y=0;
    });
    requestAnimationFrame(animateParticles);
}
animateParticles();


/* EVEET FONKSİYONU */
function yes(){
    document.getElementById("answer").innerHTML = "Ebrar, çok mutluyum! 💛✨";

    for(let i=0;i<40;i++) createHeart();

    document.getElementById("bigHeart").style.display = "block";

    setTimeout(()=>{
        typeWriter("Seni seviyorum Ebrar 💛", "typeText");
    }, 1500);

    setTimeout(()=>{
        document.getElementById("finalMessage").style.display = "block";
    }, 4000);
}

/* HARF HARF YAZI */
function typeWriter(text, elementId){
    let i = 0;
    let speed = 100;
    let el = document.getElementById(elementId);
    el.style.display = "block";

    function type(){
        if(i < text.length){
            el.innerHTML += text.charAt(i);
            i++;
            setTimeout(type, speed);
        }
    }
    type();
}

/* KALP YAĞMURU */
function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💛";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (3 + Math.random()*3) + "s";
    document.body.appendChild(heart);

    setTimeout(()=>heart.remove(),6000);
}
</script>

</body>
</html>
