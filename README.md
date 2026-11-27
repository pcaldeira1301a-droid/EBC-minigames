<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Hora de Jogar</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@400;600;800&display=swap">
<style>
:root{
  --bg:#EDF0FA; --surface:#FFFFFF; --ink:#1B1F3B; --muted:#565D86; --line:#D3D8EF;
  --accent:#FF5A5F; --on-accent:#1B1F3B; --sky:#3D7BFF; --sun:#FFC83D; --mint:#14A37F; --fog:#232850;
  --font-display:'Fredoka','Trebuchet MS',system-ui,sans-serif;
  --font-body:'Nunito',system-ui,-apple-system,'Segoe UI',sans-serif;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#12142B; --surface:#1D2042; --ink:#EEF0FF; --muted:#A3AAD6; --line:#2F3468;
  --accent:#FF6B70; --sky:#6C9BFF; --sun:#FFD35E; --mint:#3DD6AE; --fog:#05060F; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#12142B; --surface:#1D2042; --ink:#EEF0FF; --muted:#A3AAD6; --line:#2F3468;
  --accent:#FF6B70; --sky:#6C9BFF; --sun:#FFD35E; --mint:#3DD6AE; --fog:#05060F; color-scheme:dark}

*{box-sizing:border-box}
[hidden]{display:none!important}
body{background:var(--bg);color:var(--ink);font-family:var(--font-body);font-size:16px;line-height:1.5;margin:0;
  padding-block:0 48px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.wrap{max-width:1040px;margin:0 auto}
h1,h2,h3{font-family:var(--font-display);line-height:1.1;margin:0;text-wrap:balance}
p{margin:0}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--sky);outline-offset:2px}

header{position:sticky;top:0;z-index:20;background:var(--bg);border-bottom:2px solid var(--line);
  margin-inline:calc(-1*max(16px,env(safe-area-inset-left,0px)));padding-inline:max(16px,env(safe-area-inset-left,0px))}
.bar{max-width:1040px;margin:0 auto;display:flex;align-items:center;gap:20px;padding-block:10px;flex-wrap:wrap}
.logo{font-family:var(--font-display);font-weight:700;font-size:1.45rem;display:flex;align-items:center;gap:10px;color:var(--ink);text-decoration:none}
.logo i{width:30px;height:30px;border-radius:9px;background:var(--accent);display:grid;place-items:center}
.logo i::after{content:"";width:0;height:0;border-left:11px solid var(--on-accent);border-top:7px solid transparent;border-bottom:7px solid transparent;margin-left:3px}
nav{display:flex;gap:4px;overflow-x:auto;min-width:0;flex:1 1 auto;scrollbar-width:none}
nav::-webkit-scrollbar{display:none}
nav a{white-space:nowrap;text-decoration:none;color:var(--muted);font-weight:800;padding:8px 14px;border-radius:999px;font-size:.95rem}
nav a:hover{color:var(--ink);background:var(--surface)}
nav a[aria-current="page"]{background:var(--ink);color:var(--bg)}
nav .n{display:inline-block;min-width:1.4em;text-align:center;margin-left:6px;border-radius:999px;background:var(--accent);color:var(--on-accent);font-size:.75rem;padding:0 6px}

main{padding-top:28px;display:flex;flex-direction:column;gap:32px}
.eyebrow{font-weight:800;font-size:.78rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.btn{border:0;border-radius:14px;padding:12px 22px;font-weight:800;background:var(--accent);color:var(--on-accent);font-size:1rem;box-shadow:0 4px 0 color-mix(in srgb,var(--accent) 55%,var(--ink));transition:transform .08s,box-shadow .08s}
.btn:hover{transform:translateY(-1px)}
.btn:active{transform:translateY(3px);box-shadow:0 1px 0 color-mix(in srgb,var(--accent) 55%,var(--ink))}
.btn.big{font-size:1.2rem;padding:15px 30px;font-family:var(--font-display);font-weight:600}
.btn.alt{background:var(--surface);color:var(--ink);box-shadow:0 4px 0 var(--line);border:2px solid var(--line)}

.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:28px;align-items:center;background:var(--surface);border:2px solid var(--line);border-radius:28px;padding:clamp(20px,4vw,40px)}
.hero h1{font-size:clamp(2.2rem,6vw,3.6rem);margin-block:10px 12px}
.hero p.lead{font-size:1.15rem;color:var(--muted);max-width:30ch}
.hero .row{display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-top:22px}
.hero .mini{display:flex;gap:18px;margin-top:22px;flex-wrap:wrap;color:var(--muted);font-weight:700;font-size:.92rem}
.hero .mini b{color:var(--ink);font-family:var(--font-display);font-size:1.2rem;margin-right:4px}
.hero svg{width:100%;height:auto;max-width:380px;justify-self:center;display:block}
.sec-h{display:flex;justify-content:space-between;align-items:end;gap:12px;flex-wrap:wrap;margin-bottom:14px}
.sec-h h2{font-size:1.7rem}
.sec-h p{color:var(--muted);max-width:52ch}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px}
.card{background:var(--surface);border:2px solid var(--line);border-radius:20px;overflow:hidden;display:flex;flex-direction:column;min-width:0}
.thumb{height:118px;display:grid;place-items:center;position:relative;color:var(--on-accent)}
.thumb svg{width:64px;height:64px}
.fav{position:absolute;top:10px;right:10px;width:38px;height:38px;border-radius:50%;border:0;background:color-mix(in srgb,var(--surface) 85%,transparent);display:grid;place-items:center;color:var(--ink)}
.fav svg{width:20px;height:20px}
.fav[aria-pressed="true"]{color:var(--accent)}
.body{padding:14px 16px 16px;display:flex;flex-direction:column;gap:6px;flex:1}
.body h3{font-size:1.25rem}
.body p{color:var(--muted);font-size:.95rem}
.meta{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-top:auto;padding-top:10px}
.meta small{font-weight:800;color:var(--muted)}
.meta .btn{padding:8px 18px;font-size:.95rem}
.empty{border:2px dashed var(--line);border-radius:20px;padding:36px 20px;text-align:center;color:var(--muted)}
.empty h3{color:var(--ink);margin-bottom:6px}

