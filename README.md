<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Recicla o Desaparece</title>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd"></script>

<style>
* { margin:0; padding:0; box-sizing:border-box; }
html, body {
    width:100%; height:100%; overflow:hidden; background:black; font-family:Arial,sans-serif;
}

canvas { display:block; width:100vw; height:100vh; position:absolute; top:0; left:0; }

#hud { position:absolute; top:15px; left:15px; color:white; font-size:22px; font-weight:bold; z-index:10; text-shadow:2px 2px 5px black; }
#mission { position:absolute; top:15px; right:15px; width:300px; background:#efe0b0; padding:15px; border:3px solid #8b6f3d; border-radius:8px; color:#222; z-index:10; transform:rotate(-2deg); }

#overlay { position:absolute; inset:0; background:rgba(0,0,0,.82); z-index:20; }

/* Botón pequeño */
#eduBtn {
    position:absolute;
    top:15px;
    left:15px;
    z-index:30;
    width:85px;
    cursor:pointer;
    border-radius:18px;
    border:4px solid white;
    box-shadow:0 5px 15px rgba(0,0,0,0.6);
}

/* Panel Vertical */
#infoPanel {
    position:fixed;
    top:0;
    left:-380px;
    width:380px;
    height:100%;
    background:#1e2937;
    box-shadow: 5px 0 25px rgba(0,0,0,0.8);
    z-index:1000;
    transition: left 0.4s ease;
    padding:25px;
    color:white;
    overflow-y:auto;
}

#infoPanel.open { left:0; }

.closePanel {
    float:right;
    font-size:30px;
    cursor:pointer;
    margin-bottom:15px;
}

#victory {
    position:fixed;
    inset:0;
    display:none;
    justify-content:center;
    align-items:center;
    z-index:99999;
    background:rgba(0,0,0,0.75);
}

.victory-bg {
    width:700px;
    max-width:92vw;
    height:auto;
    border-radius:35px;
    position:relative;
    z-index:1;
}

.camera-btn {
    position:absolute;
    left:50%;
    top:59%;
    transform:translate(-50%, -50%);
    width:510px;
    cursor:pointer;
    z-index:2;
}

#levelStatus {
    position:absolute;
    left:50%;
    top:84%;
    transform:translate(-50%, -50%);
    width:320px;
    z-index:3;
}

#victory video {
    position:absolute;
    left:50%;
    top:48%;
    transform:translate(-50%, -50%);
    width:440px;
    border-radius:25px;
    z-index:4;
    box-shadow:0 0 40px rgba(0,255,100,0.7);
    display: none;
    background: transparent;
}
</style>
</head>

<body>

<div id="hud">Basura transportada: No</div>

<div id="mission">
<h3>📋 MISIÓN</h3>
Recoge la basura que encuentres.<br><br>
Solo puedes transportar una bolsa de basura a la vez.<br><br>
Llévala al contenedor de reciclaje y vuelve por la siguiente.<br><br>
W A S D = Moverse<br>
E = Recoger / Depositar
</div>

<!-- Botón pequeño -->
<img id="eduBtn" src="assets/boton-educacion.png" onclick="openPanel()">

<div id="overlay">
    <img src="assets/menu.png" style="width:100vw;height:100vh;object-fit:fill;">
    <img id="start" src="assets/boton.png" onclick="startGame()" 
         style="position:absolute; left:50%; top:90%; width:300px; transform:translate(-50%,-50%); z-index:9999; cursor:pointer;">
</div>

<!-- PANEL VERTICAL -->
<div id="infoPanel">
    <span class="closePanel" onclick="closePanel()">✕</span>
    <h2>♻️ Información</h2>
    <p style="margin:20px 0; line-height:1.6;">
        Aquí puedes aprender más sobre cómo reciclar correctamente.
    </p>
    
    <button onclick="goToEducation()" 
            style="width:100%; padding:16px; font-size:18px; background:#22c55e; color:black; border:none; border-radius:12px; cursor:pointer; margin-top:20px;">
        Ver Guía Completa →
    </button>
</div>

<div id="victory">
    <img id="victoryBg" src="assets/victoria.png" class="victory-bg">
    <img id="cameraBtn" src="assets/camara.png" class="camera-btn" onclick="startCamera()">
    <img id="levelStatus" src="assets/bloqueado.png">
    <video id="video" autoplay playsinline muted></video>
</div>

<canvas id="canvas"></canvas>

<script>
// ====================== JUEGO ======================
let model = null;
let rewarded = false;
let cameraStream = null;
let gameStarted = false;
let carryingTrash = false;
let frame = 0;
let lastFrameTime = 0;
let facing = "right";
let currentSprite;

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

