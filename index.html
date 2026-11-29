<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>אלופי החיבור</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Secular+One&family=Heebo:wght@400;700;900&display=swap');

*{margin:0;padding:0;box-sizing:border-box;}

:root{
  --paper: #f5f0e8;
  --paper2: #ede8dc;
  --ink:   #1a1208;
  --red:   #c0392b;
  --blue:  #2471a3;
  --green: #1e8449;
  --amber: #d68910;
  --rule:  rgba(100,120,200,0.18);
}

html,body{
  width:100%;height:100%;
  background:var(--paper);
  color:var(--ink);
  font-family:'Heebo',sans-serif;
  overflow:hidden;
}

body::before{
  content:'';position:fixed;inset:0;
  background-image:repeating-linear-gradient(180deg,transparent 0px,transparent 31px,var(--rule) 31px,var(--rule) 32px);
  pointer-events:none;z-index:0;
}
body::after{
  content:'';position:fixed;top:0;bottom:0;right:56px;width:2px;
  background:rgba(192,57,43,0.35);pointer-events:none;z-index:0;
}

canvas{display:block;position:absolute;top:0;left:0;z-index:1;}

#hud{
  position:absolute;top:0;left:0;right:0;height:58px;
  background:var(--paper2);border-bottom:3px solid var(--ink);
  display:flex;align-items:center;justify-content:space-between;
  padding:0 20px;z-index:10;box-shadow:0 2px 0 rgba(0,0,0,0.06);
}
#hud::before{
  content:'';position:absolute;top:-6px;left:50%;transform:translateX(-50%);
  width:100px;height:18px;background:rgba(255,230,100,0.55);
  border:1px solid rgba(180,150,0,0.3);border-radius:2px;
}

#question-display{
  font-family:'Secular One',sans-serif;font-size:2rem;
  color:var(--ink);letter-spacing:1px;position:relative;
}
#question-display::after{
  content:'';position:absolute;bottom:-4px;left:0;right:0;
  height:2px;background:var(--red);
}

#score-display{font-family:'Secular One',sans-serif;font-size:1rem;color:var(--blue);text-align:left;}
#score-display .label{font-family:'Heebo',sans-serif;font-size:0.6rem;color:#888;display:block;}

#lives-display{display:flex;gap:5px;align-items:center;}
.heart{font-size:1.4rem;transition:opacity .2s;line-height:1;}
.heart.lost{opacity:0.15;filter:grayscale(1);}

.screen{
  position:absolute;inset:0;display:flex;flex-direction:column;
  align-items:center;justify-content:center;z-index:50;
  background:rgba(245,240,232,0.93);
}