.missions{display:grid;gap:14px}
.mission{display:grid;grid-template-columns:auto 1fr auto;gap:16px;align-items:center;background:var(--surface);border:2px solid var(--line);border-radius:20px;padding:16px 18px}
.mission .ck{width:44px;height:44px;border-radius:50%;border:3px solid var(--line);display:grid;place-items:center;font-weight:800}
.mission.done .ck{background:var(--mint);border-color:var(--mint);color:var(--on-accent)}
.mission h3{font-size:1.2rem}
.mission p{color:var(--muted);font-size:.95rem}
.streak{display:flex;gap:14px;flex-wrap:wrap}
.pill{background:var(--surface);border:2px solid var(--line);border-radius:999px;padding:6px 16px;font-weight:800}
.pill b{font-family:var(--font-display);color:var(--accent);margin-right:4px}

.tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:6px;margin-bottom:14px}
.tabs button{border:2px solid var(--line);background:var(--surface);border-radius:999px;padding:6px 16px;font-weight:800;white-space:nowrap}
.tabs button[aria-selected="true"]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.rank{background:var(--surface);border:2px solid var(--line);border-radius:20px;overflow:hidden}
.rank ol{list-style:none;margin:0;padding:0}
.rank li{display:grid;grid-template-columns:44px 1fr auto;align-items:center;gap:10px;padding:12px 18px;border-top:2px solid var(--line)}
.rank li:first-child{border-top:0}
.rank li.me{background:color-mix(in srgb,var(--sun) 28%,var(--surface))}
.rank .pos{font-family:var(--font-display);font-size:1.3rem;color:var(--muted)}
.rank li:nth-child(1) .pos{color:var(--accent)}
.rank .sc{font-family:var(--font-display);font-size:1.2rem;font-variant-numeric:tabular-nums}
.rank .tag{font-size:.7rem;font-weight:800;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);border:1px solid var(--line);border-radius:6px;padding:0 6px;margin-left:8px}
.namebox{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-top:14px;color:var(--muted);font-weight:700}
.namebox input{font:inherit;padding:8px 12px;border-radius:12px;border:2px solid var(--line);background:var(--surface);color:var(--ink);width:180px}

.modal{position:fixed;inset:0;z-index:50;background:rgba(8,10,28,.66);display:grid;place-items:center;
  padding:max(16px,env(safe-area-inset-top,0px)) max(16px,env(safe-area-inset-right,0px)) max(16px,env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px))}
.sheet{background:var(--surface);border-radius:24px;width:100%;max-width:520px;max-height:100%;overflow:auto;border:2px solid var(--line)}
.sheet header{position:static;display:flex;align-items:center;gap:12px;padding:12px 14px 12px 20px;border-bottom:2px solid var(--line);margin:0;background:var(--surface)}
.sheet header h2{font-size:1.3rem;flex:0 0 auto}
.sheet header .info{flex:1;text-align:right;color:var(--muted);font-weight:800;font-variant-numeric:tabular-nums}
.x{border:0;background:var(--bg);width:38px;height:38px;border-radius:50%;font-size:1.2rem;font-weight:800}
#root{position:relative;padding:16px}
.picker{display:flex;flex-direction:column;gap:14px}
.picker p{color:var(--muted)}
.lvls{display:grid;gap:10px}
.lvl{display:flex;justify-content:space-between;align-items:center;gap:12px;text-align:left;border:2px solid var(--line);background:var(--bg);border-radius:14px;padding:12px 16px}
.lvl:hover{border-color:var(--sky)}
.lvl strong{font-family:var(--font-display);font-size:1.15rem}
.lvl span{color:var(--muted);font-weight:700;font-size:.9rem}
.stage{display:flex;flex-direction:column;gap:12px;align-items:center}
canvas.cv{width:100%;max-width:420px;height:auto;border-radius:16px;border:2px solid var(--line);background:var(--surface);touch-action:none;display:block}
.hint{color:var(--muted);font-size:.9rem;text-align:center}
.dpad{display:grid;grid-template-columns:repeat(3,56px);grid-template-rows:repeat(2,56px);gap:6px}
.dpad button{border:2px solid var(--line);background:var(--bg);border-radius:14px;font-size:1.3rem;font-weight:800}
.dpad button:active{background:var(--sky);color:var(--on-accent)}
.dpad .u{grid-column:2}.dpad .l{grid-column:1;grid-row:2}.dpad .d{grid-column:2;grid-row:2}.dpad .r{grid-column:3;grid-row:2}
.mem{display:grid;gap:8px;width:100%}
.mem button{aspect-ratio:1;border-radius:14px;border:2px solid var(--line);background:var(--sky);color:var(--on-accent);font-size:clamp(1.3rem,6vw,2rem);font-weight:800}
.mem button.open,.mem button.done{background:var(--bg);color:var(--ink)}
.mem button.done{border-color:var(--mint);background:color-mix(in srgb,var(--mint) 22%,var(--surface))}
.pz{display:grid;gap:6px;width:100%;max-width:380px}
.pz button{aspect-ratio:1;border-radius:12px;border:2px solid var(--line);background:var(--sky);color:var(--on-accent);font-family:var(--font-display);font-size:1.6rem;font-weight:700}
.pz button.gap{visibility:hidden}
.arena{position:relative;width:100%;aspect-ratio:4/3;background:var(--bg);border:2px solid var(--line);border-radius:16px;overflow:hidden;touch-action:manipulation}
.target{position:absolute;border-radius:50%;border:0;background:var(--accent);box-shadow:0 0 0 6px color-mix(in srgb,var(--accent) 30%,transparent),inset 0 0 0 8px var(--surface)}
.result{position:absolute;inset:0;background:color-mix(in srgb,var(--surface) 93%,transparent);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;text-align:center;padding:20px;border-radius:0 0 22px 22px}
.result h3{font-size:1.8rem}
.result .score{font-family:var(--font-display);font-size:3.2rem;color:var(--accent);line-height:1}
.result ul{margin:0;padding:0;list-style:none;color:var(--mint);font-weight:800}
.result .row{display:flex;gap:10px;margin-top:8px;flex-wrap:wrap;justify-content:center}

