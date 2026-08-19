# English-day-agoust-2026
 This is a website where various contestants will compete for prizes—which they can win by accumulating points on the site. Enjoy and learn!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SCIENCE CHALLENGE</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0b0f1e;
    --bg2:#111834;
    --panel:#151d3d;
    --line:rgba(140,170,255,.18);
    --text:#eef1ff;
    --dim:#8f9ac2;
    --easy:#3ee08c;
    --easy-dim:#123a29;
    --med:#ffc857;
    --med-dim:#3a2e0f;
    --hard:#ff5d7a;
    --hard-dim:#3a1420;
    --cyan:#5ad8ff;
    --violet:#a48cff;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;height:100%;}
  body{
    background:
      radial-gradient(circle at 15% 10%, rgba(90,216,255,.10), transparent 40%),
      radial-gradient(circle at 85% 90%, rgba(164,140,255,.10), transparent 40%),
      var(--bg);
    color:var(--text);
    font-family:'Space Grotesk',sans-serif;
    min-height:100vh;
    overflow-x:hidden;
  }
  .mono{font-family:'JetBrains Mono',monospace;}
  /* ---------- background grid ---------- */
  .grid-overlay{
    position:fixed; inset:0; pointer-events:none; z-index:0;
    background-image:
      linear-gradient(var(--line) 1px, transparent 1px),
      linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size:44px 44px;
    opacity:.35;
    mask-image: radial-gradient(circle at 50% 20%, black, transparent 75%);
  }
  /* ---------- header / HUD ---------- */
  .hud{
    position:sticky; top:0; z-index:50;
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 22px;
    background:rgba(11,15,30,.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  .brand{display:flex; align-items:center; gap:10px; cursor:pointer;}
  .brand .dot{width:12px;height:12px;border-radius:50%;background:var(--cyan);box-shadow:0 0 14px var(--cyan);}
  .brand span{font-weight:700; letter-spacing:.5px; font-size:1.05rem;}
  .brand small{display:block; color:var(--dim); font-size:.62rem; letter-spacing:2px; font-weight:500;}
  .hud-right{display:flex; align-items:center; gap:12px;}
  .score-pill{
    display:flex; align-items:center; gap:8px;
    background:var(--panel); border:1px solid var(--line); border-radius:999px;
    padding:8px 16px; position:relative;
  }
  .score-pill .n{font-family:'JetBrains Mono',monospace; font-weight:700; font-size:1.1rem; color:var(--cyan);}
  .score-pill .l{font-size:.65rem; color:var(--dim); letter-spacing:1.5px;}
  .float-pts{
    position:absolute; top:-6px; right:8px; font-family:'JetBrains Mono',monospace;
    font-weight:700; font-size:.85rem; color:var(--easy);
    animation:floatUp 1.1s ease forwards; pointer-events:none;
  }
  @keyframes floatUp{ 0%{opacity:0; transform:translateY(0);} 15%{opacity:1;} 100%{opacity:0; transform:translateY(-26px);} }
  .home-btn{
    background:transparent; border:1px solid var(--line); color:var(--text);
    border-radius:10px; padding:9px 14px; font-family:inherit; font-size:.8rem; font-weight:600;
    cursor:pointer; letter-spacing:.5px; display:flex; align-items:center; gap:6px;
    transition:.15s;
  }
  .home-btn:hover{border-color:var(--cyan); color:var(--cyan);}
  /* ---------- layout ---------- */
  main{position:relative; z-index:1; max-width:980px; margin:0 auto; padding:34px 20px 70px;}
  .screen{display:none; animation:fade .35s ease;}
  .screen.active{display:block;}
  @keyframes fade{from{opacity:0; transform:translateY(6px);} to{opacity:1; transform:translateY(0);}}
  h1{font-size:2.2rem; margin:0 0 6px; letter-spacing:-.5px;}
  .eyebrow{font-family:'JetBrains Mono',monospace; color:var(--cyan); font-size:.72rem; letter-spacing:3px; font-weight:600; margin-bottom:10px; text-transform:uppercase;}
  .lede{color:var(--dim); font-size:1rem; max-width:560px; line-height:1.5; margin-bottom:30px;}
  /* ---------- home ---------- */
  .hero{text-align:center; padding:36px 0 40px;}
  .hero .badge{
    display:inline-flex; align-items:center; gap:8px; background:var(--panel); border:1px solid var(--line);
    border-radius:999px; padding:6px 16px; font-family:'JetBrains Mono',monospace; font-size:.7rem; letter-spacing:2px; color:var(--violet); margin-bottom:22px;
  }
  .hero h1{font-size:3rem;}
  .hero .slogan{color:var(--dim); font-family:'JetBrains Mono',monospace; font-size:.95rem; letter-spacing:1px; margin-top:8px;}
  .home-grid{display:grid; grid-template-columns:repeat(2,1fr); gap:16px; margin-top:36px;}
  @media(max-width:640px){.home-grid{grid-template-columns:1fr;} .hero h1{font-size:2.2rem;}}
  .home-card{
    background:var(--panel); border:1px solid var(--line); border-radius:18px; padding:26px 22px;
    text-align:left; cursor:pointer; transition:.18s; position:relative; overflow:hidden;
  }
  .home-card:hover{transform:translateY(-3px); border-color:var(--cyan); box-shadow:0 10px 30px rgba(90,216,255,.12);}
  .home-card .ico{font-size:1.9rem; margin-bottom:12px; display:block;}
  .home-card h3{margin:0 0 6px; font-size:1.15rem;}
  .home-card p{margin:0; color:var(--dim); font-size:.85rem; line-height:1.4;}
  .home-card .arrow{position:absolute; right:20px; top:24px; color:var(--dim); font-size:1.2rem;}
  /* ---------- generic button ---------- */
  .btn{
    font-family:inherit; font-weight:600; font-size:.85rem; letter-spacing:.3px;
    border-radius:12px; padding:13px 20px; border:1px solid var(--line); background:var(--panel); color:var(--text);
    cursor:pointer; transition:.15s;
  }
  .btn:hover{border-color:var(--cyan); color:var(--cyan);}
  .btn:disabled{opacity:.4; cursor:not-allowed;}
  .btn-block{width:100%;}
  /* ---------- level select ---------- */
  .levels{display:grid; grid-template-columns:repeat(3,1fr); gap:16px;}
  @media(max-width:640px){.levels{grid-template-columns:1fr;}}
  .level-card{border-radius:18px; padding:26px 20px; cursor:pointer; border:1px solid; transition:.18s; text-align:left;}
  .level-card:hover{transform:translateY(-3px);}
  .level-card .tag{font-family:'JetBrains Mono',monospace; font-size:.65rem; letter-spacing:2px; opacity:.85;}
  .level-card h3{font-size:1.4rem; margin:8px 0 4px;}
  .level-card .pts{font-family:'JetBrains Mono',monospace; font-size:.8rem; opacity:.85;}
  .lvl-1{background:var(--easy-dim); border-color:rgba(62,224,140,.4); color:var(--easy);}
  .lvl-2{background:var(--med-dim); border-color:rgba(255,200,87,.4); color:var(--med);}
  .lvl-3{background:var(--hard-dim); border-color:rgba(255,93,122,.4); color:var(--hard);}
  /* ---------- question grid ---------- */
  .qgrid{display:grid; grid-template-columns:repeat(5,1fr); gap:10px;}
  @media(max-width:640px){.qgrid{grid-template-columns:repeat(4,1fr);}}
  .qnum{
    aspect-ratio:1; border-radius:12px; display:flex; align-items:center; justify-content:center;
    font-family:'JetBrains Mono',monospace; font-weight:700; font-size:1rem; cursor:pointer; border:1px solid var(--line);
    background:var(--panel); color:var(--text); transition:.15s;
  }
  .qnum:hover{border-color:var(--cyan); color:var(--cyan);}
  .qnum.done{opacity:.45;}
  /* ---------- question detail ---------- */
  .qcard{background:var(--panel); border:1px solid var(--line); border-radius:20px; padding:30px 28px;}
  .qcard .lvl-chip{display:inline-block; font-family:'JetBrains Mono',monospace; font-size:.65rem; letter-spacing:2px; padding:5px 12px; border-radius:999px; margin-bottom:16px;}
  .qcard h2{font-size:1.45rem; line-height:1.4; margin:0 0 22px;}
  .reveal-box{border-radius:14px; padding:16px 18px; margin-top:14px; font-size:.95rem; line-height:1.5; display:none; border:1px solid var(--line);}
  .reveal-box.show{display:block; animation:fade .3s ease;}
  .reveal-box.answer{background:var(--easy-dim); border-color:rgba(62,224,140,.4);}
  .reveal-box.hint{background:rgba(255,200,87,.08); border-color:rgba(255,200,87,.3);}
  .reveal-box.trans{background:rgba(164,140,255,.1); border-color:rgba(164,140,255,.35);}
  .reveal-box .lbl{font-family:'JetBrains Mono',monospace; font-size:.65rem; letter-spacing:2px; color:var(--dim); display:block; margin-bottom:6px;}
  .qactions{display:flex; flex-wrap:wrap; gap:10px; margin-top:22px;}
  .correct-btn{background:linear-gradient(120deg,var(--easy),#2bb873); color:#062015; border:none;}
  .correct-btn:hover{color:#062015; filter:brightness(1.08);}
  /* ---------- facts ---------- */
  .fact-progress{font-family:'JetBrains Mono',monospace; font-size:.75rem; color:var(--dim); margin-bottom:16px;}
  .numgrid{display:grid; grid-template-columns:repeat(5,1fr); gap:10px;}
  @media(max-width:640px){.numgrid{grid-template-columns:repeat(4,1fr);}}
  .numcell{aspect-ratio:1; border-radius:12px; display:flex; align-items:center; justify-content:center; font-family:'JetBrains Mono',monospace; font-weight:700; cursor:pointer; background:var(--panel); border:1px solid var(--line); transition:.15s;}
  .numcell:hover{border-color:var(--violet); color:var(--violet);}
  .numcell.seen{background:rgba(164,140,255,.12); border-color:rgba(164,140,255,.4); color:var(--violet);}
  .fact-card{background:var(--panel); border:1px solid var(--line); border-radius:20px; padding:32px 28px; text-align:center;}
  .fact-card .num{font-family:'JetBrains Mono',monospace; color:var(--violet); font-size:.75rem; letter-spacing:2px; margin-bottom:14px;}
  .fact-card h2{font-size:1.5rem; line-height:1.4; margin:0 0 16px;}
  .fact-card p{color:var(--dim); line-height:1.6; margin:0 0 22px;}
  /* ---------- experiments ---------- */
  .expgrid{display:grid; grid-template-columns:repeat(2,1fr); gap:16px;}
  @media(max-width:640px){.expgrid{grid-template-columns:1fr;}}
  .exp-card{background:var(--panel); border:1px solid var(--line); border-radius:18px; padding:24px 22px; cursor:pointer; transition:.18s;}
  .exp-card:hover{transform:translateY(-3px); border-color:var(--cyan);}
  .exp-card .who{font-family:'JetBrains Mono',monospace; font-size:.65rem; letter-spacing:2px; color:var(--cyan); margin-bottom:8px;}
  .exp-card h3{margin:0 0 6px; font-size:1.2rem;}
  .exp-card p{margin:0; color:var(--dim); font-size:.85rem;}
  .steps{display:flex; gap:8px; margin-bottom:24px; flex-wrap:wrap;}
  .step-pill{font-family:'JetBrains Mono',monospace; font-size:.68rem; letter-spacing:1.5px; padding:7px 13px; border-radius:999px; border:1px solid var(--line); color:var(--dim);}
  .step-pill.active{border-color:var(--cyan); color:var(--cyan); background:rgba(90,216,255,.08);}
  .stage-card{background:var(--panel); border:1px solid var(--line); border-radius:20px; padding:34px 28px; min-height:180px;}
  .stage-card .stage-lbl{font-family:'JetBrains Mono',monospace; font-size:.7rem; letter-spacing:2px; color:var(--cyan); margin-bottom:14px;}
  .stage-card p{font-size:1.15rem; line-height:1.6; margin:0;}
  .stage-nav{display:flex; justify-content:space-between; margin-top:24px;}
  /* ---------- prizes ---------- */
  .prize-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:14px;}
  @media(max-width:760px){.prize-grid{grid-template-columns:repeat(2,1fr);}}
  .prize-card{background:var(--panel); border:1px solid var(--line); border-radius:18px; padding:22px 16px; text-align:center;}
  .prize-card.unlocked{border-color:rgba(62,224,140,.5); background:var(--easy-dim);}
  .prize-card .cost{font-family:'JetBrains Mono',monospace; font-weight:700; font-size:1.4rem; color:var(--cyan);}
  .prize-card.unlocked .cost{color:var(--easy);}
  .prize-card .pname{font-weight:600; margin:8px 0 4px; font-size:.9rem;}
  .prize-card .pdesc{font-size:.72rem; color:var(--dim);}
  .prize-card .lockchip{margin-top:10px; font-family:'JetBrains Mono',monospace; font-size:.6rem; letter-spacing:1px; color:var(--dim);}
  .prize-card.unlocked .lockchip{color:var(--easy);}
  .rules-strip{background:var(--panel); border:1px solid var(--line); border-radius:16px; padding:20px 22px; margin-top:26px; font-size:.85rem; color:var(--dim); line-height:1.7;}
  .rules-strip b{color:var(--text);}
</style>
</head>
<body>
<div class="grid-overlay"></div>

<div class="hud">
  <div class="brand" onclick="goHome()">
    <div class="dot"></div>
    <div>
      <span>SCIENCE CHALLENGE</span>
      <small>THINK · PREDICT · DISCOVER · WIN</small>
    </div>
  </div>
  <div class="hud-right">
    <div class="score-pill" id="scorePill">
      <span class="l">SCORE</span><span class="n mono" id="scoreVal">0</span>
    </div>
    <button class="home-btn" onclick="goHome()">⌂ HOME</button>
    <button class="home-btn" id="resetBtn" onclick="resetGame()">🔄 New Visitor</button>
  </div>
</div>

<main>

  <!-- HOME -->
  <section class="screen active" id="screen-home">
    <div class="hero">
      <div class="badge">● LIVE AT ENGLISH DAY</div>
      <h1>Welcome to the<br>Science Challenge</h1>
      <div class="slogan">"Think. Predict. Discover. Win."</div>
    </div>
    <div class="home-grid">
      <div class="home-card" onclick="showScreen('screen-quiz-levels')">
        <span class="ico">🧪</span>
        <h3>Science Quiz</h3>
        <p>60 questions · 3 levels · earn points for every correct answer.</p>
        <span class="arrow">→</span>
      </div>
      <div class="home-card" onclick="showScreen('screen-facts-grid')">
        <span class="ico">✨</span>
        <h3>Amazing Facts</h3>
        <p>20 things you didn't know one minute ago.</p>
        <span class="arrow">→</span>
      </div>
      <div class="home-card" onclick="showScreen('screen-exp-grid')">
        <span class="ico">🌋</span>
        <h3>Experiments</h3>
        <p>Predict, watch, and understand real science in action.</p>
        <span class="arrow">→</span>
      </div>
      <div class="home-card" onclick="showScreen('screen-prizes')">
        <span class="ico">🏆</span>
        <h3>Prize Shop</h3>
        <p>Trade your points for real rewards.</p>
        <span class="arrow">→</span>
      </div>
    </div>
  </section>

  <!-- QUIZ: LEVEL SELECT -->
  <section class="screen" id="screen-quiz-levels">
    <div class="eyebrow">SCIENCE QUIZ</div>
    <h1>Choose Your Level</h1>
    <p class="lede">Pick a difficulty. Harder levels are worth more points — but translations cost more too.</p>
    <div class="levels">
      <div class="level-card lvl-1" onclick="openLevel('easy')">
        <div class="tag">🟢 LEVEL 1</div>
        <h3>EASY</h3>
        <div class="pts">2 POINTS / correct answer</div>
      </div>
      <div class="level-card lvl-2" onclick="openLevel('med')">
        <div class="tag">🟡 LEVEL 2</div>
        <h3>MEDIUM</h3>
        <div class="pts">3 POINTS / correct answer</div>
      </div>
      <div class="level-card lvl-3" onclick="openLevel('hard')">
        <div class="tag">🔴 LEVEL 3</div>
        <h3>HARD</h3>
        <div class="pts">4 POINTS / correct answer</div>
      </div>
    </div>
  </section>

  <!-- QUIZ: QUESTION GRID -->
  <section class="screen" id="screen-quiz-grid">
    <div class="eyebrow" id="qgridEyebrow">LEVEL</div>
    <h1 id="qgridTitle">Choose a Question</h1>
    <p class="lede">Tap a number to open that question.</p>
    <div class="qgrid" id="qgrid"></div>
    <div style="margin-top:24px;"><button class="btn" onclick="showScreen('screen-quiz-levels')">← Back to levels</button></div>
  </section>

  <!-- QUIZ: QUESTION DETAIL -->
  <section class="screen" id="screen-question">
    <div class="qcard">
      <span class="lvl-chip" id="qLevelChip">LEVEL 1 · EASY</span>
      <h2 id="qText">Question text</h2>

      <div class="reveal-box hint" id="hintBox"><span class="lbl">HINT</span><span id="hintText"></span></div>
      <div class="reveal-box trans" id="transBox"><span class="lbl">TRANSLATION (ES)</span><span id="transText"></span></div>
      <div class="reveal-box answer" id="answerBox"><span class="lbl">ANSWER</span><span id="answerText"></span></div>

      <div class="qactions">
        <button class="btn" onclick="toggleHint()">💡 Hint (free)</button>
        <button class="btn" id="transBtn" onclick="toggleTranslation()">🌐 Translation</button>
        <button class="btn" onclick="toggleAnswer()">👁 Show Answer</button>
        <button class="btn correct-btn" id="correctBtn" onclick="markCorrect()" disabled>✓ Correct! Award points</button>
      </div>
    </div>
    <div style="margin-top:22px; display:flex; gap:10px;">
      <button class="btn" onclick="showScreen('screen-quiz-grid')">← Back to questions</button>
      <button class="btn" onclick="showScreen('screen-quiz-levels')">↩ Change level</button>
    </div>
  </section>

  <!-- FACTS: NUMBER GRID -->
  <section class="screen" id="screen-facts-grid">
    <div class="eyebrow">AMAZING FACTS</div>
    <h1>20 Things You Didn't Know One Minute Ago</h1>
    <div class="fact-progress" id="factProgress">0 / 20 discovered</div>
    <div class="numgrid" id="numgrid"></div>
  </section>

  <!-- FACTS: DETAIL -->
  <section class="screen" id="screen-fact">
    <div class="fact-card">
      <div class="num" id="factNum">FACT #1</div>
      <h2 id="factTitle">Title</h2>
      <p id="factBody">Body</p>
      <button class="btn" onclick="showScreen('screen-facts-grid')">← Back to numbers</button>
    </div>
  </section>

  <!-- EXPERIMENTS: GRID -->
  <section class="screen" id="screen-exp-grid">
    <div class="eyebrow">EXPERIMENTS</div>
    <h1>Choose an Experiment</h1>
    <p class="lede">Every experiment follows the same path: Predict → Experiment → Explain → Fun Fact.</p>
    <div class="expgrid" id="expgrid"></div>
  </section>

  <!-- EXPERIMENTS: DETAIL -->
  <section class="screen" id="screen-exp">
    <div class="eyebrow" id="expEyebrow">EXPERIMENT</div>
    <h1 id="expTitle">Experiment Name</h1>
    <div class="steps" id="expSteps"></div>
    <div class="stage-card">
      <div class="stage-lbl" id="stageLbl">1 · PREDICT</div>
      <p id="stageText">...</p>
    </div>
    <div class="stage-nav">
      <button class="btn" id="expPrev" onclick="expStep(-1)">← Back</button>
      <button class="btn" id="expNext" onclick="expStep(1)">Next →</button>
    </div>
    <div style="margin-top:18px;"><button class="btn" onclick="showScreen('screen-exp-grid')">← All experiments</button></div>
  </section>

  <!-- PRIZES -->
  <section class="screen" id="screen-prizes">
    <div class="eyebrow">REWARD CENTER</div>
    <h1>Prize Shop</h1>
    <p class="lede">Every point counts. Here's what you can trade them for — the shop unlocks tiers automatically as you earn.</p>
    <div class="prize-grid" id="prizeGrid"></div>
    <div class="rules-strip">
      <b>How points work:</b> Easy = 2 pts · Medium = 3 pts · Hard = 4 pts per correct answer.<br>
      <b>Hints</b> never cost points. <b>Translations</b> cost −1 pt (Level 1 & 2) or −2 pts (Level 3).
    </div>
  </section>

</main>

<script>
/* ---------------- DATA ---------------- */
const QUESTIONS = {
  easy: [
    ["What planet is known as the Red Planet?","Mars","It shares its name with the Roman god of war.","¿Qué planeta es conocido como el Planeta Rojo?"],
    ["What gas do plants absorb from the air to make food?","Carbon dioxide","Humans breathe this gas out.","¿Qué gas absorben las plantas del aire para producir su alimento?"],
    ["How many legs does a spider have?","Eight","Insects have six — spiders have two more.","¿Cuántas patas tiene una araña?"],
    ["What is the boiling point of water in Celsius?","100°C","It's the temperature where water turns to steam.","¿Cuál es el punto de ebullición del agua en Celsius?"],
    ["What organ pumps blood through your body?","The heart","It's about the size of your fist.","¿Qué órgano bombea la sangre por tu cuerpo?"],
    ["What force pulls objects toward the Earth?","Gravity","It's why things fall down, not up.","¿Qué fuerza atrae los objetos hacia la Tierra?"],
    ["What do we call animals that eat only plants?","Herbivores","Cows and rabbits are examples.","¿Cómo se llama a los animales que solo comen plantas?"],
    ["What is the closest star to Earth?","The Sun","We see it every day (when it's not cloudy!).","¿Cuál es la estrella más cercana a la Tierra?"],
    ["What state of matter has no fixed shape or volume?","Gas","Think of the air around you.","¿Qué estado de la materia no tiene forma ni volumen fijo?"],
    ["How many bones are in the adult human body?","206","Babies actually have more bones that fuse together over time.","¿Cuántos huesos tiene el cuerpo humano adulto?"],
    ["What is the largest organ in the human body?","The skin","It covers your entire body.","¿Cuál es el órgano más grande del cuerpo humano?"],
    ["What planet is closest to the Sun?","Mercury","It's also the smallest planet.","¿Qué planeta está más cerca del Sol?"],
    ["What do bees collect from flowers?","Nectar","They turn it into honey.","¿Qué recolectan las abejas de las flores?"],
    ["What is frozen water called?","Ice","It forms at 0°C.","¿Cómo se llama el agua congelada?"],
    ["What gas do humans need to breathe to survive?","Oxygen","Plants release it during the day.","¿Qué gas necesitan respirar los humanos para vivir?"],
    ["What is the process by which plants make their own food called?","Photosynthesis","It needs sunlight, water, and carbon dioxide.","¿Cómo se llama el proceso por el cual las plantas producen su propio alimento?"],
    ["How many chambers does the human heart have?","Four","Two on top, two on the bottom.","¿Cuántas cámaras tiene el corazón humano?"],
    ["What is the center of an atom called?","The nucleus","Protons and neutrons live there.","¿Cómo se llama el centro de un átomo?"],
    ["What natural satellite orbits the Earth?","The Moon","It causes ocean tides.","¿Qué satélite natural orbita la Tierra?"],
    ["What do we call the layer of gases surrounding Earth?","The atmosphere","It protects us from harmful solar radiation.","¿Cómo se llama la capa de gases que rodea la Tierra?"]
  ],
  med: [
    ["What is the chemical symbol for gold?","Au","It comes from the Latin word 'aurum'.","¿Cuál es el símbolo químico del oro?"],
    ["What is the powerhouse of the cell?","The mitochondria","It produces most of the cell's energy (ATP).","¿Cuál es la 'central energética' de la célula?"],
    ["What type of energy is stored in a stretched rubber band?","Elastic potential energy","It's released when the band snaps back.","¿Qué tipo de energía se almacena en una banda elástica estirada?"],
    ["What is the approximate speed of light in a vacuum?","About 300,000 km/s","Nothing travels faster than this.","¿Cuál es la velocidad aproximada de la luz en el vacío?"],
    ["Who developed the theory of evolution by natural selection?","Charles Darwin","He wrote 'On the Origin of Species'.","¿Quién desarrolló la teoría de la evolución por selección natural?"],
    ["What is the pH of pure water?","7 (neutral)","Below 7 is acidic, above 7 is basic.","¿Cuál es el pH del agua pura?"],
    ["What planet has the most confirmed moons in our solar system?","Saturn","It has more than 140 known moons.","¿Qué planeta tiene más lunas confirmadas en nuestro sistema solar?"],
    ["What is the smallest unit of life?","The cell","All living things are made of at least one.","¿Cuál es la unidad más pequeña de vida?"],
    ["What law states 'for every action there is an equal and opposite reaction'?","Newton's Third Law","It explains how rockets launch.","¿Qué ley dice que 'a toda acción corresponde una reacción igual y opuesta'?"],
    ["What is the process of a liquid turning into a gas called?","Evaporation","It happens when a puddle dries up.","¿Cómo se llama el proceso en el que un líquido se convierte en gas?"],
    ["What is the most abundant gas in Earth's atmosphere?","Nitrogen","It makes up about 78% of the air.","¿Cuál es el gas más abundante en la atmósfera terrestre?"],
    ["What part of the brain controls balance and coordination?","The cerebellum","It's located at the back of the brain.","¿Qué parte del cerebro controla el equilibrio y la coordinación?"],
    ["What force opposes motion between two surfaces?","Friction","It's why things eventually stop sliding.","¿Qué fuerza se opone al movimiento entre dos superficies?"],
    ["What element has the atomic number 1?","Hydrogen","It's the lightest and most abundant element in the universe.","¿Qué elemento tiene el número atómico 1?"],
    ["What is DNA short for?","Deoxyribonucleic acid","It carries genetic instructions.","¿Qué significa la sigla ADN?"],
    ["What type of rock forms from cooled lava or magma?","Igneous rock","Granite and basalt are examples.","¿Qué tipo de roca se forma a partir de lava o magma enfriada?"],
    ["What unit is used to measure electric current?","Ampere","It's often shortened to 'amp'.","¿Qué unidad se usa para medir la corriente eléctrica?"],
    ["Which planet is known for its prominent ring system?","Saturn","The rings are made of ice and rock.","¿Qué planeta es conocido por su prominente sistema de anillos?"],
    ["What term describes animals that are active mainly at night?","Nocturnal","Owls and bats are examples.","¿Qué término describe a los animales activos principalmente de noche?"],
    ["What organ produces insulin in the human body?","The pancreas","Insulin controls blood sugar levels.","¿Qué órgano produce insulina en el cuerpo humano?"]
  ],
  hard: [
    ["What is Avogadro's number, approximately?","6.022 × 10²³","It's the number of particles in one mole of a substance.","¿Cuál es aproximadamente el número de Avogadro?"],
    ["What particle has no electric charge and sits in the atomic nucleus?","The neutron","It was discovered by James Chadwick in 1932.","¿Qué partícula no tiene carga eléctrica y se encuentra en el núcleo atómico?"],
    ["What is the boundary around a black hole from which nothing can escape called?","The event horizon","Not even light can escape past this point.","¿Cómo se llama el límite alrededor de un agujero negro del que nada puede escapar?"],
    ["Which scientist proposed the general theory of relativity?","Albert Einstein","Published in 1915, it redefined gravity.","¿Qué científico propuso la teoría general de la relatividad?"],
    ["What is the bending of light as it passes between materials called?","Refraction","It's why a straw looks bent in a glass of water.","¿Cómo se llama la desviación de la luz al pasar entre distintos materiales?"],
    ["What molecule stores and transfers energy in living cells?","ATP (adenosine triphosphate)","It's often called the cell's energy currency.","¿Qué molécula almacena y transfiere energía en las células vivas?"],
    ["What type of chemical bond involves sharing electron pairs?","Covalent bond","Water molecules are held together this way.","¿Qué tipo de enlace químico implica compartir pares de electrones?"],
    ["What process forms gametes (sex cells) through cell division?","Meiosis","It reduces the chromosome number by half.","¿Qué proceso forma los gametos mediante la división celular?"],
    ["What is the distance light travels in one year called?","A light-year","It's a unit of distance, not time.","¿Cómo se llama la distancia que recorre la luz en un año?"],
    ["What is the SI unit of force?","The newton (N)","Named after Sir Isaac Newton.","¿Cuál es la unidad del Sistema Internacional para la fuerza?"],
    ["What enzyme unwinds the DNA double helix during replication?","Helicase","It breaks the hydrogen bonds between base pairs.","¿Qué enzima desenrolla la doble hélice de ADN durante la replicación?"],
    ["What is a substance called that speeds up a reaction without being consumed?","A catalyst","Enzymes are biological catalysts.","¿Cómo se llama una sustancia que acelera una reacción sin consumirse?"],
    ["The second law of thermodynamics is mainly about which concept?","Entropy (disorder always increases in an isolated system)","It explains why energy tends to spread out.","¿De qué concepto trata principalmente la segunda ley de la termodinámica?"],
    ["Name one of the four fundamental forces of physics.","Gravity, electromagnetism, strong nuclear, or weak nuclear force","Gravity is the weakest of the four.","Nombra una de las cuatro fuerzas fundamentales de la física."],
    ["What term describes organisms that make their own food using light energy?","Photoautotrophs","Plants and algae are classic examples.","¿Qué término describe a los organismos que producen su propio alimento usando energía lumínica?"],
    ["The Heisenberg Uncertainty Principle states you cannot precisely know what two properties of a particle at once?","Position and momentum","It's a cornerstone of quantum mechanics.","Según el Principio de Incertidumbre de Heisenberg, ¿qué dos propiedades de una partícula no se pueden conocer con precisión al mismo tiempo?"],
    ["What is the name of the galaxy that contains our solar system?","The Milky Way","It's a barred spiral galaxy.","¿Cómo se llama la galaxia que contiene nuestro sistema solar?"],
    ["What is the study of heredity and genetic variation called?","Genetics","Gregor Mendel is considered its founder.","¿Cómo se llama el estudio de la herencia y la variación genética?"],
    ["What is the chemical formula for glucose?","C₆H₁₂O₆","It's the main sugar used for energy by cells.","¿Cuál es la fórmula química de la glucosa?"],
    ["What is it called when a massive star collapses under its own gravity at the end of its life?","Gravitational collapse (often triggering a supernova)","It can leave behind a neutron star or black hole.","¿Cómo se llama cuando una estrella masiva colapsa por su propia gravedad al final de su vida?"]
  ]
};
const LEVEL_META = {
  easy:{label:"LEVEL 1 · EASY", pts:2, transCost:1, chip:"lvl-1", color:"var(--easy)"},
  med:{label:"LEVEL 2 · MEDIUM", pts:3, transCost:1, chip:"lvl-2", color:"var(--med)"},
  hard:{label:"LEVEL 3 · HARD", pts:4, transCost:2, chip:"lvl-3", color:"var(--hard)"}
};

const FACTS = [
  ["Octopuses have three hearts.","Two pump blood to the gills, and one pumps it to the rest of the body."],
  ["Honey never spoils.","Archaeologists have found 3,000-year-old honey in Egyptian tombs that was still edible."],
  ["Lightning is hotter than the surface of the Sun.","A bolt can reach about 30,000°C — five times hotter than the Sun's surface."],
  ["Bananas are berries, but strawberries aren't.","Botanically, true berries must have seeds inside their flesh — bananas qualify, strawberries don't."],
  ["There are more stars than grains of sand on every beach on Earth.","Estimates suggest the universe holds over 200 billion trillion stars."],
  ["Sharks are older than trees.","Sharks appeared around 400 million years ago; trees showed up about 350 million years ago."],
  ["Your body has enough iron to make a small nail.","Adults carry roughly 4 grams of iron, mostly inside their blood."],
  ["A day on Venus is longer than its year.","Venus rotates so slowly it takes 243 Earth days to spin once, but only 225 to orbit the Sun."],
  ["Water can be solid, liquid, and gas at the same time.","At its 'triple point,' a substance exists in all three states simultaneously."],
  ["Human bone is stronger than steel, gram for gram.","Bone can withstand more pressure than steel of the same weight."],
  ["The Eiffel Tower grows taller in summer.","Heat makes the iron expand, adding up to 15 cm to its height."],
  ["Some metals are liquid at room temperature.","Mercury and gallium can both melt right in your hand."],
  ["A single cloud can weigh over a million kilograms.","Each water droplet is tiny, but a whole cloud adds up fast."],
  ["Hot water can freeze faster than cold water.","This surprising effect is called the Mpemba effect."],
  ["Your stomach lining renews itself every few days.","Stomach acid is strong enough to dissolve the lining, so it constantly regenerates."],
  ["Space is completely silent.","Sound needs a medium like air to travel — space is a near-total vacuum."],
  ["A group of flamingos is called a 'flamboyance.'","Their pink color comes from pigments in the shrimp and algae they eat."],
  ["Your brain uses about 20% of your body's energy.","That's despite being only about 2% of your total body weight."],
  ["Some jellyfish are biologically immortal.","The species Turritopsis dohrnii can reverse its own aging process."],
  ["One teaspoon of a neutron star would weigh billions of tons.","Neutron stars are the incredibly dense collapsed cores of dead stars."]
];

const EXPERIMENTS = [
  {who:"BALTAZAR", name:"Volcano Experiment", predict:"What do you think will happen when we mix baking soda and vinegar?",
   explain:"The vinegar (an acid) reacts with the baking soda (a base), producing carbon dioxide gas — that's what makes the fizzy 'eruption.'",
   fun:"Real volcanoes erupt because of pressure from gases trapped in molten rock (magma), not a chemical reaction like this one."},
  {who:"AGUSTÍN", name:"Density Experiment", predict:"What do you think will happen when we pour different liquids into the same cup?",
   explain:"Liquids with different densities don't mix — the denser liquid sinks below the less dense one, forming visible layers.",
   fun:"The Dead Sea is so dense with salt that people float on its surface without even trying."},
  {who:"ALEXIS", name:"Newton's Prism Experiment", predict:"What do you think will happen when light passes through a prism?",
   explain:"White light is actually made of many colors. The prism bends each color by a different amount, splitting the light into a visible rainbow.",
   fun:"Isaac Newton was the first to prove that white light is a mixture of every color of the rainbow."},
  {who:"LUCCA", name:"Ice Melting Experiment", predict:"What do you think will make ice melt faster or slower?",
   explain:"Heat energy transfers from a warmer material to the colder ice, breaking the bonds between water molecules until they turn liquid.",
   fun:"Adding salt to ice lowers its melting point — that's why salt is used to melt ice on roads in winter."}
];

const PRIZES = [
  {cost:5, name:"Small Prize", desc:"A small toy or piñata prize"},
  {cost:8, name:"Small Food Prize", desc:"A cereal bar or small snack"},
  {cost:10, name:"Big Food Prize", desc:"A bigger snack reward"},
  {cost:20, name:"GRAND PRIZE", desc:"The top reward of the challenge"}
];

/* ---------------- STATE ---------------- */
let score = 0;
let currentLevel = null;
let currentQ = null;
let answeredCorrect = {}; // key "level-index" -> true
let transUsed = {};
let seenFacts = {};
let currentExpIdx = null;
let expStage = 0;

/* ---------------- NAV ---------------- */
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo({top:0,behavior:'smooth'});
}
function goHome(){ showScreen('screen-home'); }

/* ---------------- SCORE ---------------- */
function addScore(n){
  score += n;
  document.getElementById('scoreVal').textContent = score;
  const pill = document.getElementById('scorePill');
  const f = document.createElement('span');
  f.className = 'float-pts';
  f.textContent = (n>0?'+':'') + n + ' pts';
  pill.appendChild(f);
  setTimeout(()=>f.remove(), 1100);
  renderPrizes();
}

/* ---------------- QUIZ ---------------- */
function openLevel(level){
  currentLevel = level;
  const meta = LEVEL_META[level];
  document.getElementById('qgridEyebrow').textContent = meta.label;
  document.getElementById('qgridTitle').textContent = "Choose a Question";
  const grid = document.getElementById('qgrid');
  grid.innerHTML = '';
  QUESTIONS[level].forEach((q,i)=>{
    const b = document.createElement('div');
    b.className = 'qnum' + (answeredCorrect[level+'-'+i] ? ' done':'');
    b.textContent = i+1;
    b.onclick = ()=>openQuestion(level,i);
    grid.appendChild(b);
  });
  showScreen('screen-quiz-grid');
}

function openQuestion(level, idx){
  currentLevel = level; currentQ = idx;
  const meta = LEVEL_META[level];
  const [q,a,hint,es] = QUESTIONS[level][idx];
  const chip = document.getElementById('qLevelChip');
  chip.textContent = meta.label + " · Q" + (idx+1);
  chip.style.background = 'transparent';
  chip.style.border = '1px solid ' + meta.color;
  chip.style.color = meta.color;
  document.getElementById('qText').textContent = q;
  document.getElementById('hintText').textContent = hint;
  document.getElementById('transText').textContent = es;
  document.getElementById('answerText').textContent = a;
  ['hintBox','transBox','answerBox'].forEach(id=>document.getElementById(id).classList.remove('show'));
  const key = level+'-'+idx;
  const correctBtn = document.getElementById('correctBtn');
  correctBtn.disabled = !!answeredCorrect[key];
  correctBtn.textContent = answeredCorrect[key] ? '✓ Already scored' : ('✓ Correct! Award +' + meta.pts + ' pts');
  const transBtn = document.getElementById('transBtn');
  transBtn.textContent = '🌐 Translation (−' + meta.transCost + ' pt' + (meta.transCost>1?'s':'') + ')';
  showScreen('screen-question');
}
function toggleHint(){ document.getElementById('hintBox').classList.toggle('show'); }
function toggleAnswer(){ document.getElementById('answerBox').classList.toggle('show'); }
function toggleTranslation(){
  const box = document.getElementById('transBox');
  const wasShown = box.classList.contains('show');
  box.classList.toggle('show');
  const key = currentLevel+'-'+currentQ;
  if(!wasShown && !transUsed[key]){
    transUsed[key] = true;
    addScore(-LEVEL_META[currentLevel].transCost);
  }
}
function markCorrect(){
  const key = currentLevel+'-'+currentQ;
  if(answeredCorrect[key]) return;
  answeredCorrect[key] = true;
  addScore(LEVEL_META[currentLevel].pts);
  document.getElementById('correctBtn').disabled = true;
  document.getElementById('correctBtn').textContent = '✓ Already scored';
}

/* ---------------- FACTS ---------------- */
function renderFactsGrid(){
  const grid = document.getElementById('numgrid');
  grid.innerHTML = '';
  FACTS.forEach((f,i)=>{
    const c = document.createElement('div');
    c.className = 'numcell' + (seenFacts[i] ? ' seen':'');
    c.textContent = i+1;
    c.onclick = ()=>openFact(i);
    grid.appendChild(c);
  });
  const count = Object.keys(seenFacts).length;
  document.getElementById('factProgress').textContent = count + ' / 20 discovered';
}
function openFact(i){
  seenFacts[i] = true;
  const [title, body] = FACTS[i];
  document.getElementById('factNum').textContent = 'FACT #' + (i+1);
  document.getElementById('factTitle').textContent = title;
  document.getElementById('factBody').textContent = body;
  showScreen('screen-fact');
  renderFactsGrid();
}

/* ---------------- EXPERIMENTS ---------------- */
function renderExpGrid(){
  const grid = document.getElementById('expgrid');
  grid.innerHTML = '';
  EXPERIMENTS.forEach((e,i)=>{
    const c = document.createElement('div');
    c.className = 'exp-card';
    c.innerHTML = `<div class="who">${e.who}</div><h3>${e.name}</h3><p>Predict → Experiment → Explain → Fun Fact</p>`;
    c.onclick = ()=>openExp(i);
    grid.appendChild(c);
  });
}
const STAGE_LABELS = ["1 · PREDICT","2 · EXPERIMENT","3 · EXPLAIN","4 · FUN FACT"];
function openExp(i){
  currentExpIdx = i; expStage = 0;
  const e = EXPERIMENTS[i];
  document.getElementById('expEyebrow').textContent = e.who + "'S EXPERIMENT";
  document.getElementById('expTitle').textContent = e.name;
  renderExpSteps();
  renderExpStage();
  showScreen('screen-exp');
}
function renderExpSteps(){
  const wrap = document.getElementById('expSteps');
  wrap.innerHTML = '';
  STAGE_LABELS.forEach((lbl,i)=>{
    const p = document.createElement('div');
    p.className = 'step-pill' + (i===expStage?' active':'');
    p.textContent = lbl;
    wrap.appendChild(p);
  });
}
function renderExpStage(){
  const e = EXPERIMENTS[currentExpIdx];
  document.getElementById('stageLbl').textContent = STAGE_LABELS[expStage];
  let text = '';
  if(expStage===0) text = '"' + e.predict + '"';
  else if(expStage===1) text = 'Now perform the experiment live — watch closely!';
  else if(expStage===2) text = e.explain;
  else text = '💡 ' + e.fun;
  document.getElementById('stageText').textContent = text;
  document.getElementById('expPrev').disabled = expStage===0;
  document.getElementById('expNext').textContent = expStage===3 ? 'Finish ✓' : 'Next →';
  renderExpSteps();
}
function expStep(dir){
  if(expStage===3 && dir===1){ showScreen('screen-exp-grid'); return; }
  expStage = Math.min(3, Math.max(0, expStage+dir));
  renderExpStage();
}

/* ---------------- PRIZES ---------------- */
function renderPrizes(){
  const grid = document.getElementById('prizeGrid');
  grid.innerHTML = '';
  PRIZES.forEach(p=>{
    const unlocked = score >= p.cost;
    const c = document.createElement('div');
    c.className = 'prize-card' + (unlocked?' unlocked':'');
    c.innerHTML = `<div class="cost">${p.cost} PTS</div><div class="pname">${p.name}</div><div class="pdesc">${p.desc}</div><div class="lockchip">${unlocked?'✓ UNLOCKED':'🔒 LOCKED'}</div>`;
    grid.appendChild(c);
  });
}

/* ---------------- RESET ---------------- */
let resetArmed = false;
let resetTimer = null;
function resetGame(){
  const btn = document.getElementById('resetBtn');
  if(!resetArmed){
    resetArmed = true;
    btn.textContent = '⚠ Tap again to confirm';
    btn.style.borderColor = 'var(--hard)';
    btn.style.color = 'var(--hard)';
    clearTimeout(resetTimer);
    resetTimer = setTimeout(()=>{ resetArmed=false; btn.textContent='🔄 New Visitor'; btn.style.borderColor=''; btn.style.color=''; }, 3000);
    return;
  }
  resetArmed = false;
  clearTimeout(resetTimer);
  btn.textContent = '🔄 New Visitor';
  btn.style.borderColor = '';
  btn.style.color = '';
  score = 0;
  answeredCorrect = {};
  transUsed = {};
  seenFacts = {};
  currentLevel = null; currentQ = null;
  currentExpIdx = null; expStage = 0;
  document.getElementById('scoreVal').textContent = 0;
  renderFactsGrid();
  renderExpGrid();
  renderPrizes();
  goHome();
}

/* ---------------- INIT ---------------- */
renderFactsGrid();
renderExpGrid();
renderPrizes();
</script>
</body>
</html>
