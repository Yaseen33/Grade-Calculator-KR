# Grade-Calculator-KR
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GPA / CGPA Calculator</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, 'Segoe UI', 'Noto Sans', sans-serif;
    background: #f0f2f5;
    color: #1a1a2e;
    min-height: 100vh;
  }

  header {
    background: linear-gradient(135deg, #03c75a, #00a849);
    color: white;
    padding: 16px 18px 14px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  header .title { font-size: 18px; font-weight: 800; letter-spacing: -0.3px; }
  header .subtitle { font-size: 12px; opacity: 0.8; margin-top: 1px; }
  header .logo { font-size: 26px; }

  .card {
    background: white;
    border-radius: 14px;
    margin: 12px;
    padding: 18px 16px;
    box-shadow: 0 1px 5px rgba(0,0,0,0.08);
  }

  .card-title {
    font-size: 11px;
    font-weight: 800;
    color: #03a849;
    margin-bottom: 14px;
    text-transform: uppercase;
    letter-spacing: 1px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .card-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: #e8f5ee;
  }

  /* Scale toggle */
  .scale-toggle {
    display: flex;
    background: #f0f2f5;
    border-radius: 10px;
    padding: 3px;
    gap: 3px;
  }
  .scale-toggle button {
    flex: 1;
    padding: 9px 0;
    border: none;
    background: transparent;
    font-size: 13px;
    font-weight: 700;
    color: #888;
    cursor: pointer;
    border-radius: 8px;
    transition: all 0.18s;
  }
  .scale-toggle button.active {
    background: white;
    color: #03c75a;
    box-shadow: 0 1px 4px rgba(0,0,0,0.12);
  }

  /* Table header */
  .rows-header {
    display: grid;
    grid-template-columns: 2.5fr 1.2fr 1fr 1fr 34px;
    gap: 6px;
    padding: 0 2px 8px;
    font-size: 10px;
    color: #aaa;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.6px;
    border-bottom: 1px solid #f0f0f0;
    margin-bottom: 8px;
  }

  .row {
    display: grid;
    grid-template-columns: 2.5fr 1.2fr 1fr 1fr 34px;
    gap: 6px;
    margin-bottom: 7px;
    align-items: center;
  }

  .row input[type=text],
  .row input[type=number],
  .row select {
    width: 100%;
    padding: 8px 8px;
    border: 1.5px solid #eaeaea;
    border-radius: 8px;
    font-size: 13px;
    color: #222;
    background: #fafafa;
    outline: none;
    transition: border-color 0.15s, background 0.15s;
    -webkit-appearance: none;
    appearance: none;
  }
  .row input[type=text]::placeholder { color: #ccc; }
  .row input[type=number]::-webkit-inner-spin-button { -webkit-appearance: none; }
  .row input:focus, .row select:focus {
    border-color: #03c75a;
    background: white;
  }

  .delete-btn {
    width: 32px; height: 32px;
    border: none;
    background: #fff0f2;
    color: #e03050;
    border-radius: 8px;
    font-size: 18px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: background 0.12s;
    flex-shrink: 0;
  }
  .delete-btn:hover { background: #ffd6dc; }

  .add-btn {
    width: 100%;
    padding: 11px;
    border: 1.5px dashed #b8e8cc;
    background: #f5fdf8;
    color: #03a849;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    margin-top: 6px;
    letter-spacing: 0.2px;
    transition: background 0.12s;
  }
  .add-btn:hover { background: #e5f9ee; }

  /* Result box */
  .result-box {
    background: linear-gradient(135deg, #03c75a, #00a849);
    border-radius: 12px;
    padding: 22px 12px;
    color: white;
    display: flex;
    justify-content: space-around;
    align-items: center;
    text-align: center;
  }
  .result-item .r-label {
    font-size: 10px;
    opacity: 0.8;
    font-weight: 700;
    letter-spacing: 0.5px;
    margin-bottom: 5px;
    text-transform: uppercase;
  }
  .result-item .r-value {
    font-size: 30px;
    font-weight: 900;
    line-height: 1;
  }
  .result-item .r-unit {
    font-size: 11px;
    opacity: 0.75;
    margin-top: 3px;
  }
  .divider-v {
    width: 1px; height: 54px;
    background: rgba(255,255,255,0.25);
  }

  /* Grade table */
  .ref-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
  }
  .ref-table th {
    background: #f0fdf6;
    color: #03a849;
    font-weight: 700;
    padding: 9px 8px;
    border-bottom: 2px solid #d4f0e2;
    text-align: center;
    font-size: 11px;
    letter-spacing: 0.3px;
  }
  .ref-table td {
    padding: 8px 8px;
    text-align: center;
    border-bottom: 1px solid #f2f2f2;
    color: #333;
  }
  .ref-table tr:last-child td { border-bottom: none; }
  .ref-table tr:hover td { background: #f8fdf9; }

  .grade-badge {
    display: inline-block;
    padding: 2px 10px;
    border-radius: 20px;
    font-weight: 800;
    font-size: 12px;
  }
  .grade-A { background: #e6f9ef; color: #03a849; }
  .grade-B { background: #e8f0ff; color: #3b5bdb; }
  .grade-C { background: #fff7e0; color: #e67700; }
  .grade-D { background: #ffe8e8; color: #c92a2a; }
  .grade-F { background: #f0f0f0; color: #888; }

  /* Target GPA */
  .tg-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 8px;
  }
  .tg-field label {
    font-size: 11px;
    color: #888;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.4px;
    display: block;
    margin-bottom: 4px;
  }
  .tg-field input {
    width: 100%;
    padding: 9px 10px;
    border: 1.5px solid #eaeaea;
    border-radius: 8px;
    font-size: 14px;
    outline: none;
    transition: border-color 0.15s;
  }
  .tg-field input:focus { border-color: #03c75a; }

  .target-result {
    margin-top: 10px;
    padding: 12px 14px;
    background: #f5fdf8;
    border-radius: 8px;
    font-size: 13px;
    color: #333;
    line-height: 1.5;
    border-left: 3px solid #03c75a;
    min-height: 40px;
  }
  .target-result.warn { background: #fff8f0; border-left-color: #e67700; }
  .target-result.ok   { background: #f0fdf6; border-left-color: #03c75a; }

  /* Reset */
  .reset-btn {
    width: 100%;
    padding: 13px;
    background: white;
    border: 1.5px solid #ddd;
    border-radius: 10px;
    color: #666;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.12s;
  }
  .reset-btn:hover { background: #f5f5f5; }

  footer {
    text-align: center;
    font-size: 11px;
    color: #ccc;
    padding: 16px;
  }

  /* Formula note */
  .formula-note {
    font-size: 11px;
    color: #aaa;
    background: #f8f8f8;
    border-radius: 6px;
    padding: 7px 10px;
    margin-top: 10px;
    line-height: 1.6;
  }
  .formula-note b { color: #555; }
</style>
</head>
<body>

<header>
  <div class="logo">🎓</div>
  <div>
    <div class="title">GPA / CGPA Calculator</div>
    <div class="subtitle">Korean University Grade Calculator</div>
  </div>
</header>

<!-- Scale -->
<div class="card">
  <div class="card-title">Grading Scale</div>
  <div class="scale-toggle">
    <button id="scale43" class="active" onclick="setScale('4.3')">4.3 Scale</button>
    <button id="scale45" onclick="setScale('4.5')">4.5 Scale</button>
    <button id="scale40" onclick="setScale('4.0')">4.0 Scale</button>
  </div>
</div>

<!-- Subjects -->
<div class="card">
  <div class="card-title">Subjects</div>
  <div class="rows-header">
    <div>Course Name</div>
    <div>Grade</div>
    <div>Credits</div>
    <div>Score</div>
    <div></div>
  </div>
  <div id="rows"></div>
  <button class="add-btn" onclick="addRow()">+ Add Subject</button>
</div>

<!-- Result -->
<div class="card">
  <div class="result-box">
    <div class="result-item">
      <div class="r-label">GPA / CGPA</div>
      <div class="r-value" id="gpaVal">0.00</div>
      <div class="r-unit">out of <span id="maxScale">4.3</span></div>
    </div>
    <div class="divider-v"></div>
    <div class="result-item">
      <div class="r-label">Total Credits</div>
      <div class="r-value" id="creditsVal">0</div>
      <div class="r-unit">credit hours</div>
    </div>
    <div class="divider-v"></div>
    <div class="result-item">
      <div class="r-label">Avg. Score</div>
      <div class="r-value" id="pctVal">—</div>
      <div class="r-unit">out of 100</div>
    </div>
  </div>
  <div class="formula-note">
    <b>Formula:</b> GPA = Σ(Grade Points × Credits) ÷ Σ(Credits)<br>
    Score → Grade auto-syncs when you type a score.
  </div>
</div>

<!-- Grade Reference -->
<div class="card">
  <div class="card-title">Grade Reference Table</div>
  <table class="ref-table" id="refTable"></table>
</div>

<!-- Target GPA -->
<div class="card">
  <div class="card-title">Target GPA Calculator</div>
  <div class="tg-grid">
    <div class="tg-field">
      <label>Credits Earned So Far</label>
      <input type="number" id="curCredits" placeholder="e.g. 60" min="0" oninput="calcTarget()">
    </div>
    <div class="tg-field">
      <label>Current GPA</label>
      <input type="number" id="curGpa" placeholder="e.g. 3.50" step="0.01" oninput="calcTarget()">
    </div>
    <div class="tg-field">
      <label>Credits This Semester</label>
      <input type="number" id="addCredits" placeholder="e.g. 18" min="0" oninput="calcTarget()">
    </div>
    <div class="tg-field">
      <label>Target GPA</label>
      <input type="number" id="targetGpa" placeholder="e.g. 3.80" step="0.01" oninput="calcTarget()">
    </div>
  </div>
  <div class="target-result" id="targetResult">Enter your current GPA and target GPA to see what you need this semester.</div>
</div>

<!-- Reset -->
<div style="margin: 0 12px 12px;">
  <button class="reset-btn" onclick="resetAll()">🔄 Reset All</button>
</div>

<footer>Korean University GPA / CGPA Calculator &nbsp;·&nbsp; Weighted Average Method<br>by <b style="color:#03a849">Yaseen Rahman</b></footer>

<script>
let scale = '4.3';
let rowCount = 0;

// Standard Korean university grading scales
const scales = {
  '4.3': [
    { grade: 'A+', points: 4.3, minScore: 95 },
    { grade: 'A0', points: 4.0, minScore: 90 },
    { grade: 'B+', points: 3.3, minScore: 85 },
    { grade: 'B0', points: 3.0, minScore: 80 },
    { grade: 'C+', points: 2.3, minScore: 75 },
    { grade: 'C0', points: 2.0, minScore: 70 },
    { grade: 'D+', points: 1.3, minScore: 65 },
    { grade: 'D0', points: 1.0, minScore: 60 },
    { grade: 'F',  points: 0.0, minScore: 0  },
  ],
  '4.5': [
    { grade: 'A+', points: 4.5, minScore: 95 },
    { grade: 'A0', points: 4.0, minScore: 90 },
    { grade: 'B+', points: 3.5, minScore: 85 },
    { grade: 'B0', points: 3.0, minScore: 80 },
    { grade: 'C+', points: 2.5, minScore: 75 },
    { grade: 'C0', points: 2.0, minScore: 70 },
    { grade: 'D+', points: 1.5, minScore: 65 },
    { grade: 'D0', points: 1.0, minScore: 60 },
    { grade: 'F',  points: 0.0, minScore: 0  },
  ],
  '4.0': [
    { grade: 'A+', points: 4.0, minScore: 95 },
    { grade: 'A0', points: 3.7, minScore: 90 },
    { grade: 'B+', points: 3.3, minScore: 85 },
    { grade: 'B0', points: 3.0, minScore: 80 },
    { grade: 'C+', points: 2.3, minScore: 75 },
    { grade: 'C0', points: 2.0, minScore: 70 },
    { grade: 'D+', points: 1.3, minScore: 65 },
    { grade: 'D0', points: 1.0, minScore: 60 },
    { grade: 'F',  points: 0.0, minScore: 0  },
  ]
};

function setScale(s) {
  scale = s;
  ['43','45','40'].forEach(k =>
    document.getElementById('scale'+k).classList.toggle('active', s === k.replace('4','4.').replace('3','3').replace('5','5').replace('0','0'))
  );
  document.getElementById('scale43').classList.toggle('active', s==='4.3');
  document.getElementById('scale45').classList.toggle('active', s==='4.5');
  document.getElementById('scale40').classList.toggle('active', s==='4.0');
  document.getElementById('maxScale').textContent = s;

  // Re-sync all grade selects, try to preserve current selection by points
  document.querySelectorAll('.grade-select').forEach(sel => {
    const cur = sel.value;
    sel.innerHTML = gradeOptions();
    // Try to keep same points value; if not available, keep closest
    const opts = Array.from(sel.options).map(o => parseFloat(o.value));
    const closest = opts.reduce((a, b) => Math.abs(b - parseFloat(cur)) < Math.abs(a - parseFloat(cur)) ? b : a);
    sel.value = closest;
  });

  buildRefTable();
  calculate();
}

function gradeOptions() {
  return scales[scale].map(g =>
    `<option value="${g.points}">${g.grade} &nbsp;(${g.points})</option>`
  ).join('');
}

function addRow(gradePts = null, credits = '', score = '', courseName = '') {
  rowCount++;
  const id = rowCount;
  const div = document.createElement('div');
  div.className = 'row';
  div.id = 'row-' + id;
  div.innerHTML = `
    <input type="text" class="course-input" placeholder="Course name" value="${courseName}">
    <select class="grade-select" onchange="calculate()">${gradeOptions()}</select>
    <input type="number" class="credits-input" placeholder="Cr." min="0" max="9" step="0.5" value="${credits}" oninput="calculate()">
    <input type="number" class="score-input" placeholder="0–100" min="0" max="100" value="${score}" oninput="syncGradeFromScore(this, ${id})">
    <button class="delete-btn" onclick="deleteRow(${id})" title="Remove">×</button>
  `;
  document.getElementById('rows').appendChild(div);
  if (gradePts !== null) {
    div.querySelector('.grade-select').value = gradePts;
  }
  calculate();
}

function syncGradeFromScore(input, id) {
  const val = parseFloat(input.value);
  if (isNaN(val) || input.value === '') { calculate(); return; }
  const list = scales[scale];
  // Walk from highest to lowest; first match wins
  let matched = list[list.length - 1]; // default F
  for (let g of list) {
    if (val >= g.minScore) { matched = g; break; }
  }
  const sel = document.querySelector(`#row-${id} .grade-select`);
  sel.value = matched.points;
  calculate();
}

function deleteRow(id) {
  const el = document.getElementById('row-' + id);
  if (el) el.remove();
  calculate();
}

function calculate() {
  const rows = document.querySelectorAll('.row');
  let totalWeightedPoints = 0;
  let totalCredits = 0;
  let totalScore = 0;
  let scoreCount = 0;

  rows.forEach(row => {
    const gradePoints = parseFloat(row.querySelector('.grade-select').value);
    const credits = parseFloat(row.querySelector('.credits-input').value);
    const score = parseFloat(row.querySelector('.score-input').value);

    // GPA calculation: only count rows with valid credit hours > 0
    if (!isNaN(credits) && credits > 0 && !isNaN(gradePoints)) {
      totalWeightedPoints += gradePoints * credits;
      totalCredits += credits;
    }
    // Average score: count all rows that have a score entered
    if (!isNaN(score) && row.querySelector('.score-input').value !== '') {
      totalScore += score;
      scoreCount++;
    }
  });

  // Weighted GPA = Σ(points × credits) / Σ(credits)
  const gpa = totalCredits > 0 ? (totalWeightedPoints / totalCredits) : 0;

  document.getElementById('gpaVal').textContent = gpa.toFixed(2);
  document.getElementById('creditsVal').textContent = totalCredits % 1 === 0
    ? totalCredits.toString()
    : totalCredits.toFixed(1);
  document.getElementById('pctVal').textContent = scoreCount > 0
    ? (totalScore / scoreCount).toFixed(1)
    : '—';

  calcTarget();
}

function calcTarget() {
  const curC = parseFloat(document.getElementById('curCredits').value);
  const curG = parseFloat(document.getElementById('curGpa').value);
  const addC = parseFloat(document.getElementById('addCredits').value);
  const tarG = parseFloat(document.getElementById('targetGpa').value);
  const max  = parseFloat(scale);
  const el   = document.getElementById('targetResult');

  if (isNaN(curC) || isNaN(curG) || isNaN(addC) || isNaN(tarG)) {
    el.textContent = 'Enter your current GPA and target GPA to see what you need this semester.';
    el.className = 'target-result';
    return;
  }
  if (addC <= 0) {
    el.textContent = 'Please enter a valid number of credits for this semester.';
    el.className = 'target-result warn';
    return;
  }

  // Needed GPA = (target × totalCredits − current × currentCredits) / semesterCredits
  const needed = ((tarG * (curC + addC)) - (curG * curC)) / addC;

  if (needed > max) {
    el.innerHTML = `⚠️ <b>Goal not achievable.</b> You would need a <b>${needed.toFixed(2)}</b> this semester, but the maximum is <b>${max}</b> on this scale.`;
    el.className = 'target-result warn';
  } else if (needed <= 0) {
    el.innerHTML = `✅ <b>Already on track!</b> Even with a 0.00 this semester you'll hit your target GPA.`;
    el.className = 'target-result ok';
  } else {
    el.innerHTML = `📌 You need at least <b>${needed.toFixed(2)} / ${max}</b> this semester to reach a cumulative GPA of <b>${tarG}</b>.`;
    el.className = 'target-result ok';
  }
}

function buildRefTable() {
  const list = scales[scale];
  const t = document.getElementById('refTable');
  t.innerHTML = `<tr>
    <th>Grade</th>
    <th>Points</th>
    <th>Score Range</th>
    <th>Letter</th>
  </tr>`;
  list.forEach((g, i) => {
    const cls = g.grade.startsWith('A') ? 'grade-A'
              : g.grade.startsWith('B') ? 'grade-B'
              : g.grade.startsWith('C') ? 'grade-C'
              : g.grade.startsWith('D') ? 'grade-D' : 'grade-F';
    // Score range: from this grade's minScore up to (next grade's minScore - 1)
    const prevGrade = list[i - 1]; // the grade above (higher score)
    const upperBound = prevGrade ? prevGrade.minScore - 1 : 100;
    const range = g.grade === 'F'
      ? '0 – 59'
      : `${g.minScore} – ${upperBound}`;
    const letter = g.grade === 'F' ? 'F'
                 : g.grade.includes('+') ? g.grade.replace('0','')
                 : g.grade.replace('0', '');
    t.innerHTML += `<tr>
      <td><span class="grade-badge ${cls}">${g.grade}</span></td>
      <td><b>${g.points}</b></td>
      <td>${range}</td>
      <td>${letter}</td>
    </tr>`;
  });
}

function resetAll() {
  document.getElementById('rows').innerHTML = '';
  rowCount = 0;
  document.getElementById('curCredits').value = '';
  document.getElementById('curGpa').value = '';
  document.getElementById('addCredits').value = '';
  document.getElementById('targetGpa').value = '';
  addRow(); addRow(); addRow();
}

// Initialize
buildRefTable();
addRow(null, 3, '', '');
addRow(null, 3, '', '');
addRow(null, 3, '', '');
</script>
</body>
</html>