.who{font-weight:800;color:var(--muted);white-space:nowrap}
.nome{max-width:420px;padding:28px 24px;display:flex;flex-direction:column;gap:12px;text-align:center}
.nome h2{font-size:1.6rem}
.nome p{color:var(--muted)}
.nome input{font:inherit;font-size:1.1rem;padding:12px 14px;border-radius:12px;border:2px solid var(--line);background:var(--bg);color:var(--ink);text-align:center;width:100%}
.nome .err{color:var(--accent);font-weight:800;min-height:1.5em}
.save{padding:8px 18px;font-size:.95rem;white-space:nowrap}
.aviso{max-width:420px;padding:32px 24px;text-align:center;display:flex;flex-direction:column;align-items:center;gap:14px}
.aviso h2{font-size:1.5rem}
.aviso p{font-family:var(--font-display);font-size:1.6rem;color:var(--accent)}
@media (max-width:760px){
  .hero{grid-template-columns:1fr}
  .hero svg{max-width:260px;order:-1}
  .mission{grid-template-columns:auto 1fr}
  .mission .btn{grid-column:1/-1}
}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="bar">
      <a class="logo" href="#inicio"><i></i>Hora de Jogar</a>
      <nav id="nav" aria-label="Seções"></nav>
      <span class="who" id="who"></span>
      <button class="btn alt save" id="save">Salvar progresso</button>
    </div>
  </header>
  <main id="main"></main>
</div>

<div class="modal" id="modal" hidden>
  <div class="sheet" role="dialog" aria-modal="true" aria-labelledby="mtitle">
    <header><h2 id="mtitle"></h2><span class="info" id="minfo"></span><button class="x" id="mclose" aria-label="Fechar">✕</button></header>
    <div id="root"></div>
  </div>
</div>

<div class="modal" id="nome" hidden>
  <form class="sheet nome" id="nomeForm" role="dialog" aria-modal="true" aria-labelledby="ntitle">
    <h2 id="ntitle">Escolha seu nome</h2>
    <p>Ele aparece no ranking. Cada nome só pode ser usado uma vez.</p>
    <input id="nomeIn" maxlength="14" autocomplete="off" placeholder="Seu nome" aria-label="Seu nome">
    <div class="err" id="nomeErr" role="alert"></div>
    <button class="btn" type="submit">Entrar</button>
  </form>
</div>

<div class="modal" id="aviso" hidden>
  <div class="sheet aviso" role="alertdialog" aria-modal="true" aria-labelledby="atitle">
    <h2 id="atitle">Exército Brasileiro de Combate · Aviso</h2>
    <p>Até mais, soldado</p>
    <button class="btn" id="aok">Ok</button>
  </div>
</div>

<script>
const $=s=>document.querySelector(s);
const css=n=>getComputedStyle(document.documentElement).getPropertyValue(n).trim();
const el=(t,c,h)=>{const e=document.createElement(t);if(c)e.className=c;if(h!=null)e.innerHTML=h;return e};
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
const today=()=>new Date().toLocaleDateString('sv');

/* ---------- estado salvo no navegador ---------- */
const KEY='hdj-v1';
let S={fav:[],scores:{},board:{},users:[],name:'',prog:{date:'',done:{}},days:[]};
try{const r=JSON.parse(localStorage.getItem(KEY)||'null');if(r)S=Object.assign(S,r)}catch(e){}
const persist=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
if(S.prog.date!==today()){S.prog={date:today(),done:{}}}
if(S.name==='Você')S.name='';
if(S.name&&!S.users.includes(S.name))S.users.push(S.name);
const best=id=>Math.max(0,...(S.scores[id]||[0]));

/* ---------- labirinto ---------- */
function genMaze(n){
  const cells=Array.from({length:n*n},()=>({w:[1,1,1,1]}));
  const seen=new Set([0]),st=[0];
  const dirs=[[0,-1,0,2],[1,0,1,3],[0,1,2,0],[-1,0,3,1]];
  while(st.length){
    const c=st[st.length-1],x=c%n,y=(c/n)|0;
    const o=dirs.filter(([dx,dy])=>{const nx=x+dx,ny=y+dy;return nx>=0&&ny>=0&&nx<n&&ny<n&&!seen.has(ny*n+nx)});
    if(!o.length){st.pop();continue}
    const [dx,dy,a,b]=o[Math.random()*o.length|0],nc=(y+dy)*n+x+dx;
    cells[c].w[a]=0;cells[nc].w[b]=0;seen.add(nc);st.push(nc);
  }
  return cells;
}
function dpad(cb){
  const d=el('div','dpad');
  [['u','▲',0],['l','◀',3],['d','▼',2],['r','▶',1]].forEach(([c,t,k])=>{
    const b=el('button',c,t);b.setAttribute('aria-label',['Cima','Direita','Baixo','Esquerda'][k]);
    b.onpointerdown=e=>{e.preventDefault();cb(k)};d.append(b)});
  return d;
}
const mazeGame=fog=>(root,lv,api)=>{
  const n=lv.n,S0=420,cs=S0/n,cells=genMaze(n);
  const cv=el('canvas','cv');cv.width=cv.height=S0;root.append(cv);
  root.append(dpad(k=>move(k)));
  root.append(el('p','hint',fog?'Está escuro: você só vê perto de você. A saída fica no canto inferior direito.':'Use as setas ou WASD. A saída é o quadrado vermelho.'));
  const ctx=cv.getContext('2d');let px=0,py=0,done=false;const seen=new Set([0]);const t0=performance.now();
  function move(d){
    if(done||cells[py*n+px].w[d])return;
    if(d===0)py--;if(d===1)px++;if(d===2)py++;if(d===3)px--;
    seen.add(py*n+px);draw();
    if(px===n-1&&py===n-1){done=true;api.end(Math.round(left()*10+n*10),true)}
  }
  const left=()=>Math.max(0,lv.time-(performance.now()-t0)/1000);
  function draw(){
    ctx.fillStyle=css('--surface');ctx.fillRect(0,0,S0,S0);
    ctx.fillStyle=css('--accent');ctx.fillRect((n-1)*cs+cs*.2,(n-1)*cs+cs*.2,cs*.6,cs*.6);
    ctx.strokeStyle=css('--ink');ctx.lineWidth=3;ctx.lineCap='round';ctx.beginPath();
    cells.forEach((c,i)=>{const x=(i%n)*cs,y=((i/n)|0)*cs;
      if(c.w[0]){ctx.moveTo(x,y);ctx.lineTo(x+cs,y)}
      if(c.w[1]){ctx.moveTo(x+cs,y);ctx.lineTo(x+cs,y+cs)}
      if(c.w[2]){ctx.moveTo(x,y+cs);ctx.lineTo(x+cs,y+cs)}
      if(c.w[3]){ctx.moveTo(x,y);ctx.lineTo(x,y+cs)}});
    ctx.stroke();
    const cx=px*cs+cs/2,cy=py*cs+cs/2;
    if(fog){
      ctx.beginPath();ctx.rect(0,0,S0,S0);ctx.arc(cx,cy,cs*2.3,0,7);ctx.fillStyle=css('--fog');ctx.fill('evenodd');
      ctx.fillStyle=css('--sky');ctx.globalAlpha=.4;
      seen.forEach(i=>{ctx.beginPath();ctx.arc((i%n)*cs+cs/2,((i/n)|0)*cs+cs/2,cs*.12,0,7);ctx.fill()});ctx.globalAlpha=1;
    }
    ctx.fillStyle=css('--sky');ctx.beginPath();ctx.arc(cx,cy,cs*.3,0,7);ctx.fill();
    ctx.strokeStyle=css('--surface');ctx.lineWidth=2;ctx.stroke();
  }
  const keys={ArrowUp:0,w:0,ArrowRight:1,d:1,ArrowDown:2,s:2,ArrowLeft:3,a:3};
  const kd=e=>{const k=keys[e.key];if(k!==undefined){e.preventDefault();move(k)}};
  addEventListener('keydown',kd);
  const iv=setInterval(()=>{if(done)return;const l=left();api.info('Tempo '+Math.ceil(l)+'s');if(l<=0){done=true;api.end(0,false,'O tempo acabou!')}},100);
  draw();api.info('Tempo '+lv.time+'s');
  return()=>{done=true;clearInterval(iv);removeEventListener('keydown',kd)};
};

