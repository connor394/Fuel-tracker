<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>FUEL. Macro Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=Syne:wght@700;800&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    background: #050510;
    font-family: 'DM Mono', monospace;
    min-height: 100vh;
    background-image: radial-gradient(ellipse at 20% 20%, #0d0d2e 0%, transparent 60%), radial-gradient(ellipse at 80% 80%, #0a0a20 0%, transparent 60%);
    padding-bottom: 100px;
  }
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: #0a0a1e; }
  ::-webkit-scrollbar-thumb { background: #2a2a5e; border-radius: 2px; }
  input::placeholder { color: #333; }
  input:focus { outline: none; border-color: #7c3aed !important; }
  .container { max-width: 480px; margin: 0 auto; padding: 20px 16px; }
  h1 { color: #fff; font-family: 'Syne', sans-serif; font-size: 28px; letter-spacing: -0.02em; }
  h1 span { color: #7c3aed; }
  .subtitle { color: #444; font-size: 11px; margin-top: 4px; letter-spacing: 0.15em; }
  .nav { display: flex; gap: 8px; margin: 20px 0; }
  .nav-btn {
    padding: 8px 20px; border-radius: 10px; border: 1px solid #1a1a3e;
    background: #0d0d1a; color: #555; cursor: pointer;
    font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.1em;
    text-transform: uppercase; transition: all 0.2s;
  }
  .nav-btn.active { background: #7c3aed; border-color: #7c3aed; color: #fff; }
  .card { background: #0d0d1a; border-radius: 16px; padding: 16px 20px; border: 1px solid #1a1a3e; margin-bottom: 14px; }
  .rings-wrap { display: flex; justify-content: space-around; }
  .ring-item { display: flex; flex-direction: column; align-items: center; gap: 4px; }
  .ring-label { color: #888; font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; }
  .remaining-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .rem-tile { background: #0a0a2a; border-radius: 10px; padding: 10px 14px; }
  .rem-tile-label { color: #444; font-size: 10px; letter-spacing: 0.1em; margin-bottom: 4px; }
  .rem-tile-val { font-size: 18px; font-weight: 500; }
  .water-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .water-title { color: #4fc3f7; font-size: 13px; letter-spacing: 0.1em; text-transform: uppercase; }
  .water-count { color: #fff; font-size: 13px; }
  .water-cups { display: flex; gap: 4px; flex-wrap: wrap; margin-bottom: 12px; }
  .water-cup { width: 18px; height: 24px; border-radius: 4px; border: 1px solid #2a2a5e; transition: background 0.3s; }
  .water-cup.filled { background: #4fc3f7; }
  .water-cup.empty { background: #1a1a3e; }
  .water-btns { display: flex; gap: 8px; }
  .water-btn {
    flex: 1; padding: 7px 0; background: #0a0a2a; border: 1px solid #2a4a6e;
    border-radius: 8px; color: #4fc3f7; font-size: 11px; cursor: pointer;
    font-family: 'DM Mono', monospace; letter-spacing: 0.05em; transition: all 0.2s;
  }
  .water-btn:active { background: #1a2a4e; }
  .meal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .meal-title { color: #e2e8f0; font-size: 14px; letter-spacing: 0.1em; text-transform: uppercase; }
  .meal-sub { color: #7c3aed; font-size: 11px; }
  .food-entry {
    display: flex; justify-content: space-between; align-items: center;
    padding: 8px 10px; background: #0a0a2a; border-radius: 8px; margin-bottom: 6px;
    border: 1px solid #1a1a3e;
  }
  .food-name { color: #ddd; font-size: 12px; }
  .food-macros { color: #555; font-size: 10px; margin-top: 2px; }
  .food-remove { background: none; border: none; color: #ff4444; cursor: pointer; font-size: 18px; padding: 0 4px; }
  .mode-btns { display: flex; gap: 6px; margin-top: 8px; }
  .mode-btn {
    padding: 6px 14px; border-radius: 8px; border: 1px solid #2a2a5e;
    background: transparent; color: #666; cursor: pointer; font-size: 11px;
    font-family: 'DM Mono', monospace; letter-spacing: 0.08em; transition: all 0.2s;
  }
  .mode-btn.active-purple { border-color: #7c3aed; background: #7c3aed22; color: #7c3aed; }
  .mode-btn.active-teal { border-color: #00d4aa; background: #00d4aa22; color: #00d4aa; }
  .panel { margin-top: 12px; display: flex; flex-direction: column; gap: 8px; }
  .panel-input {
    background: #0a0a1e; border: 1px solid #2a2a5e; border-radius: 8px;
    color: #fff; padding: 8px 12px; font-family: 'DM Mono', monospace;
    font-size: 12px; width: 100%;
  }
  .input-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .add-btn {
    background: #7c3aed; border: none; border-radius: 8px; color: #fff;
    padding: 9px; cursor: pointer; font-family: 'DM Mono', monospace; font-size: 12px; width: 100%;
  }
  .preset-btn {
    background: #0a0a2a; border: 1px solid #2a2a5e; border-radius: 8px;
    color: #ccc; padding: 8px 12px; cursor: pointer; text-align: left;
    font-family: 'DM Mono', monospace; font-size: 11px;
    display: flex; justify-content: space-between; width: 100%; transition: all 0.2s;
  }
  .preset-btn:active { border-color: #7c3aed; }
  .preset-cal { color: #7c3aed; }
  .ai-row { display: flex; gap: 8px; }
  .ai-input { flex: 1; }
  .ai-ask-btn {
    background: #00d4aa22; border: 1px solid #00d4aa; border-radius: 8px;
    color: #00d4aa; padding: 8px 14px; cursor: pointer;
    font-family: 'DM Mono', monospace; font-size: 11px; white-space: nowrap;
  }
  .ai-result {
    background: #0a1a18; border: 1px solid #00d4aa44; border-radius: 8px;
    color: #ccc; padding: 10px 12px; cursor: pointer; text-align: left;
    font-family: 'DM Mono', monospace; font-size: 11px;
    display: flex; justify-content: space-between; align-items: center;
    width: 100%; transition: all 0.2s;
  }
  .ai-result:active { border-color: #00d4aa; }
  .ai-result-name { color: #e2e8f0; margin-bottom: 3px; }
  .ai-result-macros { color: #555; font-size: 10px; }
  .ai-result-cal { color: #00d4aa; margin-left: 12px; flex-shrink: 0; }
  .history-card {
    background: #0d0d1a; border-radius: 16px; padding: 16px 20px;
    border: 1px solid #1a1a3e; margin-bottom: 10px;
  }
  .history-header { display: flex; justify-content: space-between; margin-bottom: 10px; }
  .history-date { color: #888; font-size: 12px; letter-spacing: 0.1em; }
  .history-pct { font-size: 12px; }
  .history-stats { display: flex; gap: 8px; }
  .history-stat {
    flex: 1; background: #0a0a2a; border-radius: 8px; padding: 8px;
    text-align: center; border: 1px solid #1a1a3e;
  }
  .history-stat-label { color: #444; font-size: 9px; letter-spacing: 0.1em; margin-bottom: 4px; }
  .history-stat-val { font-size: 14px; font-weight: 500; }
  .empty { color: #444; text-align: center; padding: 60px 0; font-size: 13px; }
  .hidden { display: none !important; }
</style>
</head>
<body>
<div class="container">
  <div style="margin-bottom:24px">
    <h1>FUEL<span>.</span></h1>
    <p class="subtitle" id="dateLabel"></p>
  </div>

  <div class="nav">
    <button class="nav-btn active" onclick="switchView('today')">Today</button>
    <button class="nav-btn" onclick="switchView('history')">History</button>
  </div>

  <div id="todayView">
    <!-- Rings -->
    <div class="card">
      <div class="rings-wrap" id="ringsWrap"></div>
    </div>

    <!-- Remaining -->
    <div class="card">
      <div class="remaining-grid" id="remainingGrid"></div>
    </div>

    <!-- Water -->
    <div class="card">
      <div class="water-header">
        <span class="water-title">💧 Water</span>
        <span class="water-count" id="waterCount">0 / 170 oz</span>
      </div>
      <div class="water-cups" id="waterCups"></div>
      <div class="water-btns">
        <button class="water-btn" onclick="addWater(8)">+8oz</button>
        <button class="water-btn" onclick="addWater(16)">+16oz</button>
        <button class="water-btn" onclick="addWater(44)">+44oz</button>
      </div>
    </div>

    <!-- Meals -->
    <div id="mealsArea"></div>
  </div>

  <div id="historyView" class="hidden">
    <div id="historyList"></div>
  </div>
</div>

<script>
const GOALS = { calories: 2450, protein: 190, carbs: 235, fat: 72, water: 170 };
const todayKey = () => new Date().toISOString().split('T')[0];
const MEALS = [
  { key: 'lunch', label: 'Lunch', icon: '🥗' },
  { key: 'dinner', label: 'Dinner', icon: '🍽️' },
  { key: 'snack', label: 'Snack', icon: '🥜' }
];
const PRESETS = {
  lunch: [
    { name: 'Grilled Chicken Breast (6oz)', calories: 280, protein: 53, carbs: 0, fat: 6 },
    { name: 'Ground Beef Bowl (8oz)', calories: 520, protein: 48, carbs: 2, fat: 34 },
    { name: 'Turkey & Rice Bowl', calories: 480, protein: 42, carbs: 52, fat: 8 },
    { name: 'Tuna Wrap', calories: 380, protein: 36, carbs: 32, fat: 10 },
    { name: 'Steak & Sweet Potato', calories: 560, protein: 46, carbs: 38, fat: 16 },
    { name: 'Salmon (6oz) & Veggies', calories: 420, protein: 44, carbs: 12, fat: 18 },
    { name: 'Protein Shake + Banana', calories: 320, protein: 30, carbs: 42, fat: 4 },
    { name: 'Greek Yogurt Parfait', calories: 280, protein: 22, carbs: 34, fat: 6 },
  ],
  dinner: [
    { name: 'Ribeye Steak (8oz)', calories: 620, protein: 54, carbs: 0, fat: 44 },
    { name: 'Chicken Thighs & Rice', calories: 580, protein: 48, carbs: 54, fat: 16 },
    { name: 'Salmon & Quinoa', calories: 520, protein: 46, carbs: 38, fat: 18 },
    { name: 'Ground Turkey Pasta', calories: 620, protein: 44, carbs: 68, fat: 14 },
    { name: 'Pork Chops & Potatoes', calories: 560, protein: 42, carbs: 44, fat: 20 },
    { name: 'Burrito Bowl (Large)', calories: 720, protein: 46, carbs: 78, fat: 22 },
    { name: 'Beef Stir Fry & Rice', calories: 640, protein: 42, carbs: 62, fat: 18 },
    { name: 'Baked Chicken & Veggies', calories: 460, protein: 52, carbs: 18, fat: 14 },
  ],
  snack: [
    { name: 'Protein Bar', calories: 200, protein: 20, carbs: 22, fat: 7 },
    { name: 'Greek Yogurt (1 cup)', calories: 130, protein: 17, carbs: 9, fat: 0 },
    { name: 'Almonds (1oz)', calories: 160, protein: 6, carbs: 6, fat: 14 },
    { name: 'Cottage Cheese (1 cup)', calories: 180, protein: 25, carbs: 8, fat: 5 },
    { name: 'Hard Boiled Eggs (2)', calories: 140, protein: 12, carbs: 1, fat: 10 },
    { name: 'String Cheese + Apple', calories: 180, protein: 8, carbs: 26, fat: 6 },
    { name: 'Beef Jerky (1oz)', calories: 116, protein: 9, carbs: 3, fat: 7 },
    { name: 'Peanut Butter Rice Cakes', calories: 200, protein: 6, carbs: 24, fat: 8 },
  ]
};

let state = {};
let activeMode = {}; // mealKey -> null | 'preset' | 'manual' | 'ai'
let aiSuggestions = {};

function loadState() {
  try { state = JSON.parse(localStorage.getItem('fuelTracker') || '{}'); } catch { state = {}; }
  const today = todayKey();
  if (!state[today]) state[today] = { meals: { lunch: [], dinner: [], snack: [] }, water: 0 };
}
function saveState() {
  try { localStorage.setItem('fuelTracker', JSON.stringify(state)); } catch {}
}
function getToday() { return state[todayKey()]; }

function getTotals(dayData) {
  const all = [...(dayData.meals.lunch||[]), ...(dayData.meals.dinner||[]), ...(dayData.meals.snack||[])];
  return all.reduce((a, e) => ({ calories: a.calories+e.calories, protein: a.protein+e.protein, carbs: a.carbs+e.carbs, fat: a.fat+e.fat }), { calories:0, protein:0, carbs:0, fat:0 });
}

function switchView(v) {
  document.querySelectorAll('.nav-btn').forEach((b,i) => b.classList.toggle('active', (i===0 && v==='today') || (i===1 && v==='history')));
  document.getElementById('todayView').classList.toggle('hidden', v !== 'today');
  document.getElementById('historyView').classList.toggle('hidden', v !== 'history');
  if (v === 'history') renderHistory();
}

function makeSVGRing(value, max, color, label, unit) {
  const pct = Math.min(value / max, 1);
  const r = 36, circ = 2 * Math.PI * r;
  const dash = pct * circ;
  const over = value > max;
  const strokeColor = over ? '#ff4444' : color;
  return `<div class="ring-item">
    <svg width="90" height="90" viewBox="0 0 90 90">
      <circle cx="45" cy="45" r="${r}" fill="none" stroke="#1a1a2e" stroke-width="7"/>
      <circle cx="45" cy="45" r="${r}" fill="none" stroke="${strokeColor}" stroke-width="7"
        stroke-dasharray="${dash} ${circ}" stroke-linecap="round"
        transform="rotate(-90 45 45)" style="transition:stroke-dasharray 0.6s cubic-bezier(0.4,0,0.2,1)"/>
      <text x="45" y="42" text-anchor="middle" fill="#fff" font-size="13" font-weight="700" font-family="'DM Mono',monospace">${value}</text>
      <text x="45" y="55" text-anchor="middle" fill="#666" font-size="9" font-family="'DM Mono',monospace">/${max}${unit}</text>
    </svg>
    <span class="ring-label">${label}</span>
  </div>`;
}

function renderRings() {
  const t = getTotals(getToday());
  document.getElementById('ringsWrap').innerHTML =
    makeSVGRing(t.calories, GOALS.calories, '#7c3aed', 'Calories', '') +
    makeSVGRing(t.protein, GOALS.protein, '#00d4aa', 'Protein', 'g') +
    makeSVGRing(t.carbs, GOALS.carbs, '#f59e0b', 'Carbs', 'g') +
    makeSVGRing(t.fat, GOALS.fat, '#f472b6', 'Fat', 'g');
}

function renderRemaining() {
  const t = getTotals(getToday());
  const items = [
    { label: 'Cal Left', val: (GOALS.calories - t.calories), color: '#7c3aed', suf: '' },
    { label: 'Protein Left', val: (GOALS.protein - t.protein), color: '#00d4aa', suf: 'g' },
    { label: 'Carbs Left', val: (GOALS.carbs - t.carbs), color: '#f59e0b', suf: 'g' },
    { label: 'Fat Left', val: (GOALS.fat - t.fat), color: '#f472b6', suf: 'g' },
  ];
  document.getElementById('remainingGrid').innerHTML = items.map(i => `
    <div class="rem-tile">
      <div class="rem-tile-label">${i.label.toUpperCase()}</div>
      <div class="rem-tile-val" style="color:${i.val < 0 ? '#ff4444' : i.color}">${i.val}${i.suf}</div>
    </div>`).join('');
}

function renderWater() {
  const w = getToday().water;
  const cups = Math.round(GOALS.water / 8);
  const filled = Math.round(w / 8);
  document.getElementById('waterCount').textContent = `${w} / ${GOALS.water} oz`;
  document.getElementById('waterCups').innerHTML = Array.from({length: Math.min(cups, 24)}, (_, i) =>
    `<div class="water-cup ${i < filled ? 'filled' : 'empty'}"></div>`).join('');
}

function addWater(oz) {
  getToday().water = Math.min((getToday().water || 0) + oz, 300);
  saveState();
  renderWater();
}

function renderMeals() {
  const area = document.getElementById('mealsArea');
  area.innerHTML = MEALS.map(m => buildMealCard(m)).join('');
}

function buildMealCard({ key, label, icon }) {
  const entries = getToday().meals[key] || [];
  const totals = entries.reduce((a, e) => ({ cal: a.cal+e.calories, pro: a.pro+e.protein }), { cal:0, pro:0 });
  const mode = activeMode[key] || null;

  let entriesHtml = entries.map((e, i) => `
    <div class="food-entry">
      <div>
        <div class="food-name">${e.name}</div>
        <div class="food-macros">${e.calories}cal · ${e.protein}P · ${e.carbs}C · ${e.fat}F</div>
      </div>
      <button class="food-remove" onclick="removeFood('${key}',${i})">×</button>
    </div>`).join('');

  let panelHtml = '';
  if (mode === 'preset') {
    panelHtml = `<div class="panel">${PRESETS[key].map((f,i) =>
      `<button class="preset-btn" onclick='addPreset("${key}",${i})'><span>${f.name}</span><span class="preset-cal">${f.calories}cal</span></button>`
    ).join('')}</div>`;
  } else if (mode === 'manual') {
    panelHtml = `<div class="panel">
      <input class="panel-input" id="mn_${key}_name" placeholder="Food name">
      <div class="input-grid">
        <input class="panel-input" id="mn_${key}_cal" type="number" placeholder="Calories">
        <input class="panel-input" id="mn_${key}_pro" type="number" placeholder="Protein (g)">
        <input class="panel-input" id="mn_${key}_carb" type="number" placeholder="Carbs (g)">
        <input class="panel-input" id="mn_${key}_fat" type="number" placeholder="Fat (g)">
      </div>
      <button class="add-btn" onclick="submitManual('${key}')">Add Food</button>
    </div>`;
  } else if (mode === 'ai') {
    const suggs = aiSuggestions[key] || [];
    panelHtml = `<div class="panel">
      <div class="ai-row">
        <input class="panel-input ai-input" id="ai_${key}_prompt" placeholder='e.g. "quick high protein"'>
        <button class="ai-ask-btn" onclick="askAI('${key}')">Ask AI</button>
      </div>
      ${suggs.map((s,i) => `
        <button class="ai-result" onclick='addAISugg("${key}",${i})'>
          <div><div class="ai-result-name">${s.name}</div><div class="ai-result-macros">${s.protein}g protein · ${s.carbs}g carbs · ${s.fat}g fat</div></div>
          <span class="ai-result-cal">${s.calories}cal</span>
        </button>`).join('')}
      <div id="ai_${key}_loading" style="display:none;color:#00d4aa;font-size:12px;text-align:center;padding:8px">Thinking...</div>
    </div>`;
  }

  return `<div class="card">
    <div class="meal-header">
      <span class="meal-title">${icon} ${label}</span>
      ${entries.length > 0 ? `<span class="meal-sub">${totals.cal} cal · ${totals.pro}g P</span>` : ''}
    </div>
    ${entriesHtml}
    <div class="mode-btns">
      <button class="mode-btn ${mode==='preset'?'active-purple':''}" onclick="setMode('${key}','preset')">Presets</button>
      <button class="mode-btn ${mode==='manual'?'active-purple':''}" onclick="setMode('${key}','manual')">Manual</button>
      <button class="mode-btn ${mode==='ai'?'active-teal':''}" onclick="setMode('${key}','ai')">✦ AI Pick</button>
    </div>
    ${panelHtml}
  </div>`;
}

function setMode(key, mode) {
  activeMode[key] = activeMode[key] === mode ? null : mode;
  renderMeals();
}

function addPreset(key, idx) {
  const food = PRESETS[key][idx];
  getToday().meals[key].push({...food});
  activeMode[key] = null;
  saveState();
  renderAll();
}

function submitManual(key) {
  const name = document.getElementById(`mn_${key}_name`).value.trim();
  if (!name) return;
  getToday().meals[key].push({
    name,
    calories: +document.getElementById(`mn_${key}_cal`).value || 0,
    protein: +document.getElementById(`mn_${key}_pro`).value || 0,
    carbs: +document.getElementById(`mn_${key}_carb`).value || 0,
    fat: +document.getElementById(`mn_${key}_fat`).value || 0,
  });
  activeMode[key] = null;
  saveState();
  renderAll();
}

async function askAI(key) {
  const prompt = document.getElementById(`ai_${key}_prompt`).value.trim();
  if (!prompt) return;
  document.getElementById(`ai_${key}_loading`).style.display = 'block';
  aiSuggestions[key] = [];
  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: `You are a nutrition assistant for a 6'4" 240lb male losing fat while building muscle. Daily targets: 2450 cal, 190g protein, 235g carbs, 72g fat. He fasts breakfast. Return ONLY a JSON array of 3 meal suggestions, each with: name (string), calories (number), protein (number), carbs (number), fat (number). No markdown, no explanation, just the raw JSON array.`,
        messages: [{ role: 'user', content: `Suggest 3 ${key} options for: ${prompt}` }]
      })
    });
    const data = await res.json();
    const text = (data.content || []).find(b => b.type === 'text')?.text || '[]';
    const clean = text.replace(/```json|```/g, '').trim();
    aiSuggestions[key] = JSON.parse(clean);
  } catch {
    aiSuggestions[key] = [{ name: 'Error — try again', calories: 0, protein: 0, carbs: 0, fat: 0 }];
  }
  renderMeals();
}

function addAISugg(key, idx) {
  const s = aiSuggestions[key][idx];
  getToday().meals[key].push({...s});
  activeMode[key] = null;
  aiSuggestions[key] = [];
  saveState();
  renderAll();
}

function removeFood(key, idx) {
  getToday().meals[key].splice(idx, 1);
  saveState();
  renderAll();
}

function renderHistory() {
  const today = todayKey();
  const days = Object.entries(state)
    .filter(([k]) => k !== today)
    .sort(([a],[b]) => b.localeCompare(a))
    .slice(0, 7);
  const el = document.getElementById('historyList');
  if (!days.length) { el.innerHTML = '<div class="empty">No history yet. Log some meals today!</div>'; return; }
  el.innerHTML = days.map(([date, d]) => {
    const t = getTotals(d);
    const pct = Math.round((t.calories / GOALS.calories) * 100);
    const pctColor = pct >= 90 && pct <= 110 ? '#00d4aa' : '#f59e0b';
    const label = new Date(date + 'T12:00:00').toLocaleDateString('en-US', { weekday:'short', month:'short', day:'numeric' }).toUpperCase();
    return `<div class="history-card">
      <div class="history-header">
        <span class="history-date">${label}</span>
        <span class="history-pct" style="color:${pctColor}">${pct}% of goal</span>
      </div>
      <div class="history-stats">
        <div class="history-stat"><div class="history-stat-label">CAL</div><div class="history-stat-val" style="color:#7c3aed">${t.calories}</div></div>
        <div class="history-stat"><div class="history-stat-label">PRO</div><div class="history-stat-val" style="color:#00d4aa">${t.protein}g</div></div>
        <div class="history-stat"><div class="history-stat-label">H₂O</div><div class="history-stat-val" style="color:#4fc3f7">${d.water||0}oz</div></div>
      </div>
    </div>`;
  }).join('');
}

function renderAll() {
  renderRings();
  renderRemaining();
  renderWater();
  renderMeals();
}

// Init
loadState();
const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const months = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
const now = new Date();
document.getElementById('dateLabel').textContent = `${days[now.getDay()]}, ${months[now.getMonth()]} ${now.getDate()}`.toUpperCase();
renderAll();
</script>
</body>
</html>
