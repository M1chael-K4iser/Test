<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#050814" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>BLUE LOCK — Ego Strike</title>
  <link rel="manifest" href="manifest.json" />
  <link rel="icon" href="icon.svg" />
  <style>
    :root {
      --bg: #050814;
      --panel: #0c1224;
      --line: #1c2a4a;
      --cyan: #00e5ff;
      --cyan-dim: #00b8d4;
      --gold: #ffd166;
      --red: #ff3b5c;
      --white: #f4f7ff;
      --muted: #8aa0c8;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; }
    html, body {
      margin: 0; height: 100%; overflow: hidden;
      background: var(--bg);
      color: var(--white);
      font-family: "Segoe UI", system-ui, sans-serif;
      touch-action: none;
    }
    #app { position: fixed; inset: 0; display: flex; flex-direction: column; }
    canvas { display: block; width: 100%; height: 100%; }
    .screen {
      position: absolute; inset: 0; display: none; flex-direction: column;
      align-items: center; justify-content: center; padding: 24px 18px;
      background: radial-gradient(ellipse at 50% 0%, #10204a 0%, #050814 55%);
      z-index: 5;
    }
    .screen.active { display: flex; }
    .logo {
      font-weight: 900; letter-spacing: 6px; font-size: clamp(28px, 8vw, 48px);
      color: var(--cyan); text-shadow: 0 0 18px #00e5ff88, 0 0 40px #0066ff44;
      margin: 0;
    }
    .sub {
      letter-spacing: 8px; font-size: 12px; color: var(--muted); margin: 6px 0 22px;
      text-transform: uppercase;
    }
    .quote {
      max-width: 340px; text-align: center; color: var(--muted); font-style: italic;
      font-size: 14px; line-height: 1.5; margin-bottom: 28px;
    }
    .btn {
      width: min(320px, 92%); border: 1px solid var(--cyan);
      background: linear-gradient(180deg, #0d2a44, #071220);
      color: var(--cyan); font-weight: 800; letter-spacing: 2px;
      padding: 14px 16px; margin: 8px 0; border-radius: 10px; font-size: 15px;
      cursor: pointer; text-transform: uppercase;
      box-shadow: 0 0 16px #00e5ff22;
    }
    .btn:active { transform: scale(0.98); background: #0a3a58; }
    .btn.gold { border-color: var(--gold); color: var(--gold); }
    .chars {
      display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
      width: min(420px, 96%); margin: 10px 0 16px;
    }
    .card {
      border: 1px solid var(--line); background: #0a1428; border-radius: 12px;
      padding: 12px 10px; text-align: center; cursor: pointer;
    }
    .card.sel { border-color: var(--cyan); box-shadow: 0 0 14px #00e5ff44; }
    .avatar {
      width: 64px; height: 64px; margin: 0 auto 8px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-weight: 900; font-size: 22px; color: #041018;
    }
    .cname { font-weight: 800; font-size: 14px; }
    .cstat { font-size: 11px; color: var(--muted); margin-top: 4px; }
    .hud {
      position: absolute; left: 0; right: 0; top: 0; z-index: 4;
      padding: calc(10px + env(safe-area-inset-top)) 12px 0;
      pointer-events: none;
    }
    .hud-row { display: flex; justify-content: space-between; align-items: flex-start; }
    .statbox {
      background: #050814cc; border: 1px solid var(--line); border-radius: 10px;
      padding: 8px 10px; min-width: 88px;
    }
    .label { font-size: 10px; color: var(--muted); letter-spacing: 1px; }
    .val { font-size: 18px; font-weight: 800; color: var(--cyan); }
    .ego {
      margin-top: 8px; height: 8px; background: #122; border-radius: 8px; overflow: hidden;
      border: 1px solid #234;
    }
    .ego > i { display: block; height: 100%; width: 0%; background: linear-gradient(90deg, var(--cyan), #7af); }
    .hint {
      position: absolute; bottom: calc(18px + env(safe-area-inset-bottom)); left: 0; right: 0;
      text-align: center; color: var(--muted); font-size: 13px; z-index: 4;
      pointer-events: none; text-shadow: 0 2px 8px #000;
    }
    .pause {
      pointer-events: auto; width: 40px; height: 40px; border-radius: 10px;
      border: 1px solid var(--line); background: #050814cc; color: var(--white);
      font-size: 18px;
    }
    .overlay-msg {
      position: absolute; inset: 0; display: none; align-items: center; justify-content: center;
      z-index: 6; background: #050814aa; flex-direction: column; text-align: center; padding: 20px;
    }
    .overlay-msg.show { display: flex; }
    .big { font-size: 36px; font-weight: 900; letter-spacing: 3px; }
    .goal { color: var(--cyan); text-shadow: 0 0 24px #00e5ff; }
    .miss { color: var(--red); }
  </style>
</head>
<body>
  <div id="app">
    <canvas id="c"></canvas>

    <div class="hud" id="hud" style="display:none">
      <div class="hud-row">
        <div class="statbox">
          <div class="label">GOLS</div>
          <div class="val" id="score">0</div>
        </div>
        <button class="pause" id="btnPause">❚❚</button>
        <div class="statbox" style="text-align:right">
          <div class="label">TEMPO</div>
          <div class="val" id="time">60</div>
        </div>
      </div>
      <div class="statbox" style="margin-top:8px; width:100%">
        <div class="label">EGO — <span id="egoTxt">0</span>%</div>
        <div class="ego"><i id="egoBar"></i></div>
      </div>
    </div>
    <div class="hint" id="hint" style="display:none">Deslize para chutar • segure mais para mais força</div>

    <div class="screen active" id="sMenu">
      <p class="logo">BLUE LOCK</p>
      <p class="sub">Ego Strike</p>
      <p class="quote">“Para se tornar o melhor atacante do mundo, você precisa ser o maior egoísta.”</p>
      <button class="btn gold" id="btnPlay">Entrar no Blue Lock</button>
      <button class="btn" id="btnHow">Como jogar</button>
    </div>

    <div class="screen" id="sHow">
      <p class="logo" style="font-size:26px">TREINO</p>
      <p class="quote" style="text-align:left">
        1. Escolha seu atacante.<br/>
        2. Deslize o dedo na bola para mirar e chutar.<br/>
        3. Quanto mais longo o gesto, mais forte o chute.<br/>
        4. Faça gols para aumentar o EGO.<br/>
        5. O goleiro reage. Seja imprevisível.
      </p>
      <button class="btn" id="btnHowBack">Voltar</button>
    </div>

    <div class="screen" id="sChar">
      <p class="logo" style="font-size:24px">ESCOLHA SEU EGO</p>
      <p class="sub">Striker</p>
      <div class="chars" id="chars"></div>
      <button class="btn gold" id="btnStart">Iniciar treino</button>
      <button class="btn" id="btnCharBack">Voltar</button>
    </div>

    <div class="screen" id="sPause">
      <p class="logo" style="font-size:28px">PAUSA</p>
      <button class="btn gold" id="btnResume">Continuar</button>
      <button class="btn" id="btnQuit">Sair do campo</button>
    </div>

    <div class="screen" id="sEnd">
      <p class="logo" style="font-size:26px" id="endTitle">FIM DO TREINO</p>
      <p class="quote" id="endQuote"></p>
      <div class="statbox" style="margin-bottom:16px; text-align:center; min-width:200px">
        <div class="label">GOLS / EGO</div>
        <div class="val" id="endStats">0 / 0%</div>
      </div>
      <button class="btn gold" id="btnAgain">Outro round</button>
      <button class="btn" id="btnMenu">Menu</button>
    </div>

    <div class="overlay-msg" id="flash">
      <div class="big" id="flashTxt">GOL</div>
    </div>
  </div>

<script>
const CHARACTERS = [
  { id:"isagi", name:"Yoichi Isagi", short:"ISAGI", color:"#3ec6ff", letter:"伊",
    power:0.78, curve:0.55, lock:0.9, desc:"Visão espacial • finalização" },
  { id:"bachira", name:"Meguru Bachira", short:"BACHIRA", color:"#ffe566", letter:"蜂",
    power:0.7, curve:0.95, lock:0.72, desc:"Drible monstro • efeito" },
  { id:"kunigami", name:"Rensuke Kunigami", short:"KUNIGAMI", color:"#ff8a3d", letter:"国",
    power:1.0, curve:0.25, lock:0.62, desc:"Chute destroçador" },
  { id:"chigiri", name:"Hyoma Chigiri", short:"CHIGIRI", color:"#ff4d6d", letter:"千",
    power:0.82, curve:0.45, lock:0.8, desc:"Velocidade • explosão" }
];

const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");
let W = 0, H = 0, dpr = 1;

const state = {
  screen: "menu",
  char: CHARACTERS[0],
  running: false,
  paused: false,
  score: 0,
  shots: 0,
  ego: 0,
  time: 60,
  last: 0,
  ball: null,
  gk: { x: 0.5, vx: 0, dive: 0, dir: 0 },
  pointer: null,
  trail: [],
  particles: [],
  goalFlash: 0,
  fieldPulse: 0
};

function resize() {
  dpr = Math.min(window.devicePixelRatio || 1, 2);
  W = window.innerWidth;
  H = window.innerHeight;
  canvas.width = Math.floor(W * dpr);
  canvas.height = Math.floor(H * dpr);
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}
window.addEventListener("resize", resize);
resize();

function show(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
  const el = document.getElementById(id);
  if (el) el.classList.add("active");
}

function renderChars() {
  const box = document.getElementById("chars");
  box.innerHTML = "";
  CHARACTERS.forEach((ch, i) => {
    const d = document.createElement("div");
    d.className = "card" + (state.char.id === ch.id ? " sel" : "");
    d.innerHTML = `<div class="avatar" style="background:${ch.color}">${ch.letter}</div>
      <div class="cname">${ch.short}</div>
      <div class="cstat">${ch.desc}</div>`;
    d.onclick = () => { state.char = ch; renderChars(); };
    box.appendChild(d);
  });
}
renderChars();

document.getElementById("btnPlay").onclick = () => { show("sChar"); };
document.getElementById("btnHow").onclick = () => { show("sHow"); };
document.getElementById("btnHowBack").onclick = () => { show("sMenu"); };
document.getElementById("btnCharBack").onclick = () => { show("sMenu"); };
document.getElementById("btnStart").onclick = startGame;
document.getElementById("btnPause").onclick = () => {
  if (!state.running) return;
  state.paused = true;
  show("sPause");
};
document.getElementById("btnResume").onclick = () => {
  state.paused = false;
  show("");
  document.getElementById("hud").style.display = "block";
  document.getElementById("hint").style.display = "block";
};
document.getElementById("btnQuit").onclick = () => endGame(false);
document.getElementById("btnAgain").onclick = startGame;
document.getElementById("btnMenu").onclick = () => {
  state.running = false;
  show("sMenu");
  document.getElementById("hud").style.display = "none";
  document.getElementById("hint").style.display = "none";
};

function resetBall() {
  state.ball = {
    x: W * 0.5,
    y: H * 0.78,
    r: Math.max(12, Math.min(W, H) * 0.028),
    vx: 0, vy: 0, z: 0, vz: 0,
    flying: false, spinning: 0, spin: 0
  };
  state.gk.dive = 0;
  state.gk.dir = 0;
  state.pointer = null;
  state.trail = [];
}

function startGame() {
  state.running = true;
  state.paused = false;
  state.score = 0;
  state.shots = 0;
  state.ego = 0;
  state.time = 60;
  state.gk = { x: 0.5, vx: 0.18, dive: 0, dir: 0 };
  state.particles = [];
  resetBall();
  show("");
  document.getElementById("hud").style.display = "block";
  document.getElementById("hint").style.display = "block";
  updateHud();
}

function updateHud() {
  document.getElementById("score").textContent = state.score;
  document.getElementById("time").textContent = Math.max(0, Math.ceil(state.time));
  document.getElementById("egoTxt").textContent = Math.floor(state.ego);
  document.getElementById("egoBar").style.width = Math.min(100, state.ego) + "%";
}

function endGame() {
  state.running = false;
  state.paused = false;
  document.getElementById("hud").style.display = "none";
  document.getElementById("hint").style.display = "none";
  const ego = Math.floor(state.ego);
  let title = "ELIMINADO";
  let q = "Sem ego, sem gol. Volte e prove que merece ficar.";
  if (state.score >= 8 || ego >= 80) {
    title = "FLOW";
    q = "Você enxergou o gol antes da bola sair. Isso é Blue Lock.";
  } else if (state.score >= 5 || ego >= 50) {
    title = "SOBREVIVEU";
    q = "Ainda não é o melhor do mundo. Mas o predador acordou.";
  }
  document.getElementById("endTitle").textContent = title;
  document.getElementById("endQuote").textContent = "“" + q + "”";
  document.getElementById("endStats").textContent = state.score + " gols  •  " + ego + "% ego";
  show("sEnd");
}

function flash(text, cls) {
  const o = document.getElementById("flash");
  const t = document.getElementById("flashTxt");
  t.textContent = text;
  t.className = "big " + (cls || "");
  o.classList.add("show");
  setTimeout(() => o.classList.remove("show"), 650);
}

function goalRect() {
  const gw = Math.min(W * 0.72, 420);
  const gh = Math.min(H * 0.22, 150);
  const x = (W - gw) / 2;
  const y = H * 0.14;
  return { x, y, w: gw, h: gh };
}

function addParticles(x, y, color, n) {
  for (let i = 0; i < n; i++) {
    const a = Math.random() * Math.PI * 2;
    const s = 40 + Math.random() * 180;
    state.particles.push({
      x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s,
      life: 0.45 + Math.random() * 0.4, t: 0, color, r: 2 + Math.random() * 3
    });
  }
}

/* input */
function pos(e) {
  const t = e.touches ? e.touches[0] : e;
  return { x: t.clientX, y: t.clientY };
}
function nearBall(p) {
  const b = state.ball;
  if (!b || b.flying) return false;
  const dx = p.x - b.x, dy = p.y - b.y;
  return dx*dx + dy*dy < (b.r * 4.2) * (b.r * 4.2);
}

canvas.addEventListener("pointerdown", e => {
  if (!state.running || state.paused) return;
  const p = pos(e);
  if (nearBall(p)) state.pointer = { x: p.x, y: p.y, sx: p.x, sy: p.y };
});
canvas.addEventListener("pointermove", e => {
  if (!state.pointer) return;
  const p = pos(e);
  state.pointer.x = p.x; state.pointer.y = p.y;
});
function shoot() {
  if (!state.pointer || !state.ball || state.ball.flying) { state.pointer = null; return; }
  const b = state.ball;
  const p = state.pointer;
  let dx = p.x - p.sx;
  let dy = p.y - p.sy;
  // expect swipe upward (negative dy)
  const dist = Math.hypot(dx, dy);
  if (dist < 18) { state.pointer = null; return; }
  const ch = state.char;
  const power = Math.min(1, dist / (H * 0.38)) * ch.power;
  // invert so swipe up goes up
  let vx = (dx / dist) * power * 520;
  let vy = (dy / dist) * power * 780;
  if (vy > -120) vy = -120 - power * 200;
  // curve from horizontal component + character
  const spin = (dx / 80) * ch.curve * 220;
  b.vx = vx + (Math.random() - 0.5) * 20;
  b.vy = vy;
  b.spin = spin;
  b.flying = true;
  b.z = 0;
  b.vz = power * 180;
  state.shots++;
  state.pointer = null;
  // GK reaction
  const g = goalRect();
  const predictX = W/2 + vx * 0.55;
  const target = (predictX - g.x) / g.w;
  state.gk.dir = Math.max(-1, Math.min(1, (target - state.gk.x) * 2.2));
  state.gk.dive = 0.15 + Math.random() * 0.12;
}
window.addEventListener("pointerup", shoot);
window.addEventListener("pointercancel", () => state.pointer = null);

function update(dt) {
  if (!state.running || state.paused) return;
  state.time -= dt;
  if (state.time <= 0) { endGame(); return; }

  // GK idle movement
  const gk = state.gk;
  if (gk.dive > 0) {
    gk.dive -= dt;
    gk.x += gk.dir * dt * 1.35;
  } else if (!state.ball.flying) {
    gk.x += Math.sin(performance.now() / 420) * 0.0025;
    gk.x += (0.5 - gk.x) * dt * 0.6;
  }
  gk.x = Math.max(0.16, Math.min(0.84, gk.x));

  const b = state.ball;
  if (b.flying) {
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.vy += 980 * dt * 0.55; // gravity
    b.vx += b.spin * dt * 0.9;
    b.spin *= (1 - dt * 1.6);
    b.z += b.vz * dt;
    b.vz -= 420 * dt;
    if (b.z < 0) b.z = 0;
    state.trail.push({ x: b.x, y: b.y, z: b.z, t: 1 });
    if (state.trail.length > 14) state.trail.shift();

    const g = goalRect();
    const inGoalX = b.x > g.x + 8 && b.x < g.x + g.w - 8;
    const inGoalY = b.y < g.y + g.h && b.y > g.y - 10;
    const nearLine = b.y < g.y + g.h + 8;

    if (nearLine && inGoalX) {
      // GK collision
      const gkx = g.x + gk.x * g.w;
      const gky = g.y + g.h * 0.62;
      const reach = 38 + Math.abs(gk.dir) * 28 + (gk.dive > 0 ? 22 : 8);
      const distGK = Math.hypot(b.x - gkx, b.y - gky);
      if (distGK < reach && b.z < 55) {
        // save
        addParticles(b.x, b.y, "#ffffff", 16);
        flash("DEFENDEU", "miss");
        state.ego = Math.max(0, state.ego - 4);
        resetBall();
        updateHud();
        return;
      }
    }

    if (b.y < g.y + 6 && inGoalX && b.z < 70) {
      // GOAL
      state.score++;
      const add = 10 + Math.min(8, state.score);
      state.ego = Math.min(100, state.ego + add);
      state.goalFlash = 1;
      addParticles(b.x, b.y, state.char.color, 28);
      flash("GOL", "goal");
      resetBall();
      updateHud();
      return;
    }

    if (b.y < g.y - 30 || b.x < -40 || b.x > W + 40 || b.y > H + 40) {
      flash("FORA", "miss");
      state.ego = Math.max(0, state.ego - 3);
      resetBall();
      updateHud();
      return;
    }
  }

  state.particles.forEach(p => {
    p.t += dt;
    p.x += p.vx * dt;
    p.y += p.vy * dt;
    p.vy += 40 * dt;
  });
  state.particles = state.particles.filter(p => p.t < p.life);
  state.trail.forEach(t => t.t -= dt * 2.2);
  state.trail = state.trail.filter(t => t.t > 0);
  if (state.goalFlash > 0) state.goalFlash -= dt * 1.8;
  updateHud();
}

function drawField() {
  const g = ctx;
  g.fillStyle = "#07140c";
  g.fillRect(0, 0, W, H);
  // turf stripes
  const stripes = 10;
  for (let i = 0; i < stripes; i++) {
    g.fillStyle = i % 2 ? "#0b1c12" : "#082210";
    g.fillRect(0, (H / stripes) * i, W, H / stripes + 1);
  }
  // vignette
  const vg = g.createRadialGradient(W/2, H*0.45, 40, W/2, H*0.5, Math.max(W,H)*0.75);
  vg.addColorStop(0, "rgba(0,0,0,0)");
  vg.addColorStop(1, "rgba(0,0,0,0.55)");
  g.fillStyle = vg;
  g.fillRect(0,0,W,H);

  const goal = goalRect();
  // penalty box
  g.strokeStyle = "rgba(255,255,255,0.28)";
  g.lineWidth = 2;
  const boxW = goal.w * 1.18;
  const boxX = (W - boxW) / 2;
  g.strokeRect(boxX, goal.y + goal.h, boxW, H * 0.28);

  // goal frame
  g.strokeStyle = state.goalFlash > 0 ? "#00e5ff" : "#e8eef8";
  g.lineWidth = 6;
  g.beginPath();
  g.moveTo(goal.x, goal.y + goal.h);
  g.lineTo(goal.x, goal.y);
  g.lineTo(goal.x + goal.w, goal.y);
  g.lineTo(goal.x + goal.w, goal.y + goal.h);
  g.stroke();
  // net
  g.strokeStyle = "rgba(200,220,255,0.16)";
  g.lineWidth = 1;
  for (let i = 1; i < 8; i++) {
    const x = goal.x + (goal.w / 8) * i;
    g.beginPath(); g.moveTo(x, goal.y); g.lineTo(x, goal.y + goal.h); g.stroke();
  }
  for (let i = 1; i < 5; i++) {
    const y = goal.y + (goal.h / 5) * i;
    g.beginPath(); g.moveTo(goal.x, y); g.lineTo(goal.x + goal.w, y); g.stroke();
  }

  // center mark near ball start
  g.strokeStyle = "rgba(255,255,255,0.2)";
  g.beginPath();
  g.arc(W/2, H*0.78, 28, 0, Math.PI*2);
  g.stroke();
}

function drawGK() {
  const goal = goalRect();
  const gk = state.gk;
  const x = goal.x + gk.x * goal.w;
  const y = goal.y + goal.h * 0.62;
  const dive = gk.dive > 0 ? gk.dir * 18 : 0;
  ctx.save();
  ctx.translate(x + dive, y);
  ctx.rotate(gk.dive > 0 ? gk.dir * 0.45 : 0);
  // body
  ctx.fillStyle = "#111827";
  ctx.fillRect(-14, -28, 28, 36);
  ctx.fillStyle = "#f4c7a5";
  ctx.beginPath(); ctx.arc(0, -38, 10, 0, Math.PI*2); ctx.fill();
  ctx.fillStyle = "#00e5ff";
  ctx.fillRect(-16, -8, 32, 8);
  // gloves
  ctx.fillStyle = "#ffd166";
  ctx.beginPath(); ctx.arc(-20, -6, 7, 0, Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(20, -6, 7, 0, Math.PI*2); ctx.fill();
  ctx.restore();
}

function drawBall() {
  const b = state.ball;
  if (!b) return;
  // shadow
  ctx.fillStyle = "rgba(0,0,0,0.35)";
  ctx.beginPath();
  ctx.ellipse(b.x, b.y + 10 + b.z * 0.15, b.r * 0.9, b.r * 0.35, 0, 0, Math.PI*2);
  ctx.fill();

  state.trail.forEach(t => {
    ctx.fillStyle = `rgba(0,229,255,${t.t * 0.35})`;
    ctx.beginPath();
    ctx.arc(t.x, t.y, b.r * 0.45 * t.t, 0, Math.PI*2);
    ctx.fill();
  });

  const lift = -b.z * 0.25;
  ctx.save();
  ctx.translate(b.x, b.y + lift);
  const grd = ctx.createRadialGradient(-4, -5, 2, 0, 0, b.r);
  grd.addColorStop(0, "#ffffff");
  grd.addColorStop(1, "#c9d0d8");
  ctx.fillStyle = grd;
  ctx.beginPath(); ctx.arc(0, 0, b.r, 0, Math.PI*2); ctx.fill();
  ctx.strokeStyle = "#222";
  ctx.lineWidth = 1.4;
  ctx.beginPath(); ctx.arc(0, 0, b.r * 0.35, 0, Math.PI*2); ctx.stroke();
  ctx.beginPath();
  for (let i = 0; i < 5; i++) {
    const a = (i / 5) * Math.PI * 2 + b.spin * 0.01;
    ctx.moveTo(Math.cos(a)*b.r*0.35, Math.sin(a)*b.r*0.35);
    ctx.lineTo(Math.cos(a)*b.r*0.92, Math.sin(a)*b.r*0.92);
  }
  ctx.stroke();
  ctx.restore();

  if (state.pointer && !b.flying) {
    const p = state.pointer;
    ctx.strokeStyle = "rgba(0,229,255,0.7)";
    ctx.lineWidth = 3;
    ctx.setLineDash([6, 6]);
    ctx.beginPath();
    ctx.moveTo(b.x, b.y);
    const ax = b.x + (p.x - p.sx);
    const ay = b.y + (p.y - p.sy);
    ctx.lineTo(ax, ay);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.fillStyle = "#00e5ff";
    ctx.beginPath(); ctx.arc(ax, ay, 5, 0, Math.PI*2); ctx.fill();
  }
}

function drawParticles() {
  state.particles.forEach(p => {
    const a = 1 - p.t / p.life;
    ctx.fillStyle = p.color;
    ctx.globalAlpha = a;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI*2); ctx.fill();
    ctx.globalAlpha = 1;
  });
}

function drawIdle() {
  // decorative field even on menus
  drawField();
  ctx.fillStyle = "rgba(5,8,20,0.35)";
  ctx.fillRect(0,0,W,H);
}

function loop(ts) {
  const dt = Math.min(0.033, (ts - (state.last || ts)) / 1000);
  state.last = ts;
  if (state.running && !state.paused) update(dt);
  if (state.running) {
    drawField();
    drawGK();
    drawParticles();
    drawBall();
    // player silhouette
    if (state.ball && !state.ball.flying) {
      const ch = state.char;
      ctx.fillStyle = ch.color;
      ctx.globalAlpha = 0.9;
      ctx.beginPath();
      ctx.ellipse(W/2, H*0.92, 22, 10, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.globalAlpha = 1;
      ctx.fillStyle = "#0b1220";
      ctx.fillRect(W/2 - 11, H*0.82, 22, 36);
      ctx.fillStyle = "#f4c7a5";
      ctx.beginPath(); ctx.arc(W/2, H*0.80, 9, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = ch.color;
      ctx.font = "bold 11px sans-serif";
      ctx.textAlign = "center";
      ctx.fillText(ch.short, W/2, H*0.975);
    }
  } else {
    drawIdle();
  }
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("sw.js").catch(() => {});
}
</script>
</body>
</html>
<img width="1080" height="2340" alt="1000356521" src="https://github.com/user-attachments/assets/2a412fbd-1e1e-435c-8176-6e21f1de1257" />
<img width="150" height="150" alt="1000360544" src="https://github.com/user-attachments/assets/1099500f-e4a9-48f1-b9c5-7cdc1383ab5b" />