/* ---------- desvio ---------- */
function dodgeGame(root,lv,api){
  const W=360,H=480,pw=40,ph=22,py=H-46;
  const cv=el('canvas','cv');cv.width=W;cv.height=H;root.append(cv);
  root.append(el('p','hint','Arraste o dedo ou o mouse sobre a tela, ou use as setas, para desviar dos blocos.'));
  const ctx=cv.getContext('2d');
  let x=W/2,tx=x,t=0,obs=[],sp=.4,done=false,last=performance.now(),raf;const k={};
  const pm=e=>{const r=cv.getBoundingClientRect();tx=clamp((e.clientX-r.left)/r.width*W,pw/2,W-pw/2)};
  cv.addEventListener('pointermove',pm);cv.addEventListener('pointerdown',pm);
  const kd=e=>{if(e.key==='ArrowLeft'||e.key==='a'){k.l=1;e.preventDefault()}if(e.key==='ArrowRight'||e.key==='d'){k.r=1;e.preventDefault()}};
  const ku=e=>{if(e.key==='ArrowLeft'||e.key==='a')k.l=0;if(e.key==='ArrowRight'||e.key==='d')k.r=0};
  addEventListener('keydown',kd);addEventListener('keyup',ku);
  function frame(now){
    if(done)return;
    const dt=Math.min(.05,(now-last)/1000);last=now;t+=dt;
    if(k.l)tx-=430*dt;if(k.r)tx+=430*dt;tx=clamp(tx,pw/2,W-pw/2);x+=(tx-x)*Math.min(1,dt*18);
    sp-=dt;
    if(sp<=0){const w=26+Math.random()*54;obs.push({x:Math.random()*(W-w),y:-30,w,h:20+Math.random()*16,v:lv.v*(1+t/70)*(.85+Math.random()*.4)});sp=Math.max(.2,lv.gap-t*.006)*(.7+Math.random()*.6)}
    obs.forEach(o=>o.y+=o.v*dt);obs=obs.filter(o=>o.y<H+40);
    ctx.fillStyle=css('--surface');ctx.fillRect(0,0,W,H);
    ctx.fillStyle=css('--bg');for(let i=0;i<6;i++)ctx.fillRect(0,((i*90+t*lv.v*.5)%(H+90))-90,W,36);
    ctx.fillStyle=css('--accent');obs.forEach(o=>{ctx.beginPath();ctx.roundRect(o.x,o.y,o.w,o.h,6);ctx.fill()});
    ctx.fillStyle=css('--sky');ctx.beginPath();ctx.moveTo(x,py-6);ctx.lineTo(x+pw/2,py+ph);ctx.lineTo(x-pw/2,py+ph);ctx.closePath();ctx.fill();
    api.info(Math.floor(t*10)+' pontos');
    if(obs.some(o=>x-pw/2+6<o.x+o.w&&x+pw/2-6>o.x&&py+2<o.y+o.h&&py+ph>o.y)){done=true;api.end(Math.floor(t*10),false,'Você foi atingido!');return}
    raf=requestAnimationFrame(frame);
  }
  raf=requestAnimationFrame(frame);
  return()=>{done=true;cancelAnimationFrame(raf);removeEventListener('keydown',kd);removeEventListener('keyup',ku)};
}

