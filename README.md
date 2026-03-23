<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Escapa del Meteoro - Multijugador Local</title>
<style>
body { margin:0; background:#0b0f1a; color:white; font-family:Arial; text-align:center; }
canvas { background:#000; display:block; margin:20px auto; border:2px solid #444; }
</style>
</head>
<body>
<h1>Escapa del Meteoro - Multijugador Local</h1>
<canvas id="game" width="900" height="600"></canvas>
<p>Jugador 1: Flechas ← → · Jugador 2: A D · Pulsa ESPACIO para empezar</p>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');

let state = 'menu';
let players = [
  { x: 200, y: 520, w: 40, h: 40, speed: 6, color: "#00aaff", lives: 3, name: "Jugador 1" },
  { x: 660, y: 520, w: 40, h: 40, speed: 6, color: "#00ff88", lives: 3, name: "Jugador 2" }
];
let meteors = [];

const keys = {};
document.addEventListener('keydown', e=> keys[e.key]=true);
document.addEventListener('keyup', e=> keys[e.key]=false);

document.addEventListener('keydown', e=>{
  if(state==='menu' && e.key===' ') {
    state='game';
    resetGame();
  }
  if(state==='gameover' && e.key.toLowerCase()==='r') state='menu';
});

function resetGame() {
  meteors = [];
  for(let i=0;i<5;i++) meteors.push({
    x: Math.random()*860,
    y: Math.random()*-600,
    size: 30+Math.random()*20,
    speed: 2+Math.random()*3
  });
  players.forEach(p=>p.lives=3);
}

function update() {
  if(state!=='game') return;

  // Movimiento jugador 1
  if(keys['ArrowLeft'] && players[0].x>0) players[0].x -= players[0].speed;
  if(keys['ArrowRight'] && players[0].x<canvas.width-players[0].w) players[0].x += players[0].speed;
  // Movimiento jugador 2
  if(keys['a'] && players[1].x>0) players[1].x -= players[1].speed;
  if(keys['d'] && players[1].x<canvas.width-players[1].w) players[1].x += players[1].speed;

  meteors.forEach(m=>{
    m.y += m.speed;
    if(m.y>canvas.height){
      m.y=-50;
      m.x=Math.random()*860;
    }
    players.forEach(p=>{
      if(p.lives>0 &&
         p.x<m.x+m.size && p.x+p.w>m.x &&
         p.y<m.y+m.size && p.y+p.h>m.y){
           p.lives--;
           m.y=-50;
           m.x=Math.random()*860;
         }
    });
  });

  const alive = players.filter(p=>p.lives>0);
  if(alive.length<=1) state='gameover';
}

function draw() {
  ctx.clearRect(0,0,canvas.width,canvas.height);

  if(state==='menu'){
    ctx.fillStyle='white';
    ctx.font='48px Arial';
    ctx.fillText('MULTIJUGADOR LOCAL',180,260);
    ctx.font='24px Arial';
    ctx.fillText('Pulsa ESPACIO para empezar',280,320);
  }

  if(state==='game'){
    // dibujar jugadores
    players.forEach(p=>{
      if(p.lives>0){
        ctx.fillStyle=p.color;
        ctx.fillRect(p.x,p.y,p.w,p.h);
      }
    });
    // dibujar meteoritos
    ctx.fillStyle='#c05030';
    meteors.forEach(m=>{
      ctx.beginPath();
      ctx.arc(m.x+m.size/2,m.y+m.size/2,m.size/2,0,Math.PI*2);
      ctx.fill();
    });
    // HUD
    ctx.fillStyle='white';
    ctx.font='18px Arial';
    players.forEach((p,i)=> ctx.fillText(`${p.name} Vidas: ${p.lives}`,10,20+i*20));
  }

  if(state==='gameover'){
    ctx.fillStyle='red';
    ctx.font='48px Arial';
    ctx.fillText('FIN DE PARTIDA',260,260);
    const winner = players.find(p=>p.lives>0);
    ctx.fillStyle='white';
    ctx.font='24px Arial';
    ctx.fillText(winner?`Ganador: ${winner.name}`:'Empate',320,320);
    ctx.fillText('Pulsa R para volver al menú',250,360);
  }
}

function loop(){
  update();
  draw();
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