.paper-card{
  background:var(--paper);border:2px solid var(--ink);border-radius:3px;
  box-shadow:4px 4px 0 var(--ink);padding:32px 40px;
  max-width:500px;width:90%;text-align:center;position:relative;
}
.paper-card::after{
  content:'';position:absolute;bottom:0;left:0;width:22px;height:22px;
  background:linear-gradient(135deg,var(--paper2) 50%,var(--ink) 50%);
}
.paper-card h1{
  font-family:'Secular One',sans-serif;font-size:2rem;
  color:var(--ink);margin-bottom:8px;line-height:1.3;
}
.paper-card h1 span{background:rgba(255,220,50,0.6);padding:0 4px;border-radius:2px;}
.paper-card p{font-size:0.85rem;line-height:2;color:#444;margin-bottom:6px;}
.paper-card .note{
  font-size:0.72rem;color:var(--blue);
  border-right:3px solid var(--blue);padding-right:10px;
  text-align:right;margin:12px 0;line-height:1.9;
}

.ink-btn{
  display:inline-block;margin-top:16px;padding:11px 28px;
  font-family:'Secular One',sans-serif;font-size:0.95rem;
  background:var(--ink);color:var(--paper);border:none;border-radius:2px;
  cursor:pointer;letter-spacing:1px;
  box-shadow:3px 3px 0 rgba(0,0,0,0.35);
  transition:transform .08s,box-shadow .08s;
}
.ink-btn:hover{background:#2c2010;}
.ink-btn:active{transform:translate(2px,2px);box-shadow:1px 1px 0 rgba(0,0,0,0.35);}
.ink-btn.red{background:var(--red);}
.ink-btn.red:hover{background:#a93226;}
.ink-btn.blue{background:var(--blue);}
.ink-btn.blue:hover{background:#1a5276;}

.paper-input{
  margin-top:10px;padding:10px 14px;
  font-family:'Heebo',sans-serif;font-size:0.95rem;
  background:transparent;border:none;border-bottom:2px solid var(--ink);
  color:var(--ink);outline:none;width:220px;text-align:center;
}
.paper-input::placeholder{color:#aaa;}

.lb-row{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px dashed rgba(0,0,0,0.15);font-size:0.8rem;}
.lb-row:nth-child(1){color:var(--amber);font-weight:700;}
.lb-row:nth-child(2){color:#555;}
.lb-row:nth-child(3){color:#888;}

#feedback{
  position:fixed;top:45%;left:50%;transform:translate(-50%,-50%);
  font-family:'Secular One',sans-serif;font-size:2rem;
  pointer-events:none;z-index:60;opacity:0;transition:opacity .12s;
  background:var(--paper);border:2px solid currentColor;
  padding:10px 24px;border-radius:3px;
  box-shadow:4px 4px 0 rgba(0,0,0,0.2);white-space:nowrap;
}
#feedback.ok{color:var(--green);}
#feedback.bad{color:var(--red);}

#level-badge{position:fixed;bottom:12px;left:50%;transform:translateX(-50%);font-size:0.65rem;color:#aaa;pointer-events:none;z-index:10;}
#move-hint{position:fixed;bottom:10px;right:18px;font-size:0.6rem;color:#bbb;pointer-events:none;z-index:10;text-align:right;line-height:1.8;}
</style>
</head>
<body>

<canvas id="bgc"></canvas>
<canvas id="gc"></canvas>

<div id="hud">
  <div id="lives-display"></div>
  <div id="question-display">? + ? = ?</div>
  <div id="score-display">
    <span class="label">ניקוד</span>
    <span id="score-val">0</span>
  </div>
</div>

<div id="feedback"></div>
<div id="level-badge">שלב <span id="lvl-num">1</span></div>
<div id="move-hint">← → הזזה &nbsp;|&nbsp; רווח ירייה<br>מובייל: גרירה / הקשה כפולה</div>

<div class="screen" id="scr-start">
  <div class="paper-card">
    <h1>🚀 <span>אלופי</span><br>החיבור</h1>
    <div class="note">
      עליכם לפגוע בתשובות הנכונות בלבד<br>
      ניתן לטעות עד 5 פעמים<br>
      5 נקודות לכל תשובה נכונה<br>
      כל שלב — התשובות מהירות יותר
    </div>
    <button class="ink-btn" onclick="startGame()">▶ התחל</button>
    &nbsp;
    <button class="ink-btn blue" onclick="showLB()">🏆 אלופים</button>
  </div>
</div>

<div class="screen" id="scr-over" style="display:none">
  <div class="paper-card">
    <h1 style="color:var(--red)">נגמרו<br>החיים 💥</h1>
    <p id="final-txt" style="color:var(--amber);font-size:1rem;margin-top:8px;font-weight:700"></p>
    <p style="font-size:0.72rem;color:#888;margin-top:14px">הכנס שם לטבלת האלופים:</p>
    <input class="paper-input" id="name-in" maxlength="16" placeholder="השם שלך..."/>
    <br>
    <button class="ink-btn" onclick="saveScore()">שמור</button>
    &nbsp;
    <button class="ink-btn red" onclick="restartGame()">שוב</button>
  </div>
</div>

<div class="screen" id="scr-lb" style="display:none">
  <div class="paper-card" style="min-width:320px">
    <h1>🏆 אלופים</h1>
    <br>
    <div id="lb-list"></div>
    <br>
    <button class="ink-btn" onclick="hideLB()">◄ חזרה</button>
  </div>
</div>

<script>
// ── Audio ──────────────────────────────────────────────────────────────────
let AC=null;
function ac(){if(!AC)AC=new(window.AudioContext||window.webkitAudioContext)();return AC;}
function beep(f,t,d,v=0.13,f2=null){
  const a=ac(),o=a.createOscillator(),g=a.createGain();
  o.connect(g);g.connect(a.destination);o.type=t;o.frequency.value=f;
  if(f2)o.frequency.exponentialRampToValueAtTime(f2,a.currentTime+d);
  g.gain.setValueAtTime(v,a.currentTime);g.gain.exponentialRampToValueAtTime(0.001,a.currentTime+d);
  o.start();o.stop(a.currentTime+d+0.01);
}
function sndShoot(){beep(880,'square',0.07,0.10,140);}
function sndHit(){beep(523,'triangle',0.07,0.14);setTimeout(()=>beep(659,'triangle',0.07,0.14),70);setTimeout(()=>beep(784,'triangle',0.10,0.14),140);}
function sndWrong(){beep(160,'sawtooth',0.28,0.17,55);}

let musicOn=false,mT=[];
const SONG=[[330,95],[294,95],[262,190],[294,95],[330,95],[330,95],[330,190],[294,95],[294,95],[294,190],[330,95],[392,95],[392,190],[330,95],[294,95],[262,190],[294,95],[330,95],[330,95],[330,95],[330,95],[294,95],[294,95],[330,95],[294,95],[262,380]];
function startMusic(){
  if(musicOn)return;musicOn=true;
  const a=ac(),M=a.createGain();M.gain.value=0.055;M.connect(a.destination);
  function bass(t){
    if(!musicOn)return;
    [65.4,65.4,82.4,73.4].forEach((f,i)=>{
      const o=a.createOscillator(),g=a.createGain();o.connect(g);g.connect(M);o.type='triangle';o.frequency.value=f;
      const st=t+i*0.22;g.gain.setValueAtTime(0,st);g.gain.linearRampToValueAtTime(0.5,st+0.01);g.gain.exponentialRampToValueAtTime(0.001,st+0.18);o.start(st);o.stop(st+0.2);
    });
    mT.push(setTimeout(()=>bass(a.currentTime),900));
  }
  bass(a.currentTime+0.05);
  let mi=0;
  function mel(t){
    if(!musicOn)return;
    const[f,d]=SONG[mi%SONG.length];mi++;
    const o=a.createOscillator(),g=a.createGain();o.connect(g);g.connect(M);o.type='triangle';o.frequency.value=f*2;
    g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(0.55,t+0.01);g.gain.exponentialRampToValueAtTime(0.001,t+d/1000-0.02);o.start(t);o.stop(t+d/1000);
    mT.push(setTimeout(()=>mel(a.currentTime),d-8));
  }
  mel(a.currentTime+0.05);
}
function stopMusic(){musicOn=false;mT.forEach(clearTimeout);mT=[];}

// ── Canvas ─────────────────────────────────────────────────────────────────
const bgc=document.getElementById('bgc'),bgx=bgc.getContext('2d');
const gc=document.getElementById('gc'),ctx=gc.getContext('2d');
let W,H,GH;

function resize(){
  W=bgc.width=gc.width=window.innerWidth;
  H=bgc.height=gc.height=window.innerHeight;
  GH=H-58;bgc.style.top=gc.style.top='58px';bgc.height=gc.height=GH;
}

function drawBg(){
  bgx.clearRect(0,0,W,GH);
  bgx.fillStyle='#f5f0e8';bgx.fillRect(0,0,W,GH);
  bgx.strokeStyle='rgba(100,120,200,0.15)';bgx.lineWidth=1;
  for(let y=32;y<GH;y+=32){bgx.beginPath();bgx.moveTo(0,y);bgx.lineTo(W,y);bgx.stroke();}
  bgx.strokeStyle='rgba(192,57,43,0.25)';bgx.lineWidth=1.5;
  bgx.beginPath();bgx.moveTo(W-58,0);bgx.lineTo(W-58,GH);bgx.stroke();
  [GH*0.2,GH*0.5,GH*0.8].forEach(y=>{
    bgx.beginPath();bgx.arc(W-28,y,7,0,Math.PI*2);
    bgx.strokeStyle='rgba(0,0,0,0.1)';bgx.lineWidth=1;bgx.stroke();
    bgx.fillStyle='rgba(245,240,232,1)';bgx.fill();
  });
}

// ── Game state ─────────────────────────────────────────────────────────────
let running=false,score=0,lives=5,level=1;
let targets=[],bullets=[],particles=[];
let ship={x:0,y:0};
let keys={},shootCD=0,feedTmr,rafId,shipFlame=0;

// ── Rocket ──────────────────────────────────────────────────────────────────
function drawRocket(cx,cy){
  shipFlame++;
  ctx.save();ctx.translate(cx,cy);ctx.strokeStyle='#1a1208';ctx.lineJoin='round';ctx.lineCap='round';
  const fh=14+(shipFlame%6<3?4:0);
  ctx.fillStyle='#f77f00';ctx.beginPath();ctx.moveTo(-6,18);ctx.lineTo(0,18+fh);ctx.lineTo(6,18);ctx.closePath();ctx.fill();
  ctx.fillStyle='#fcbf49';ctx.beginPath();ctx.moveTo(-3,18);ctx.lineTo(0,18+fh*0.6);ctx.lineTo(3,18);ctx.closePath();ctx.fill();
  ctx.fillStyle='#f5f0e8';ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(0,-26);ctx.bezierCurveTo(14,-18,14,10,10,20);ctx.lineTo(-10,20);ctx.bezierCurveTo(-14,10,-14,-18,0,-26);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#aed6f1';ctx.lineWidth=1.5;ctx.beginPath();ctx.arc(0,-8,7,0,Math.PI*2);ctx.fill();ctx.stroke();
  ctx.fillStyle='rgba(255,255,255,0.5)';ctx.beginPath();ctx.arc(-2,-10,3,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#d5d0c8';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(-10,8);ctx.lineTo(-22,22);ctx.lineTo(-10,20);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.beginPath();ctx.moveTo(10,8);ctx.lineTo(22,22);ctx.lineTo(10,20);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.strokeStyle='rgba(100,100,150,0.4)';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(-3,-18);ctx.lineTo(-3,16);ctx.stroke();
  ctx.beginPath();ctx.moveTo(3,-18);ctx.lineTo(3,16);ctx.stroke();
  ctx.restore();
}

// ── Bullet ──────────────────────────────────────────────────────────────────
class Bullet{
  constructor(x,y){this.x=x;this.y=y;this.alive=true;}
  update(){this.y-=11;if(this.y<0)this.alive=false;}
  draw(){
    ctx.save();ctx.strokeStyle='#2471a3';ctx.lineWidth=3;ctx.lineCap='round';
    ctx.beginPath();ctx.moveTo(this.x,this.y);ctx.lineTo(this.x,this.y+12);ctx.stroke();
    ctx.strokeStyle='rgba(36,113,163,0.3)';ctx.lineWidth=1;
    ctx.beginPath();ctx.moveTo(this.x,this.y+12);ctx.lineTo(this.x,this.y+20);ctx.stroke();
    ctx.restore();
  }
}

// ── Target ──────────────────────────────────────────────────────────────────
class Target{
  constructor(value,isRight){
    this.value=value;this.isRight=isRight;this.r=32;
    this.alive=true;this.hitAnim=0;
    this.wobble=Math.random()*Math.PI*2;this.wobbleS=0.03+Math.random()*0.02;
    const spd=0.9+level*0.18;
    this.vx=(Math.random()>.5?1:-1)*spd*(0.6+Math.random()*0.8);
    this.vy=(Math.random()>.5?1:-1)*spd*(0.3+Math.random()*0.5);
    this.x=this.r+Math.random()*(W-this.r*2);
    this.y=this.r+Math.random()*(GH*0.58-this.r*2);
  }
  update(){
    this.wobble+=this.wobbleS;this.x+=this.vx;this.y+=this.vy;
    if(this.x<this.r+4){this.x=this.r+4;this.vx=Math.abs(this.vx);}
    if(this.x>W-this.r-4){this.x=W-this.r-4;this.vx=-Math.abs(this.vx);}
    if(this.y<this.r+4){this.y=this.r+4;this.vy=Math.abs(this.vy);}
    if(this.y>GH*0.62-this.r){this.y=GH*0.62-this.r;this.vy=-Math.abs(this.vy);}
    if(this.hitAnim>0)this.hitAnim--;
  }
  draw(){
    if(!this.alive)return;
    const flash=this.hitAnim>0&&this.hitAnim%4<2;
    ctx.save();ctx.translate(this.x,this.y);ctx.rotate(Math.sin(this.wobble)*0.06);
    ctx.fillStyle='rgba(0,0,0,0.1)';ctx.beginPath();ctx.arc(3,4,this.r,0,Math.PI*2);ctx.fill();
    ctx.fillStyle=flash?'#fef9c3':'#fffde7';ctx.beginPath();ctx.arc(0,0,this.r,0,Math.PI*2);ctx.fill();
    ctx.strokeStyle='#1a1208';ctx.lineWidth=2.5;
    ctx.beginPath();
    for(let a=0;a<Math.PI*2;a+=0.15){
      const wr=this.r+(Math.sin(a*7+this.wobble)*1.2);
      a===0?ctx.moveTo(Math.cos(a)*wr,Math.sin(a)*wr):ctx.lineTo(Math.cos(a)*wr,Math.sin(a)*wr);
    }
    ctx.closePath();ctx.stroke();
    ctx.fillStyle=flash?'#c0392b':'#1a1208';
    ctx.font=`700 ${this.r>28?22:18}px Secular One, sans-serif`;
    ctx.textAlign='center';ctx.textBaseline='middle';
    ctx.fillText(String(this.value),0,1);
    ctx.restore();
  }
}

// ── Confetti ──────────────────────────────────────────────────────────────
class Confetti{
  constructor(x,y,good){
    this.x=x;this.y=y;this.vx=(Math.random()-.5)*6;this.vy=-Math.random()*7-2;
    this.life=1;this.rot=Math.random()*Math.PI*2;this.rotV=(Math.random()-.5)*0.3;
    this.w=6+Math.random()*8;this.h=4+Math.random()*6;
    const g=['#d68910','#1e8449','#2471a3','#c0392b','#8e44ad'];
    const b=['#c0392b','#888','#444'];
    this.c=(good?g:b)[Math.floor(Math.random()*(good?g:b).length)];
  }
  update(){this.x+=this.vx;this.y+=this.vy;this.vy+=0.3;this.rot+=this.rotV;this.life-=0.03;}
  draw(){ctx.save();ctx.globalAlpha=Math.max(0,this.life);ctx.translate(this.x,this.y);ctx.rotate(this.rot);ctx.fillStyle=this.c;ctx.fillRect(-this.w/2,-this.h/2,this.w,this.h);ctx.restore();}
}
function burst(x,y,good){for(let i=0;i<20;i++)particles.push(new Confetti(x,y,good));}

// ── Question ──────────────────────────────────────────────────────────────
function makeQ(){
  const a=Math.floor(Math.random()*11);
  const b=Math.floor(Math.random()*(20-a+1));
  const ans=a+b;
  const ws=new Set();
  while(ws.size<3){const w=ans+Math.floor(Math.random()*7)-3;if(w!==ans&&w>=0)ws.add(w);}
  document.getElementById('question-display').textContent=`${a} + ${b} = ?`;
  const all=[ans,...[...ws]].sort(()=>Math.random()-.5);
  targets=[];
  all.forEach(v=>{
    const t=new Target(v,v===ans);
    let tries=0;
    while(tries++<120){
      t.x=t.r+8+Math.random()*(W-t.r*2-16);
      t.y=t.r+8+Math.random()*(GH*0.54-t.r*2);
      const ok=targets.every(o=>Math.hypot(t.x-o.x,t.y-o.y)>t.r+o.r+20);
      if(ok)break;
    }
    targets.push(t);
  });
}

// ── HUD ───────────────────────────────────────────────────────────────────
function updateLives(){
  const el=document.getElementById('lives-display');el.innerHTML='';
  for(let i=0;i<5;i++){const h=document.createElement('span');h.className='heart'+(i>=lives?' lost':'');h.textContent='❤️';el.appendChild(h);}
}
function setScore(s){document.getElementById('score-val').textContent=s;}
function feedback(ok,txt){
  const el=document.getElementById('feedback');clearTimeout(feedTmr);
  el.textContent=txt;el.className=ok?'ok':'bad';el.style.opacity=1;
  feedTmr=setTimeout(()=>el.style.opacity=0,1000);
}
function shoot(){
  if(shootCD>0)return;
  bullets.push(new Bullet(ship.x,ship.y-28));
  shootCD=14;sndShoot();
}

// ── Game loop ─────────────────────────────────────────────────────────────
function gameLoop(){
  if(!running)return;
  ctx.clearRect(0,0,W,GH);
  if(keys['ArrowLeft']||keys['a'])ship.x=Math.max(28,ship.x-5);
  if(keys['ArrowRight']||keys['d'])ship.x=Math.min(W-28,ship.x+5);
  if(keys[' ']||keys['ArrowUp'])shoot();
  if(shootCD>0)shootCD--;
  bullets.forEach(b=>b.update());
  bullets=bullets.filter(b=>b.alive);
  targets.forEach(t=>{if(t.alive)t.update();});
  particles.forEach(p=>{p.update();p.draw();});
  particles=particles.filter(p=>p.life>0);
  bullets.forEach(bull=>{
    if(!bull.alive)return;
    targets.forEach(t=>{
      if(!t.alive)return;
      if(Math.hypot(bull.x-t.x,bull.y-t.y)<t.r+4){
        bull.alive=false;t.hitAnim=8;
        if(t.isRight){
          t.alive=false;score+=5;level++;
          setScore(score);document.getElementById('lvl-num').textContent=level;
          burst(t.x,t.y,true);feedback(true,'✓ נכון! +5');sndHit();
          setTimeout(makeQ,700);
        }else{
          lives--;updateLives();
          burst(t.x,t.y,false);feedback(false,'✗ טעות!');sndWrong();
          if(lives<=0){setTimeout(endGame,500);return;}
        }
      }
    });
  });
  targets.forEach(t=>{if(t.alive)t.draw();});
  bullets.forEach(b=>b.draw());
  drawRocket(ship.x,ship.y);
  rafId=requestAnimationFrame(gameLoop);
}

// ── Control ───────────────────────────────────────────────────────────────
function startGame(){
  document.getElementById('scr-start').style.display='none';
  document.getElementById('scr-over').style.display='none';
  score=0;lives=5;level=1;bullets=[];particles=[];
  setScore(0);updateLives();document.getElementById('lvl-num').textContent='1';
  ship.x=W/2;ship.y=GH-50;
  drawBg();makeQ();running=true;startMusic();gameLoop();
}
function endGame(){
  running=false;cancelAnimationFrame(rafId);stopMusic();
  document.getElementById('final-txt').textContent='ניקוד: '+score+' נקודות';
  document.getElementById('scr-over').style.display='flex';
}
function restartGame(){document.getElementById('scr-over').style.display='none';startGame();}

// ── Leaderboard ────────────────────────────────────────────────────────────
function getLB(){try{return JSON.parse(localStorage.getItem('alufeiChibur')||'[]');}catch(e){return[];}}
function saveScore(){
  const name=document.getElementById('name-in').value.trim()||'אנונימי';
  const lb=getLB();lb.push({name,score});lb.sort((a,b)=>b.score-a.score);lb.splice(10);
  localStorage.setItem('alufeiChibur',JSON.stringify(lb));
  document.getElementById('name-in').value='';showLB();
}
function showLB(){
  document.getElementById('scr-start').style.display='none';
  const lb=getLB(),el=document.getElementById('lb-list');el.innerHTML='';
  if(!lb.length)el.innerHTML='<div style="font-size:.8rem;color:#aaa;text-align:center;padding:12px">אין שחקנים עדיין</div>';
  else lb.forEach((r,i)=>{const d=document.createElement('div');d.className='lb-row';d.innerHTML=`<span>${i+1}. ${r.name}</span><span>${r.score}</span>`;el.appendChild(d);});
  document.getElementById('scr-lb').style.display='flex';
}
function hideLB(){document.getElementById('scr-lb').style.display='none';document.getElementById('scr-start').style.display='flex';}

// ── Input ─────────────────────────────────────────────────────────────────
window.addEventListener('keydown',e=>{keys[e.key]=true;if(e.key===' ')e.preventDefault();});
window.addEventListener('keyup',e=>{keys[e.key]=false;});
let lastTap=0,touchX=null;
window.addEventListener('touchstart',e=>{
  const now=Date.now();touchX=e.touches[0].clientX;
  if(running&&now-lastTap<300)shoot();lastTap=now;e.preventDefault();
},{passive:false});
window.addEventListener('touchmove',e=>{
  if(!running||touchX===null)return;
  const dx=e.touches[0].clientX-touchX;
  ship.x=Math.max(28,Math.min(W-28,ship.x+dx));
  touchX=e.touches[0].clientX;e.preventDefault();
},{passive:false});

// ── Init ──────────────────────────────────────────────────────────────────
window.addEventListener('resize',()=>{resize();if(running)drawBg();});
resize();drawBg();
</script>
</body>
</html>