/* ---------- corrida (parkour) ---------- */
function runGame(root,lv,api){
  const W=560,H=240,gy=196,ps=30,px=70;
  const cv=el('canvas','cv');cv.width=W;cv.height=H;cv.style.maxWidth='560px';root.append(cv);
  const jb=el('button','btn big','Pular');root.append(jb);
  root.append(el('p','hint','Toque na tela, no botão, ou use espaço e seta para cima.'));
  const ctx=cv.getContext('2d');
  let y=gy-ps,vy=0,dist=0,sp=lv.s,obs=[],gap=300,done=false,last=performance.now(),raf;
  const jump=()=>{if(y>=gy-ps-1)vy=-660};
  cv.addEventListener('pointerdown',jump);jb.addEventListener('pointerdown',e=>{e.preventDefault();jump()});
  const kd=e=>{if(e.key===' '||e.key==='ArrowUp'||e.key==='w'){e.preventDefault();jump()}};
  addEventListener('keydown',kd);
  function frame(now){
    if(done)return;
    const dt=Math.min(.05,(now-last)/1000);last=now;
    vy+=1900*dt;y+=vy*dt;if(y>gy-ps){y=gy-ps;vy=0}
    sp+=6*dt;dist+=sp*dt;gap-=sp*dt;
    if(gap<=0){obs.push({x:W+10,w:22+Math.random()*26,h:24+Math.random()*38});gap=240+Math.random()*190+sp*.25}
    obs.forEach(o=>o.x-=sp*dt);obs=obs.filter(o=>o.x+o.w>-10);
    ctx.fillStyle=css('--surface');ctx.fillRect(0,0,W,H);
    ctx.fillStyle=css('--bg');
    for(let i=0;i<5;i++){const bx=((i*170-dist*.3)%(W+170)+W+170)%(W+170)-100;ctx.beginPath();ctx.roundRect(bx,50+(i%3)*28,90,16,8);ctx.fill()}
    ctx.fillStyle=css('--ink');ctx.fillRect(0,gy,W,4);
    ctx.fillStyle=css('--sun');for(let i=0;i<14;i++){const gx=((i*50-dist)%(W+50)+W+50)%(W+50)-20;ctx.fillRect(gx,gy+16,24,5)}
    ctx.fillStyle=css('--accent');obs.forEach(o=>{ctx.beginPath();ctx.roundRect(o.x,gy-o.h,o.w,o.h,5);ctx.fill()});
    ctx.fillStyle=css('--sky');ctx.beginPath();ctx.roundRect(px,y,ps,ps,8);ctx.fill();
    ctx.fillStyle=css('--surface');ctx.fillRect(px+18,y+8,5,5);
    const m=Math.floor(dist/12);api.info(m+' m');
    if(obs.some(o=>px+ps-4>o.x&&px+4<o.x+o.w&&y+ps-3>gy-o.h)){done=true;api.end(m,false,'Você tropeçou!');return}
    raf=requestAnimationFrame(frame);
  }
  raf=requestAnimationFrame(frame);
  return()=>{done=true;cancelAnimationFrame(raf);removeEventListener('keydown',kd)};
}

/* ---------- memória ---------- */
function memGame(root,lv,api){
  const syms=['🚀','🐙','🍉','🎈','🦊','🌵','🎲','🐝','🍄','⚡','🪁','🐳'];
  const deck=shuffle([...syms.slice(0,lv.p),...syms.slice(0,lv.p)]);
  const g=el('div','mem');g.style.gridTemplateColumns=`repeat(${lv.c},1fr)`;root.append(g);
  let open=[],moves=0,found=0,lock=false,t0=null,done=false;
  const secs=()=>t0?Math.floor((performance.now()-t0)/1000):0;
  const upd=()=>api.info(`${moves} jogadas · ${secs()}s`);
  const iv=setInterval(()=>{if(!done)upd()},500);
  const btns=deck.map((s,i)=>{
    const b=el('button','','?');b.setAttribute('aria-label','Carta fechada');
    b.onclick=()=>{
      if(lock||b.classList.contains('open')||b.classList.contains('done'))return;
      if(!t0)t0=performance.now();
      b.classList.add('open');b.textContent=s;b.setAttribute('aria-label','Carta '+s);open.push(i);
      if(open.length===2){
        moves++;upd();const[a,c]=open;
        if(deck[a]===deck[c]){btns[a].className=btns[c].className='done';open=[];found++;
          if(found===lv.p){done=true;api.end(Math.max(50,Math.round(lv.p*80+400-moves*8-secs()*4)),true)}}
        else{lock=true;setTimeout(()=>{[a,c].forEach(j=>{btns[j].className='';btns[j].textContent='?'});open=[];lock=false},700)}
      }
    };
    g.append(b);return b;
  });
  api.info('0 jogadas');
  return()=>{done=true;clearInterval(iv)};
}

/* ---------- quebra-cabeça deslizante ---------- */
function puzzleGame(root,lv,api){
  const n=lv.n,N=n*n;let tiles=[...Array(N).keys()].map(i=>(i+1)%N);let e=N-1;
  const adj=(a,b)=>Math.abs((a%n)-(b%n))+Math.abs(((a/n)|0)-((b/n)|0))===1;
  for(let i=0;i<260;i++){const o=tiles.map((_,j)=>j).filter(j=>adj(j,e));const j=o[Math.random()*o.length|0];[tiles[e],tiles[j]]=[tiles[j],tiles[e]];e=j}
  const g=el('div','pz');g.style.gridTemplateColumns=`repeat(${n},1fr)`;root.append(g);
  root.append(el('p','hint','Toque numa peça ao lado do espaço vazio para movê-la. Deixe os números em ordem.'));
  let moves=0,t0=null,done=false;
  const secs=()=>t0?Math.floor((performance.now()-t0)/1000):0;
  const iv=setInterval(()=>{if(!done)api.info(`${moves} jogadas · ${secs()}s`)},500);
  function draw(){
    g.innerHTML='';
    tiles.forEach((v,i)=>{const b=el('button',v?'':'gap',v||'');b.disabled=!v;if(v)b.setAttribute('aria-label','Peça '+v);
      b.onclick=()=>{
        if(done||!adj(i,e))return;if(!t0)t0=performance.now();
        [tiles[i],tiles[e]]=[tiles[e],tiles[i]];e=i;moves++;draw();
        if(tiles.every((x,j)=>x===(j+1)%N)){done=true;api.end(Math.max(50,Math.round((1000-moves*6-secs()*3)*lv.f)),true)}};
      g.append(b)});
  }
  draw();api.info('0 jogadas');
  return()=>{done=true;clearInterval(iv)};
}

/* ---------- alvos (desafio de tempo) ---------- */
function targetGame(root,lv,api){
  const a=el('div','arena');root.append(a);
  root.append(el('p','hint','Acerte o alvo o máximo de vezes em 20 segundos. Cada clique fora tira 5 pontos.'));
  const t=el('button','target');t.style.width=t.style.height=lv.size+'px';t.setAttribute('aria-label','Alvo');a.append(t);
  let hits=0,miss=0,done=false;const t0=performance.now();let mv;
  const place=()=>{t.style.left=`calc((100% - ${lv.size}px) * ${Math.random()})`;t.style.top=`calc((100% - ${lv.size}px) * ${Math.random()})`;clearInterval(mv);mv=setInterval(place,lv.mv)};
  const score=()=>Math.max(0,hits*10-miss*5);
  t.onpointerdown=e=>{e.stopPropagation();if(done)return;hits++;place()};
  a.onpointerdown=()=>{if(!done)miss++};
  const iv=setInterval(()=>{
    const l=20-(performance.now()-t0)/1000;api.info(`${score()} pts · ${Math.max(0,Math.ceil(l))}s`);
    if(l<=0){done=true;t.remove();api.end(score(),true,`${hits} acertos, ${miss} erros`)}},100);
  place();api.info('0 pts · 20s');
  return()=>{done=true;clearInterval(iv);clearInterval(mv)};
}