function resizeCanvas(){ canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
resizeCanvas();
window.addEventListener("resize", resizeCanvas);

// Imágenes
const backgroundImg = new Image(); backgroundImg.src = "assets/background.png";
const houseImg = new Image(); houseImg.src = "assets/house.png";
const trashImg = new Image(); trashImg.src = "assets/trash.png";
const recycleImg = new Image(); recycleImg.src = "assets/recyclebin.png";

const idleImg = new Image(); idleImg.src = "assets/idle.png";
const iwalk1 = new Image(); iwalk1.src = "assets/iwalk1.png";
const iwalk2 = new Image(); iwalk2.src = "assets/iwalk2.png";
const dwalk1 = new Image(); dwalk1.src = "assets/dwalk1.png";
const dwalk2 = new Image(); dwalk2.src = "assets/dwalk2.png";
const iup1 = new Image(); iup1.src = "assets/iup1.png";
const iup2 = new Image(); iup2.src = "assets/iup2.png";
const dup1 = new Image(); dup1.src = "assets/dup1.png";
const dup2 = new Image(); dup2.src = "assets/dup2.png";

currentSprite = idleImg;

const player = { x:150, y:500, size:48, speed:5 };
const house = { x:520, y:180, w:260, h:200 };
const recycleBin = { x:760, y:350 };
let trashs = [{ x:380, y:250 }, { x:1000, y:250 }, { x:500, y:600 }];

const keys = {};

async function loadAI(){
    try{ model = await cocoSsd.load(); console.log("✅ IA cargada"); }
    catch(e){ console.error(e); }
}
loadAI();

function startGame(){
    gameStarted = true;
    document.getElementById("overlay").style.display = "none";
}

document.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;
    if(e.key.toLowerCase() === "e") interact();
});
document.addEventListener("keyup", e => keys[e.key.toLowerCase()] = false);

function distance(a,b){ return Math.hypot(a.x-b.x, a.y-b.y); }

function interact(){
    if(!carryingTrash){
        for(let i = 0; i < trashs.length; i++){
            if(distance(player, trashs[i]) < 100){
                trashs.splice(i, 1);
                carryingTrash = true;
                return;
            }
        }
    } else if(distance(player, recycleBin) < 120){
        carryingTrash = false;
        if(trashs.length === 0) showVictory();
    }
}

function showVictory(){
    document.getElementById("victory").style.display = "flex";
    document.getElementById("levelStatus").src = "assets/bloqueado.png";
    rewarded = false;
    document.getElementById("video").style.display = "none";
}

function update(){
    if(!gameStarted) return;
    const now = Date.now();
    if(now - lastFrameTime > 180){
        frame = frame === 0 ? 1 : 0;
        lastFrameTime = now;
    }
    let nextX = player.x, nextY = player.y;
    if(keys["w"]){ nextY -= player.speed; currentSprite = facing==="left" ? (frame===0?iup1:iup2) : (frame===0?dup1:dup2); }
    if(keys["s"]){ nextY += player.speed; currentSprite = idleImg; }
    if(keys["a"]){ nextX -= player.speed; facing="left"; currentSprite = frame===0?iwalk1:iwalk2; }
    if(keys["d"]){ nextX += player.speed; facing="right"; currentSprite = frame===0?dwalk1:dwalk2; }
    if(!keys["w"] && !keys["a"] && !keys["s"] && !keys["d"]) currentSprite = idleImg;

    const collision = nextX < house.x+180 && nextX+player.size > house.x+40 && nextY < house.y+170 && nextY+player.size > house.y+35;
    if(!collision){ player.x = nextX; player.y = nextY; }
    player.x = Math.max(0, Math.min(canvas.width - player.size, player.x));
    player.y = Math.max(0, Math.min(canvas.height - player.size, player.y));
}

function draw(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    if(backgroundImg.complete) ctx.drawImage(backgroundImg,0,0,canvas.width,canvas.height);
    if(houseImg.complete) ctx.drawImage(houseImg,house.x,house.y,house.w,house.h);
    if(recycleImg.complete) ctx.drawImage(recycleImg,recycleBin.x,recycleBin.y,55,68);
    trashs.forEach(t => { if(trashImg.complete) ctx.drawImage(trashImg,t.x,t.y,50,65); });
    if(carryingTrash && trashImg.complete) ctx.drawImage(trashImg,player.x+10,player.y-35,40,50);
    if(currentSprite && currentSprite.complete) ctx.drawImage(currentSprite,player.x-4,player.y-20,48,84);
}

function loop(){ update(); draw(); requestAnimationFrame(loop); }
loop();

// ====================== CÁMARA ======================
async function startCamera(){
    const video = document.getElementById("video");
    try{
        if(cameraStream) cameraStream.getTracks().forEach(t=>t.stop());

        cameraStream = await navigator.mediaDevices.getUserMedia({
            video: { facingMode: "environment", width:{ideal:1280}, height:{ideal:720}}
        });

        video.srcObject = cameraStream;
        await video.play();
        video.style.display = "block";
        setTimeout(detectLoop, 800);
    }catch(err){
        console.error(err);
        alert("No se pudo abrir la cámara.");
    }
}

async function detectLoop(){
    const video = document.getElementById("video");
    const statusImg = document.getElementById("levelStatus");

    while(true){
        if(model && video.readyState >= 2){
            const predictions = await model.detect(video);
            let found = false;
            predictions.forEach(p => {
                if((p.class === "bottle" || p.class === "cup") && p.score > 0.4) found = true;
            });

            if(found){
                statusImg.src = "assets/desbloqueado.png";
                if(!rewarded){
                    rewarded = true;
                    console.log("✅ Nivel 2 desbloqueado");
                }
            }
        }
        await new Promise(r => setTimeout(r, 400));
    }
}

// ====================== PANEL ======================
function openPanel() {
    document.getElementById("infoPanel").classList.add("open");
}

function closePanel() {
    document.getElementById("infoPanel").classList.remove("open");
}

function goToEducation() {
    window.location.href = "educacion.html";
}

window.addEventListener('beforeunload', () => {
    if(cameraStream) cameraStream.getTracks().forEach(t => t.stop());
});
</script>
</body>
</html>