/* ---------- catálogo ---------- */
const ICON={
  memoria:'<svg viewBox="0 0 64 64" fill="currentColor"><rect x="6" y="6" width="23" height="23" rx="6"/><rect x="35" y="6" width="23" height="23" rx="6" opacity=".45"/><rect x="6" y="35" width="23" height="23" rx="6" opacity=".45"/><rect x="35" y="35" width="23" height="23" rx="6"/></svg>',
  puzzle:'<svg viewBox="0 0 64 64" fill="currentColor"><rect x="5" y="5" width="16" height="16" rx="4"/><rect x="24" y="5" width="16" height="16" rx="4"/><rect x="43" y="5" width="16" height="16" rx="4"/><rect x="5" y="24" width="16" height="16" rx="4"/><rect x="24" y="24" width="16" height="16" rx="4" opacity=".4"/><rect x="43" y="24" width="16" height="16" rx="4"/><rect x="5" y="43" width="16" height="16" rx="4"/><rect x="24" y="43" width="16" height="16" rx="4"/></svg>',
  alvos:'<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="6"><circle cx="32" cy="32" r="26"/><circle cx="32" cy="32" r="14"/><circle cx="32" cy="32" r="2" fill="currentColor"/></svg>',
  desvio:'<svg viewBox="0 0 64 64" fill="currentColor"><rect x="6" y="4" width="26" height="14" rx="4" opacity=".5"/><rect x="36" y="18" width="22" height="14" rx="4" opacity=".5"/><path d="M26 56l-9-16h18z"/></svg>',
  labirinto:'<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"><path d="M8 8h48v48H16V20h32v24H28V32"/></svg>',
  corrida:'<svg viewBox="0 0 64 64" fill="currentColor"><rect x="4" y="50" width="56" height="6" rx="3"/><rect x="40" y="32" width="14" height="18" rx="3" opacity=".5"/><rect x="12" y="14" width="16" height="16" rx="5"/></svg>',
  exploracao:'<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"><circle cx="32" cy="32" r="12"/><path d="M32 4v8M32 52v8M4 32h8M52 32h8M12 12l6 6M46 46l6 6M52 12l-6 6M18 46l-6 6"/></svg>'
};
const GAMES=[
  {id:'memoria',name:'Memória',cat:'rapidos',color:'--sky',desc:'Vire as cartas e encontre todos os pares com poucas jogadas.',how:'Encontre todos os pares. Menos jogadas e menos tempo dão mais pontos.',fn:memGame,
   levels:[{k:'Fácil',d:'6 pares',p:6,c:4},{k:'Médio',d:'8 pares',p:8,c:4},{k:'Difícil',d:'12 pares',p:12,c:6}]},
  {id:'puzzle',name:'Quebra-cabeça',cat:'rapidos',color:'--mint',desc:'Deslize as peças até deixar os números em ordem.',how:'Coloque os números em ordem crescente com o menor número de jogadas.',fn:puzzleGame,
   levels:[{k:'Fácil',d:'3×3',n:3,f:1},{k:'Difícil',d:'4×4',n:4,f:1.4}]},
  {id:'alvos',name:'Alvos Relâmpago',cat:'rapidos',color:'--sun',desc:'Vinte segundos para acertar o maior número de alvos.',how:'Você tem 20 segundos. O alvo muda de lugar sozinho se você demorar.',fn:targetGame,
   levels:[{k:'Fácil',d:'alvo grande',size:72,mv:1500},{k:'Médio',d:'alvo médio',size:54,mv:1100},{k:'Difícil',d:'alvo pequeno',size:40,mv:800}]},
  {id:'desvio',name:'Chuva de Blocos',cat:'rapidos',color:'--accent',desc:'Blocos caem cada vez mais rápido. Quanto tempo você aguenta?',how:'Desvie dos blocos. Cada segundo vivo vale 10 pontos.',fn:dodgeGame,
   levels:[{k:'Fácil',d:'velocidade baixa',v:150,gap:.75},{k:'Médio',d:'velocidade média',v:210,gap:.6},{k:'Difícil',d:'velocidade alta',v:280,gap:.48}]},
  {id:'labirinto',name:'Labirinto',cat:'aventura',color:'--sky',desc:'Chegue à saída antes que o relógio zere. Cada partida tem um mapa novo.',how:'Chegue ao quadrado vermelho antes do tempo acabar. Sobrar tempo dá mais pontos.',fn:mazeGame(false),
   levels:[{k:'Fácil',d:'8×8 · 60 s',n:8,time:60},{k:'Médio',d:'12×12 · 75 s',n:12,time:75},{k:'Difícil',d:'16×16 · 90 s',n:16,time:90}]},
  {id:'corrida',name:'Corrida',cat:'aventura',color:'--accent',desc:'Pule os obstáculos num percurso que acelera sem parar.',how:'Pule para passar pelos blocos. Cada metro percorrido vale 1 ponto.',fn:runGame,
   levels:[{k:'Fácil',d:'ritmo calmo',s:250},{k:'Médio',d:'ritmo rápido',s:320},{k:'Difícil',d:'ritmo veloz',s:390}]},
  {id:'exploracao',name:'Labirinto no Escuro',cat:'aventura',color:'--mint',desc:'Explore um mapa às escuras e lembre por onde já passou.',how:'Só dá para ver perto de você. A saída fica no canto inferior direito.',fn:mazeGame(true),
   levels:[{k:'Fácil',d:'8×8 · 90 s',n:8,time:90},{k:'Médio',d:'10×10 · 100 s',n:10,time:100},{k:'Difícil',d:'12×12 · 110 s',n:12,time:110}]}
];
const G=id=>GAMES.find(g=>g.id===id);

/* ---------- missões diárias ---------- */
function missions(){
  const day=Math.floor(new Date(today()+'T12:00:00').getTime()/864e5);
  const q=['memoria','puzzle','alvos','desvio'][day%4];
  return [
    {id:'m1',title:'Passe de fase',desc:'Escape de um labirinto em qualquer nível.',game:'labirinto',test:(g,s,w)=>g==='labirinto'&&w},
    {id:'m2',title:'Bata seu recorde',desc:`Supere o seu melhor placar em ${G(q).name}.`,game:q,test:(g,s,w,prev)=>g===q&&s>prev},
    {id:'m3',title:'Sobrevivente',desc:'Faça 250 pontos na Chuva de Blocos.',game:'desvio',test:(g,s)=>g==='desvio'&&s>=250}
  ];
}
function streak(){
  const d=new Set(S.days),k=x=>x.toLocaleDateString('sv');const c=new Date();let n=0;
  if(!d.has(k(c)))c.setDate(c.getDate()-1);
  while(d.has(k(c))){n++;c.setDate(c.getDate()-1)}return n;
}

/* ---------- partida ---------- */
const modal=$('#modal'),root=$('#root');let cur=null;
function closeGame(){if(cur){cur.cleanup();cur=null}modal.hidden=true;root.innerHTML='';render()}
$('#mclose').onclick=closeGame;
modal.addEventListener('pointerdown',e=>{if(e.target===modal)closeGame()});
addEventListener('keydown',e=>{if(e.key==='Escape'&&!modal.hidden)closeGame()});
function play(g,li){
  if(cur){cur.cleanup();cur=null}
  modal.hidden=false;$('#mtitle').textContent=g.name;$('#minfo').textContent='';
  if(li!==undefined)return start(g,li);
  root.innerHTML='';const p=el('div','picker');p.append(el('p','',g.how));
  const row=el('div','lvls');
  g.levels.forEach((lv,i)=>{const b=el('button','lvl',`<strong>${lv.k}</strong><span>${lv.d}</span>`);b.onclick=()=>start(g,i);row.append(b)});
  p.append(row);const bs=best(g.id);if(bs)p.append(el('p','',`Seu recorde: <b>${bs}</b> pontos`));
  root.append(p);row.firstChild.focus();
}
function start(g,i){
  root.innerHTML='';const stage=el('div','stage');root.append(stage);$('#minfo').textContent='';
  let finished=false;
  const api={info:t=>{$('#minfo').textContent=t},end:(score,won,note)=>{if(finished)return;finished=true;finish(g,i,score,won,note)}};
  cur={g,i,cleanup:()=>{}};
  cur.cleanup=g.fn(stage,g.levels[i],api)||(()=>{});
}
function finish(g,i,score,won,note){
  cur.cleanup();
  const prev=best(g.id);
  if(score>0){(S.scores[g.id]=S.scores[g.id]||[]).push(score);S.scores[g.id].sort((a,b)=>b-a);S.scores[g.id].length=Math.min(10,S.scores[g.id].length)}
  let entry=null;
  if(score>0){(S.board[g.id]=S.board[g.id]||[]).push(entry={n:S.name||'Jogador',s:score})}
  const got=[];
  missions().forEach(m=>{if(!S.prog.done[m.id]&&m.test(g.id,score,won,prev)){S.prog.done[m.id]=true;got.push(m.title);if(!S.days.includes(today()))S.days.push(today())}});
  persist();
  const rec=score>prev&&score>0;
  const r=el('div','result');
  r.innerHTML=`<h3>${won?'Muito bem!':'Fim de jogo'}</h3>${note?`<p class="hint">${note}</p>`:''}<div class="score">${score}</div><p>${rec?'Novo recorde!':'Seu recorde: '+Math.max(prev,score)}</p>${got.length?`<ul>${got.map(t=>`<li>Missão cumprida: ${t}</li>`).join('')}</ul>`:''}`;
  const row=el('div','row');
  const again=el('button','btn','Jogar de novo');again.onclick=()=>play(g,i);
  const lv=el('button','btn alt','Trocar nível');lv.onclick=()=>play(g);
  const cl=el('button','btn alt','Fechar');cl.onclick=closeGame;
  row.append(again,lv,cl);r.append(row);root.append(r);again.focus();
}

/* ---------- telas ---------- */
const main=$('#main');
const heart=on=>`<svg viewBox="0 0 24 24" fill="${on?'currentColor':'none'}" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round"><path d="M12 21s-7-4.5-9.3-9A5.2 5.2 0 0 1 12 6.6 5.2 5.2 0 0 1 21.3 12C19 16.5 12 21 12 21z"/></svg>`;
function card(g){
  const c=el('article','card');const on=S.fav.includes(g.id);
  c.innerHTML=`<div class="thumb" style="background:var(${g.color})">${ICON[g.id]}<button class="fav" aria-pressed="${on}" aria-label="${on?'Remover dos favoritos':'Guardar nos favoritos'}">${heart(on)}</button></div>
  <div class="body"><h3>${g.name}</h3><p>${g.desc}</p><div class="meta"><small>${best(g.id)?'Recorde '+best(g.id):g.levels.length+' níveis'}</small><button class="btn play">Jogar</button></div></div>`;
  c.querySelector('.play').onclick=()=>play(g);
  c.querySelector('.fav').onclick=()=>{S.fav=on?S.fav.filter(x=>x!==g.id):[...S.fav,g.id];persist();render()};
  return c;
}
function head(t,p){return `<div class="sec-h"><div><h2>${t}</h2>${p?`<p>${p}</p>`:''}</div></div>`}
function heroMaze(){
  const n=7,c=genMaze(n),s=44;let d='';
  c.forEach((q,i)=>{const x=(i%n)*s,y=((i/n)|0)*s;
    if(q.w[0])d+=`M${x} ${y}h${s}`;if(q.w[1])d+=`M${x+s} ${y}v${s}`;if(q.w[2])d+=`M${x} ${y+s}h${s}`;if(q.w[3])d+=`M${x} ${y}v${s}`});
  return `<svg viewBox="-8 -8 ${n*s+16} ${n*s+16}" role="img" aria-label="Desenho de um labirinto com um jogador e a saída"><path d="${d}" fill="none" stroke="var(--ink)" stroke-width="5" stroke-linecap="round"/><rect x="${(n-1)*s+10}" y="${(n-1)*s+10}" width="${s-20}" height="${s-20}" rx="5" fill="var(--accent)"/><circle cx="${s/2}" cy="${s/2}" r="12" fill="var(--sky)" stroke="var(--surface)" stroke-width="3"/></svg>`;
}
const views={
  inicio(){
    const done=Object.keys(S.prog.done).length;
    main.innerHTML=`<section class="hero"><div><span class="eyebrow">Jogo do dia</span><h1>Desafio do Labirinto</h1><p class="lead">Encontre a saída antes que o tempo acabe!</p>
      <div class="row"><button class="btn big" id="go">Jogar agora</button><button class="btn alt" id="lv">Escolher nível</button></div>
      <div class="mini"><span><b>${best('labirinto')||'—'}</b>seu recorde</span><span><b>${done}/3</b>missões de hoje</span></div></div>${heroMaze()}</section>
      <section><div class="sec-h"><h2>Mais jogos</h2></div><div class="grid" id="g"></div></section>`;
    const lab=G('labirinto');$('#go').onclick=()=>play(lab,1);$('#lv').onclick=()=>play(lab);
    ['memoria','corrida','exploracao'].forEach(id=>$('#g').append(card(G(id))));
  },
  rapidos(){
    main.innerHTML=`<section>${head('Jogos rápidos','Partidas de um ou dois minutos: memória, tempo, quebra-cabeças e desvio de obstáculos.')}<div class="grid" id="g"></div></section>`;
    GAMES.filter(g=>g.cat==='rapidos').forEach(g=>$('#g').append(card(g)));
  },
  aventura(){
    main.innerHTML=`<section>${head('Jogos de aventura','Labirintos, parkour e exploração. Cada jogo tem três níveis de dificuldade.')}<div class="grid" id="g"></div></section>`;
    GAMES.filter(g=>g.cat==='aventura').forEach(g=>$('#g').append(card(g)));
  },
  desafio(){
    const ms=missions(),st=streak();
    main.innerHTML=`<section>${head('Modo desafio','Três missões novas por dia. Complete pelo menos uma para manter a sequência.')}
      <div class="streak"><span class="pill"><b>${st}</b>${st===1?'dia':'dias'} seguidos</span><span class="pill"><b>${Object.keys(S.prog.done).length}/3</b>missões de hoje</span></div></section>
      <section class="missions" id="m"></section>`;
    ms.forEach(m=>{const ok=S.prog.done[m.id];const d=el('div','mission'+(ok?' done':''));
      d.innerHTML=`<div class="ck">${ok?'✓':''}</div><div><h3>${m.title}</h3><p>${m.desc}</p></div>`;
      const b=el('button','btn'+(ok?' alt':''),ok?'Jogar de novo':'Jogar');b.onclick=()=>play(G(m.game));d.append(b);$('#m').append(d)});
  },
  favoritos(){
    main.innerHTML=`<section>${head('Favoritos','Os jogos que você guardou com o coração.')}<div class="grid" id="g"></div></section>`;
    const f=GAMES.filter(g=>S.fav.includes(g.id));
    if(!f.length)$('#g').outerHTML=`<div class="empty"><h3>Nenhum favorito ainda</h3><p>Toque no coração de um jogo para guardá-lo aqui.</p></div>`;
    else f.forEach(g=>$('#g').append(card(g)));
  },
  ranking(){
    const sel=views.sel||'memoria';
    main.innerHTML=`<section>${head('Ranking','As melhores pontuações de cada jogo.')}<div class="tabs" role="tablist" id="t"></div><div class="rank"><ol id="r"></ol></div>
      <p class="hint" style="text-align:left;margin-top:10px">O ranking fica salvo neste navegador. Quem passa a pontuação de outro jogador assume o lugar dele.</p></section>`;
    GAMES.forEach(g=>{const b=el('button','',g.name);b.setAttribute('role','tab');b.setAttribute('aria-selected',g.id===sel);b.onclick=()=>{views.sel=g.id;views.ranking()};$('#t').append(b)});
    const m=new Map();
    (S.board[sel]||[]).forEach(e=>{const k=e.n.trim().toLowerCase();if(!m.has(k)||m.get(k).s<e.s)m.set(k,e)});
    const rows=[...m.values()].sort((a,b)=>b.s-a.s).slice(0,10);
    if(!rows.length)$('#r').append(el('li','',`<span></span><span>Ninguém no ranking ainda. Jogue e seja o primeiro!</span><span></span>`));
    rows.forEach((r,i)=>$('#r').append(el('li','',`<span class="pos">${i+1}</span><span>${r.n.replace(/</g,'&lt;')}</span><span class="sc">${r.s}</span>`)));
  }
};
const nomeM=$('#nome'),nomeIn=$('#nomeIn'),nomeErr=$('#nomeErr');
const norm=x=>x.trim().toLowerCase();
function pedeNome(){nomeM.hidden=false;nomeIn.value='';nomeErr.textContent='';nomeIn.focus()}
$('#nomeForm').onsubmit=e=>{
  e.preventDefault();const v=nomeIn.value.trim().replace(/\s+/g,' ');
  if(v.length<2){nomeErr.textContent='Escolha um nome com pelo menos 2 letras.';return}
  if(S.users.some(u=>norm(u)===norm(v))){nomeErr.textContent='Esse nome já está em uso. Escolha outro.';nomeIn.focus();return}
  S.users.push(v);S.name=v;persist();nomeM.hidden=true;$('#who').textContent=v;render();
};
const aviso=$('#aviso');
$('#save').onclick=()=>{persist();if(cur){cur.cleanup();cur=null}modal.hidden=true;root.innerHTML='';aviso.hidden=false;$('#aok').focus()};
const fechaAviso=()=>{aviso.hidden=true;render()};
$('#aok').onclick=fechaAviso;
aviso.addEventListener('pointerdown',e=>{if(e.target===aviso)fechaAviso()});
addEventListener('keydown',e=>{if(e.key==='Escape'&&!aviso.hidden)fechaAviso()});
const NAV=[['inicio','Início'],['rapidos','Jogos rápidos'],['aventura','Aventura'],['desafio','Modo desafio'],['favoritos','Favoritos'],['ranking','Ranking']];
function route(){const h=location.hash.slice(1);return views[h]&&h!=='sel'?h:'inicio'}
function render(){
  const r=route();
  $('#nav').innerHTML=NAV.map(([k,t])=>`<a href="#${k}"${k===r?' aria-current="page"':''}>${t}${k==='favoritos'&&S.fav.length?`<span class="n">${S.fav.length}</span>`:''}</a>`).join('');
  views[r]();
}
addEventListener('hashchange',()=>{if(!modal.hidden){if(cur){cur.cleanup();cur=null}modal.hidden=true;root.innerHTML=''}render();scrollTo(0,0)});
render();
if(!S.name)pedeNome();else $('#who').textContent=S.name;
</script>
</body>
</html>
