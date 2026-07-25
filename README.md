
html_code = '''<index.html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Challenge Tracker</title>
<style>
/* ===== APPLE-STYLE DESIGN SYSTEM ===== */
:root {
  --apple-blue: #007AFF;
  --apple-green: #34C759;
  --apple-red: #FF3B30;
  --apple-orange: #FF9500;
  --apple-purple: #AF52DE;
  --apple-teal: #5AC8FA;
  --apple-yellow: #FFCC00;
  --apple-pink: #FF2D55;
  --apple-indigo: #5856D6;
  --bg: #F2F2F7;
  --card: #FFFFFF;
  --text-primary: #000000;
  --text-secondary: #8E8E93;
  --text-tertiary: #C7C7CC;
  --separator: #E5E5EA;
  --radius-lg: 16px;
  --radius-md: 12px;
  --radius-sm: 10px;
  --radius-xs: 8px;
  --shadow: 0 1px 3px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.06);
  --shadow-lg: 0 4px 20px rgba(0,0,0,0.08);
}

* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
html { -webkit-text-size-adjust: 100%; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Helvetica Neue", Arial, sans-serif;
  background: var(--bg);
  color: var(--text-primary);
  line-height: 1.47059;
  font-weight: 400;
  letter-spacing: -0.022em;
  padding-bottom: 40px;
  -webkit-font-smoothing: antialiased;
}

/* ===== UTILITY ===== */
.container { max-width: 680px; margin: 0 auto; padding: 0 16px; }
.hidden { display: none !important; }

/* ===== HEADER / STATS ===== */
.header-stats {
  display: flex;
  gap: 10px;
  margin: 16px 0 20px;
}
.stat-pill {
  flex: 1;
  background: var(--card);
  border-radius: var(--radius-lg);
  padding: 14px 12px;
  text-align: center;
  box-shadow: var(--shadow);
  transition: transform 0.2s ease;
}
.stat-pill:active { transform: scale(0.97); }
.stat-pill .value {
  font-size: 26px;
  font-weight: 600;
  letter-spacing: -0.021em;
  line-height: 1.1;
}
.stat-pill .label {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 4px;
  font-weight: 500;
}
.stat-pill .sub {
  font-size: 11px;
  color: var(--text-tertiary);
  margin-top: 2px;
}

.xp-track {
  margin-top: 6px;
  height: 4px;
  background: var(--separator);
  border-radius: 2px;
  overflow: hidden;
}
.xp-track-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--apple-blue), var(--apple-teal));
  border-radius: 2px;
  transition: width 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

/* ===== SECTIONS ===== */
.section {
  margin-bottom: 20px;
}
.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 4px;
  margin-bottom: 10px;
}
.section-title {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: -0.021em;
}
.section-action {
  font-size: 15px;
  color: var(--apple-blue);
  font-weight: 500;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px 8px;
}

/* ===== CARDS ===== */
.card {
  background: var(--card);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  overflow: hidden;
  margin-bottom: 10px;
  transition: transform 0.15s ease;
}
.card:active { transform: scale(0.99); }

.card-row {
  display: flex;
  align-items: center;
  padding: 14px 16px;
  gap: 12px;
  border-bottom: 0.5px solid var(--separator);
}
.card-row:last-child { border-bottom: none; }

.card-icon {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 18px;
}
.card-content { flex: 1; min-width: 0; }
.card-title {
  font-size: 16px;
  font-weight: 600;
  letter-spacing: -0.021em;
}
.card-subtitle {
  font-size: 13px;
  color: var(--text-secondary);
  margin-top: 1px;
}
.card-chevron {
  color: var(--text-tertiary);
  font-size: 14px;
  flex-shrink: 0;
}

/* ===== PROGRESS ===== */
.progress-section {
  padding: 12px 16px 14px;
}
.progress-bar-bg {
  height: 6px;
  background: var(--separator);
  border-radius: 3px;
  overflow: hidden;
  margin-top: 8px;
}
.progress-bar-fill {
  height: 100%;
  border-radius: 3px;
  transition: width 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.progress-meta {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 6px;
  font-weight: 500;
}

/* ===== BUTTONS ===== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 10px 18px;
  border-radius: var(--radius-md);
  font-size: 15px;
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: all 0.15s ease;
  letter-spacing: -0.01em;
}
.btn:active { transform: scale(0.96); opacity: 0.9; }
.btn-primary {
  background: var(--apple-blue);
  color: white;
}
.btn-success {
  background: var(--apple-green);
  color: white;
}
.btn-danger {
  background: var(--apple-red);
  color: white;
}
.btn-ghost {
  background: var(--separator);
  color: var(--text-primary);
}
.btn-outline {
  background: transparent;
  color: var(--apple-blue);
  border: 1.5px solid var(--apple-blue);
}

.btn-large {
  width: 100%;
  padding: 14px;
  font-size: 17px;
  border-radius: var(--radius-md);
}

/* ===== FOCUS MODE ===== */
.focus-hero {
  background: linear-gradient(135deg, #1c1c1e 0%, #2c2c2e 100%);
  border-radius: var(--radius-lg);
  padding: 24px 20px;
  color: white;
  text-align: center;
  margin-bottom: 16px;
  box-shadow: var(--shadow-lg);
}
.focus-hero .focus-label {
  font-size: 13px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: rgba(255,255,255,0.5);
  font-weight: 600;
  margin-bottom: 12px;
}
.focus-hero .focus-time {
  font-size: 64px;
  font-weight: 200;
  letter-spacing: -0.03em;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum";
}
.focus-hero .focus-sub {
  font-size: 15px;
  color: rgba(255,255,255,0.6);
  margin-top: 8px;
}

/* App Grid for Focus Selection */
.app-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  padding: 4px;
}
.app-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 12px 4px;
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all 0.15s ease;
  border: 2px solid transparent;
  background: var(--card);
}
.app-item:active { transform: scale(0.94); }
.app-item.selected {
  border-color: var(--apple-red);
  background: rgba(255, 59, 48, 0.06);
}
.app-item .app-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  background: var(--bg);
}
.app-item.selected .app-icon {
  opacity: 0.4;
  position: relative;
}
.app-item.selected .app-icon::after {
  content: "🔒";
  position: absolute;
  font-size: 20px;
  opacity: 1;
}
.app-item .app-name {
  font-size: 11px;
  color: var(--text-secondary);
  font-weight: 500;
  text-align: center;
}

/* Duration Pills */
.duration-row {
  display: flex;
  gap: 8px;
  justify-content: center;
  margin: 16px 0;
}
.duration-pill {
  padding: 8px 16px;
  border-radius: 20px;
  border: 1.5px solid var(--separator);
  background: var(--card);
  font-size: 14px;
  font-weight: 600;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.15s ease;
}
.duration-pill.active {
  background: var(--apple-blue);
  color: white;
  border-color: var(--apple-blue);
}
.duration-pill:active { transform: scale(0.95); }

/* ===== FULLSCREEN FOCUS OVERLAY ===== */
.focus-overlay {
  position: fixed;
  inset: 0;
  background: #000;
  z-index: 1000;
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
  padding: 40px 24px;
}
.focus-overlay.active { display: flex; }
.focus-overlay .focus-icon {
  font-size: 72px;
  margin-bottom: 24px;
  animation: pulse 2s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.1); opacity: 0.8; }
}
.focus-overlay .focus-timer {
  font-size: 80px;
  font-weight: 200;
  letter-spacing: -0.03em;
  font-variant-numeric: tabular-nums;
  line-height: 1;
  margin-bottom: 8px;
}
.focus-overlay .focus-task-name {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 8px;
  opacity: 0.9;
}
.focus-overlay .focus-message {
  font-size: 15px;
  color: rgba(255,255,255,0.5);
  margin-bottom: 40px;
  max-width: 280px;
}
.focus-overlay .focus-apps-locked {
  display: flex;
  gap: 12px;
  margin-bottom: 40px;
  flex-wrap: wrap;
  justify-content: center;
}
.focus-overlay .locked-app {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: rgba(255,255,255,0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  opacity: 0.5;
}
.focus-overlay .focus-btn {
  padding: 14px 40px;
  border-radius: 30px;
  border: 1.5px solid rgba(255,255,255,0.3);
  background: transparent;
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}
.focus-overlay .focus-btn:hover {
  background: rgba(255,255,255,0.1);
}

/* ===== MODALS ===== */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  display: none;
  align-items: flex-end;
  justify-content: center;
  z-index: 500;
  padding: 0;
}
.modal-overlay.active { display: flex; }
.modal-sheet {
  background: var(--card);
  border-radius: var(--radius-lg) var(--radius-lg) 0 0;
  width: 100%;
  max-width: 680px;
  padding: 20px 16px 32px;
  animation: slideUp 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  max-height: 90vh;
  overflow-y: auto;
}
@keyframes slideUp {
  from { transform: translateY(100%); }
  to { transform: translateY(0); }
}
.modal-title {
  font-size: 20px;
  font-weight: 700;
  text-align: center;
  margin-bottom: 20px;
  letter-spacing: -0.021em;
}
.modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--separator);
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 16px;
  color: var(--text-secondary);
}

.form-group { margin-bottom: 16px; }
.form-label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 6px;
  text-transform: uppercase;
  letter-spacing: 0.03em;
}
.form-input {
  width: 100%;
  padding: 12px 14px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--separator);
  background: var(--bg);
  font-size: 16px;
  color: var(--text-primary);
  outline: none;
  transition: border-color 0.15s ease;
  font-family: inherit;
}
.form-input:focus { border-color: var(--apple-blue); }

/* ===== ACHIEVEMENTS ===== */
.achievements-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.achievement-item {
  background: var(--card);
  border-radius: var(--radius-md);
  padding: 16px 8px;
  text-align: center;
  box-shadow: var(--shadow);
  opacity: 0.35;
  transition: all 0.2s ease;
}
.achievement-item.unlocked {
  opacity: 1;
}
.achievement-item .ach-icon {
  font-size: 28px;
  margin-bottom: 6px;
}
.achievement-item .ach-name {
  font-size: 12px;
  font-weight: 600;
  line-height: 1.2;
}
.achievement-item .ach-desc {
  font-size: 11px;
  color: var(--text-secondary);
  margin-top: 2px;
}

/* ===== HEATMAP ===== */
.heatmap-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  padding: 4px;
}
.heat-cell {
  aspect-ratio: 1;
  border-radius: 4px;
  background: var(--separator);
  transition: all 0.2s ease;
}
.heat-cell.active {
  background: var(--apple-blue);
}
.heat-cell.today {
  box-shadow: 0 0 0 2px var(--apple-blue);
}

/* ===== WEEKLY CHART ===== */
.weekly-chart {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  height: 100px;
  padding: 8px 4px;
}
.week-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}
.week-bar-track {
  width: 100%;
  height: 80px;
  background: var(--separator);
  border-radius: 6px;
  position: relative;
  overflow: hidden;
}
.week-bar-fill {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(180deg, var(--apple-blue), var(--apple-teal));
  border-radius: 0 0 6px 6px;
  transition: height 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.week-label {
  font-size: 11px;
  color: var(--text-secondary);
  font-weight: 500;
}

/* ===== FOCUS TASK SELECTION ===== */
.task-select-row {
  display: flex;
  align-items: center;
  padding: 12px 16px;
  gap: 12px;
  border-bottom: 0.5px solid var(--separator);
  cursor: pointer;
  transition: background 0.1s;
}
.task-select-row:active { background: var(--bg); }
.task-select-row:last-child { border-bottom: none; }
.task-select-radio {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2px solid var(--separator);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.15s ease;
}
.task-select-radio.active {
  border-color: var(--apple-blue);
  background: var(--apple-blue);
}
.task-select-radio.active::after {
  content: "";
  width: 8px;
  height: 8px;
  background: white;
  border-radius: 50%;
}

/* ===== CELEBRATION ===== */
.celebrate-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(20px);
  z-index: 2000;
  display: none;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  color: white;
  text-align: center;
  padding: 40px;
}
.celebrate-overlay.active { display: flex; }
.celebrate-emoji { font-size: 64px; margin-bottom: 16px; }
.celebrate-title { font-size: 32px; font-weight: 700; margin-bottom: 8px; }
.celebrate-sub { font-size: 17px; opacity: 0.7; margin-bottom: 24px; }
.celebrate-xp {
  font-size: 48px;
  font-weight: 700;
  background: linear-gradient(135deg, var(--apple-blue), var(--apple-teal));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 24px;
}

/* ===== EMPTY STATE ===== */
.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-secondary);
}
.empty-state .empty-icon { font-size: 48px; margin-bottom: 12px; opacity: 0.5; }
.empty-state .empty-title { font-size: 17px; font-weight: 600; margin-bottom: 4px; color: var(--text-primary); }
.empty-state .empty-desc { font-size: 14px; }

/* ===== TOAST ===== */
.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%) translateY(100px);
  background: rgba(0,0,0,0.85);
  color: white;
  padding: 12px 20px;
  border-radius: 100px;
  font-size: 14px;
  font-weight: 500;
  z-index: 3000;
  opacity: 0;
  transition: all 0.3s ease;
  white-space: nowrap;
}
.toast.show {
  transform: translateX(-50%) translateY(0);
  opacity: 1;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 400px) {
  .app-grid { grid-template-columns: repeat(3, 1fr); }
  .achievements-grid { grid-template-columns: repeat(2, 1fr); }
  .focus-overlay .focus-timer { font-size: 56px; }
}

/* Scrollbar styling */
::-webkit-scrollbar { width: 0; height: 0; }
</style>
</head>
<body>

<div class="container">

<!-- ===== HEADER STATS ===== -->
<div class="header-stats">
  <div class="stat-pill">
    <div class="value" id="xpVal">0</div>
    <div class="label">XP</div>
    <div class="xp-track"><div class="xp-track-fill" id="xpBar" style="width:0%"></div></div>
    <div class="sub" id="xpSub">Novice</div>
  </div>
  <div class="stat-pill">
    <div class="value" id="levelVal">1</div>
    <div class="label">Level</div>
    <div class="sub" id="levelName">Novice</div>
  </div>
  <div class="stat-pill">
    <div class="value" style="color: var(--apple-orange)" id="streakVal">0</div>
    <div class="label">Streak</div>
    <div class="sub">days</div>
  </div>
</div>

<!-- ===== FOCUS MODE HERO ===== -->
<div class="focus-hero" id="focusHero">
  <div class="focus-label">Focus Mode</div>
  <div class="focus-time" id="focusTimerDisplay">25:00</div>
  <div class="focus-sub" id="focusSub">Select apps to block & start focusing</div>

  <!-- App Selection -->
  <div class="app-grid" id="appGrid" style="margin: 16px 0;">
    <div class="app-item" data-app="instagram" onclick="toggleApp(this)">
      <div class="app-icon">📸</div>
      <div class="app-name">Instagram</div>
    </div>
    <div class="app-item" data-app="tiktok" onclick="toggleApp(this)">
      <div class="app-icon">🎵</div>
      <div class="app-name">TikTok</div>
    </div>
    <div class="app-item" data-app="youtube" onclick="toggleApp(this)">
      <div class="app-icon">▶️</div>
      <div class="app-name">YouTube</div>
    </div>
    <div class="app-item" data-app="games" onclick="toggleApp(this)">
      <div class="app-icon">🎮</div>
      <div class="app-name">Games</div>
    </div>
    <div class="app-item" data-app="twitter" onclick="toggleApp(this)">
      <div class="app-icon">🐦</div>
      <div class="app-name">X / Twitter</div>
    </div>
    <div class="app-item" data-app="snapchat" onclick="toggleApp(this)">
      <div class="app-icon">👻</div>
      <div class="app-name">Snapchat</div>
    </div>
    <div class="app-item" data-app="netflix" onclick="toggleApp(this)">
      <div class="app-icon">🍿</div>
      <div class="app-name">Netflix</div>
    </div>
    <div class="app-item" data-app="whatsapp" onclick="toggleApp(this)">
      <div class="app-icon">💬</div>
      <div class="app-name">WhatsApp</div>
    </div>
  </div>

  <!-- Duration Selection -->
  <div class="duration-row">
    <button class="duration-pill" data-min="15" onclick="setDuration(15, this)">15m</button>
    <button class="duration-pill active" data-min="25" onclick="setDuration(25, this)">25m</button>
    <button class="duration-pill" data-min="45" onclick="setDuration(45, this)">45m</button>
    <button class="duration-pill" data-min="60" onclick="setDuration(60, this)">1h</button>
    <button class="duration-pill" data-min="120" onclick="setDuration(120, this)">2h</button>
  </div>

  <!-- Task Selection for Focus -->
  <div style="text-align: left; margin-top: 16px;">
    <div style="font-size: 13px; color: rgba(255,255,255,0.5); font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 8px;">Link to challenge</div>
    <div id="focusTaskSelector" style="background: rgba(255,255,255,0.08); border-radius: 12px; overflow: hidden;">
      <div style="padding: 12px; color: rgba(255,255,255,0.4); font-size: 14px; text-align: center;">No challenges yet. Add one below.</div>
    </div>
  </div>

  <button class="btn btn-success btn-large" style="margin-top: 20px;" id="startFocusBtn" onclick="startFocusMode()">
    ▶ Start Focus Session
  </button>
  <div style="font-size: 12px; color: rgba(255,255,255,0.35); margin-top: 10px; line-height: 1.4;">
    This website cannot block apps on your device.<br>Use iOS Screen Time or Android Digital Wellbeing for real blocking.
  </div>
</div>

<!-- ===== ACTIVE CHALLENGES ===== -->
<div class="section">
  <div class="section-header">
    <div class="section-title">Challenges</div>
    <button class="section-action" onclick="openTaskModal()">+ Add</button>
  </div>
  <div id="tasksList"></div>
</div>

<!-- ===== WEEKLY REPORT ===== -->
<div class="section">
  <div class="section-header">
    <div class="section-title">This Week</div>
  </div>
  <div class="card">
    <div class="weekly-chart" id="weeklyChart"></div>
  </div>
</div>

<!-- ===== ACHIEVEMENTS ===== -->
<div class="section">
  <div class="section-header">
    <div class="section-title">Achievements</div>
  </div>
  <div class="achievements-grid" id="achievementsGrid"></div>
</div>

<!-- ===== HEATMAP ===== -->
<div class="section">
  <div class="section-header">
    <div class="section-title">Activity</div>
  </div>
  <div class="card">
    <div class="heatmap-grid" id="heatmapGrid"></div>
  </div>
</div>

</div><!-- /container -->

<!-- ===== FULLSCREEN FOCUS OVERLAY ===== -->
<div class="focus-overlay" id="focusOverlay">
  <div class="focus-icon">🎯</div>
  <div class="focus-task-name" id="overlayTaskName">Reading</div>
  <div class="focus-timer" id="overlayTimer">25:00</div>
  <div class="focus-message" id="overlayMessage">Stay focused. These apps are locked.</div>
  <div class="focus-apps-locked" id="overlayApps"></div>
  <button class="focus-btn" onclick="endFocusEarly()">Give Up</button>
  <div style="margin-top: 16px; font-size: 12px; color: rgba(255,255,255,0.3);">
    Closing this tab will break your streak
  </div>
</div>

<!-- ===== CELEBRATION OVERLAY ===== -->
<div class="celebrate-overlay" id="celebrateOverlay">
  <div class="celebrate-emoji" id="celebrateEmoji">🎉</div>
  <div class="celebrate-title" id="celebrateTitle">Focus Complete!</div>
  <div class="celebrate-sub" id="celebrateSub">Great job staying focused</div>
  <div class="celebrate-xp" id="celebrateXP">+25 XP</div>
  <button class="btn btn-primary" style="padding: 12px 32px; font-size: 17px;" onclick="closeCelebrate()">Continue</button>
</div>

<!-- ===== ADD TASK MODAL ===== -->
<div class="modal-overlay" id="taskModal">
  <div class="modal-sheet">
    <div class="modal-title">New Challenge</div>
    <div class="form-group">
      <label class="form-label">Name</label>
      <input class="form-input" id="taskName" placeholder="e.g. Read 20 books">
    </div>
    <div class="form-group">
      <label class="form-label">Target (hours)</label>
      <input class="form-input" id="taskTarget" type="number" min="1" step="0.5" placeholder="20">
    </div>
    <div class="form-group">
      <label class="form-label">Category</label>
      <select class="form-input" id="taskCategory">
        <option value="reading">Reading</option>
        <option value="english">English</option>
        <option value="coding">Coding</option>
        <option value="exercise">Exercise</option>
        <option value="design">Design</option>
        <option value="math">Math</option>
        <option value="other">Other</option>
      </select>
    </div>
    <div style="display: flex; gap: 10px;">
      <button class="btn btn-ghost" style="flex: 1;" onclick="closeTaskModal()">Cancel</button>
      <button class="btn btn-primary" style="flex: 1;" onclick="saveTask()">Save</button>
    </div>
  </div>
</div>

<!-- ===== LOG TIME MODAL ===== -->
<div class="modal-overlay" id="logModal">
  <div class="modal-sheet">
    <div class="modal-title">Log Time</div>
    <div class="form-group">
      <label class="form-label">Hours today</label>
      <input class="form-input" id="logHours" type="number" step="0.1" min="0.1" placeholder="1.5">
    </div>
    <div style="display: flex; gap: 10px;">
      <button class="btn btn-ghost" style="flex: 1;" onclick="closeLogModal()">Cancel</button>
      <button class="btn btn-primary" style="flex: 1;" onclick="saveLog()">Log</button>
    </div>
  </div>
</div>

<!-- ===== TOAST ===== -->
<div class="toast" id="toast"></div>

<script>
// ===== DATA =====
const LEVELS = [
  { name: 'Novice', xp: 0 },
  { name: 'Apprentice', xp: 100 },
  { name: 'Scholar', xp: 300 },
  { name: 'Expert', xp: 600 },
  { name: 'Master', xp: 1000 },
  { name: 'Legend', xp: 1600 }
];

const CAT_COLORS = {
  reading: { bg: '#007AFF', light: '#E5F1FF' },
  english: { bg: '#FF3B30', light: '#FFE5E5' },
  coding: { bg: '#34C759', light: '#E5F9EC' },
  exercise: { bg: '#FF9500', light: '#FFF4E5' },
  design: { bg: '#AF52DE', light: '#F5E5FF' },
  math: { bg: '#5856D6', light: '#E5E5FF' },
  other: { bg: '#8E8E93', light: '#F2F2F7' }
};

const APP_ICONS = {
  instagram: '📸', tiktok: '🎵', youtube: '▶️', games: '🎮',
  twitter: '🐦', snapchat: '👻', netflix: '🍿', whatsapp: '💬'
};

let tasks = [
  { id: 1, name: 'Read books', target: 20, current: 7.5, category: 'reading', logs: {'2026-07-19':2,'2026-07-20':3,'2026-07-21':2.5} },
  { id: 2, name: 'Learn English', target: 30, current: 12, category: 'english', logs: {'2026-07-18':1.5,'2026-07-19':2,'2026-07-20':3,'2026-07-21':5.5} },
  { id: 3, name: 'Coding practice', target: 15, current: 3, category: 'coding', logs: {'2026-07-20':1.5,'2026-07-21':1.5} }
];

let xp = 0, streak = 0, editingId = null, loggingId = null, prevLevelIdx = -1;
let focusDuration = 25;
let selectedApps = new Set();
let focusTaskId = null;
let focusTimer = null;
let focusSeconds = 0;
let focusActive = false;

// ===== UTILS =====
function getToday() { return new Date().toISOString().slice(0,10); }
function getLevel(x) { for(let i=LEVELS.length-1;i>=0;i--) if(x>=LEVELS[i].xp) return LEVELS[i]; return LEVELS[0]; }
function getLevelIdx(x) { for(let i=LEVELS.length-1;i>=0;i--) if(x>=LEVELS[i].xp) return i; return 0; }
function calcXP() {
  let total = 0;
  tasks.forEach(t => {
    Object.values(t.logs||{}).forEach(h => total += h*10);
    if(t.current >= t.target) total += 100;
  });
  return Math.floor(total);
}
function calcStreak() {
  const dates = new Set();
  tasks.forEach(t => Object.entries(t.logs||{}).forEach(([d,h]) => { if(h>=1) dates.add(d); }));
  if(!dates.size) return 0;
  const sorted = Array.from(dates).sort();
  let s = 1;
  for(let i=sorted.length-2;i>=0;i--) {
    const a = new Date(sorted[i+1]), b = new Date(sorted[i]);
    if((a-b)/864e5 === 1) s++; else break;
  }
  const today = getToday();
  const last = sorted[sorted.length-1];
  const yesterday = new Date(Date.now()-864e5).toISOString().slice(0,10);
  if(last !== today && last !== yesterday) return 0;
  return s;
}
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}
function playSound(type) {
  try {
    const ctx = new(window.AudioContext||window.webkitAudioContext)();
    const o = ctx.createOscillator(), g = ctx.createGain();
    o.connect(g); g.connect(ctx.destination);
    if(type === 'start') {
      o.type='sine'; o.frequency.setValueAtTime(523,ctx.currentTime);
      o.frequency.setValueAtTime(659,ctx.currentTime+.1);
      g.gain.setValueAtTime(.12,ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.3);
      o.start(); o.stop(ctx.currentTime+.3);
    } else if(type === 'done') {
      o.type='triangle';
      [523,659,784,1047,1319].forEach((f,i) => o.frequency.setValueAtTime(f,ctx.currentTime+i*.12));
      g.gain.setValueAtTime(.12,ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.7);
      o.start(); o.stop(ctx.currentTime+.7);
    } else if(type === 'tick') {
      o.type='sine'; o.frequency.setValueAtTime(880,ctx.currentTime);
      g.gain.setValueAtTime(.03,ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.05);
      o.start(); o.stop(ctx.currentTime+.05);
    }
  } catch(e){}
}

// ===== FOCUS MODE =====
function toggleApp(el) {
  const app = el.dataset.app;
  if(selectedApps.has(app)) { selectedApps.delete(app); el.classList.remove('selected'); }
  else { selectedApps.add(app); el.classList.add('selected'); }
}
function setDuration(min, el) {
  focusDuration = min;
  document.querySelectorAll('.duration-pill').forEach(p => p.classList.remove('active'));
  el.classList.add('active');
  const m = String(min).padStart(2,'0');
  document.getElementById('focusTimerDisplay').textContent = m + ':00';
}
function selectFocusTask(id) {
  focusTaskId = id;
  document.querySelectorAll('.task-select-radio').forEach(r => r.classList.remove('active'));
  const el = document.querySelector(`.task-select-radio[data-task="${id}"]`);
  if(el) el.classList.add('active');
}
function renderFocusTaskSelector() {
  const el = document.getElementById('focusTaskSelector');
  const incomplete = tasks.filter(t => t.current < t.target);
  if(!incomplete.length) {
    el.innerHTML = '<div style="padding: 12px; color: rgba(255,255,255,0.4); font-size: 14px; text-align: center;">No active challenges. Add one below.</div>';
    return;
  }
  el.innerHTML = incomplete.map(t => {
    const c = CAT_COLORS[t.category] || CAT_COLORS.other;
    return `<div class="task-select-row" onclick="selectFocusTask(${t.id})">
      <div class="task-select-radio ${focusTaskId===t.id?'active':''}" data-task="${t.id}"></div>
      <div style="width: 32px; height: 32px; border-radius: 8px; background: ${c.bg}; display: flex; align-items: center; justify-content: center; color: white; font-size: 14px; flex-shrink: 0;">📚</div>
      <div style="flex: 1; min-width: 0;">
        <div style="font-size: 15px; font-weight: 600; color: white;">${t.name}</div>
        <div style="font-size: 12px; color: rgba(255,255,255,0.5);">${t.current.toFixed(1)}/${t.target}h · ${t.category}</div>
      </div>
    </div>`;
  }).join('');
  if(!focusTaskId && incomplete.length) focusTaskId = incomplete[0].id;
}

function startFocusMode() {
  if(!focusTaskId) { showToast('Select a challenge first'); return; }
  focusSeconds = focusDuration * 60;
  focusActive = true;
  playSound('start');

  const overlay = document.getElementById('focusOverlay');
  const task = tasks.find(t => t.id === focusTaskId);
  document.getElementById('overlayTaskName').textContent = task ? task.name : 'Focus';
  document.getElementById('overlayApps').innerHTML = Array.from(selectedApps).map(a =>
    `<div class="locked-app">${APP_ICONS[a]||'📱'}</div>`
  ).join('');
  overlay.classList.add('active');

  updateOverlayTimer();
  focusTimer = setInterval(() => {
    focusSeconds--;
    updateOverlayTimer();
    if(focusSeconds <= 0) completeFocus();
  }, 1000);

  // Warn if leaving
  window.addEventListener('beforeunload', beforeUnloadHandler);
}

function beforeUnloadHandler(e) {
  e.preventDefault();
  e.returnValue = '';
}

function updateOverlayTimer() {
  const m = Math.floor(focusSeconds / 60);
  const s = focusSeconds % 60;
  const text = String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0');
  document.getElementById('overlayTimer').textContent = text;
  document.title = text + ' · Focus';
  if(focusSeconds <= 10 && focusSeconds > 0) playSound('tick');
}

function endFocusEarly() {
  if(!confirm('Give up? Your streak will be affected.')) return;
  clearInterval(focusTimer);
  focusActive = false;
  window.removeEventListener('beforeunload', beforeUnloadHandler);
  document.getElementById('focusOverlay').classList.remove('active');
  document.title = 'Challenge Tracker';
  showToast('Focus session ended early');
}

function completeFocus() {
  clearInterval(focusTimer);
  focusActive = false;
  window.removeEventListener('beforeunload', beforeUnloadHandler);
  document.getElementById('focusOverlay').classList.remove('active');
  document.title = 'Challenge Tracker';
  playSound('done');

  const hours = focusDuration / 60;
  const task = tasks.find(t => t.id === focusTaskId);
  if(task) {
    task.logs = task.logs || {};
    task.logs[getToday()] = (task.logs[getToday()] || 0) + hours;
    task.current = Object.values(task.logs).reduce((a,b) => a+b, 0);
  }

  const xpGain = Math.floor(hours * 10);
  showCelebrate('Focus Complete!', `You focused for ${focusDuration} minutes`, `+${xpGain} XP`, '🎉');
  refresh();
}

function showCelebrate(title, sub, xpText, emoji) {
  document.getElementById('celebrateTitle').textContent = title;
  document.getElementById('celebrateSub').textContent = sub;
  document.getElementById('celebrateXP').textContent = xpText;
  document.getElementById('celebrateEmoji').textContent = emoji;
  document.getElementById('celebrateOverlay').classList.add('active');
}
function closeCelebrate() {
  document.getElementById('celebrateOverlay').classList.remove('active');
}

// ===== STATS =====
function updateStats() {
  xp = calcXP();
  streak = calcStreak();
  const lv = getLevel(xp);
  const li = getLevelIdx(xp);
  document.getElementById('xpVal').textContent = xp;
  document.getElementById('levelVal').textContent = li + 1;
  document.getElementById('levelName').textContent = lv.name;
  document.getElementById('xpSub').textContent = lv.name;
  document.getElementById('streakVal').textContent = streak;

  const next = LEVELS[li+1];
  if(next) {
    const prev = LEVELS[li];
    const pct = Math.min(100, ((xp - prev.xp) / (next.xp - prev.xp)) * 100);
    document.getElementById('xpBar').style.width = pct + '%';
  } else {
    document.getElementById('xpBar').style.width = '100%';
  }

  if(prevLevelIdx >= 0 && li > prevLevelIdx) {
    playSound('done');
    showCelebrate('Level Up!', `You reached ${lv.name}`, 'Keep going!', '⭐');
  }
  prevLevelIdx = li;
}

// ===== RENDER TASKS =====
function renderTasks() {
  const el = document.getElementById('tasksList');
  if(!tasks.length) {
    el.innerHTML = '<div class="empty-state"><div class="empty-icon">📋</div><div class="empty-title">No challenges yet</div><div class="empty-desc">Tap "+ Add" to create your first challenge</div></div>';
    return;
  }
  el.innerHTML = tasks.map(t => {
    const pct = Math.min(100, (t.current / t.target) * 100);
    const c = CAT_COLORS[t.category] || CAT_COLORS.other;
    const todayLog = t.logs && t.logs[getToday()] ? t.logs[getToday()] : 0;
    const done = t.current >= t.target;
    return `<div class="card ${done?'completed':''}" style="${done?'border: 1px solid var(--apple-green);':''}">
      <div class="card-row">
        <div class="card-icon" style="background: ${c.light}; color: ${c.bg};">📚</div>
        <div class="card-content">
          <div class="card-title">${t.name}</div>
          <div class="card-subtitle">${t.category} · ${t.current.toFixed(1)}/${t.target}h · Today: +${todayLog}h</div>
        </div>
        <div style="display: flex; gap: 6px; align-items: center;">
          ${!done ? `<button class="btn btn-success" style="padding: 6px 12px; font-size: 13px;" onclick="completeTask(${t.id})">✓ Done</button>` : ''}
          <button class="btn btn-ghost" style="padding: 6px 10px; font-size: 13px;" onclick="openLogModal(${t.id})">+ Log</button>
          <button class="btn btn-ghost" style="padding: 6px 10px; font-size: 13px;" onclick="openTaskModal(${t.id})">✎</button>
          <button class="btn btn-ghost" style="padding: 6px 10px; font-size: 13px; color: var(--apple-red);" onclick="deleteTask(${t.id})">🗑</button>
        </div>
      </div>
      <div class="progress-section">
        <div class="progress-bar-bg"><div class="progress-bar-fill" style="width: ${pct}%; background: ${done?'var(--apple-green)':c.bg};"></div></div>
        <div class="progress-meta"><span>${pct.toFixed(0)}% complete</span><span>${Math.max(0, t.target - t.current).toFixed(1)}h left</span></div>
      </div>
    </div>`;
  }).join('');
}

function completeTask(id) {
  const t = tasks.find(x => x.id === id);
  if(!t) return;
  if(t.current < t.target) {
    t.logs = t.logs || {};
    t.logs[getToday()] = (t.logs[getToday()] || 0) + (t.target - t.current);
    t.current = t.target;
  }
  playSound('done');
  showCelebrate('Challenge Complete!', t.name + ' is done', '+100 XP', '🏆');
  refresh();
}

// ===== WEEKLY =====
function renderWeekly() {
  const days = [];
  const today = new Date();
  for(let i=6; i>=0; i--) { const d = new Date(today); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
  const totals = days.map(d => { let s=0; tasks.forEach(t => s += (t.logs&&t.logs[d])||0); return s; });
  const max = Math.max(...totals, 1);
  const names = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
  document.getElementById('weeklyChart').innerHTML = days.map((d,i) => `
    <div class="week-col">
      <div class="week-label">${names[new Date(d).getDay()]}</div>
      <div class="week-bar-track">
        <div class="week-bar-fill" style="height: ${(totals[i]/max)*80}px;"></div>
      </div>
      <div class="week-label" style="font-weight: 600;">${totals[i].toFixed(1)}</div>
    </div>
  `).join('') + `<div style="width: 100%; text-align: center; margin-top: 8px; font-size: 13px; color: var(--text-secondary);">Total: <strong style="color: var(--text-primary);">${totals.reduce((a,b)=>a+b,0).toFixed(1)}h</strong> · Avg: <strong style="color: var(--text-primary);">${(totals.reduce((a,b)=>a+b,0)/7).toFixed(1)}h</strong>/day</div>`;
}

// ===== ACHIEVEMENTS =====
function renderAchievements() {
  const unlocked = new Set();
  if(tasks.length) unlocked.add('first');
  let totalH=0, readH=0, engH=0, codeH=0;
  tasks.forEach(t => {
    Object.values(t.logs||{}).forEach(h => {
      totalH += h;
      if(t.category==='reading') readH += h;
      if(t.category==='english') engH += h;
      if(t.category==='coding') codeH += h;
    });
    if(t.current >= t.target) unlocked.add('completionist');
  });
  if(readH >= 10) unlocked.add('bookworm');
  if(engH >= 10) unlocked.add('polyglot');
  if(codeH >= 10) unlocked.add('coder');
  if(streak >= 3) unlocked.add('consistent3');
  if(streak >= 7) unlocked.add('consistent7');
  if(totalH >= 50) unlocked.add('marathon');
  if(totalH >= 100) unlocked.add('century');

  const ACHS = [
    {id:'first', name:'First Step', desc:'Create a challenge', icon:'🌱'},
    {id:'bookworm', name:'Bookworm', desc:'10h reading', icon:'📚'},
    {id:'polyglot', name:'Polyglot', desc:'10h English', icon:'🌍'},
    {id:'coder', name:'Hacker', desc:'10h coding', icon:'💻'},
    {id:'consistent3', name:'On Fire', desc:'3-day streak', icon:'🔥'},
    {id:'consistent7', name:'Unstoppable', desc:'7-day streak', icon:'⚡'},
    {id:'marathon', name:'Marathon', desc:'50h total', icon:'🏃'},
    {id:'century', name:'Century', desc:'100h total', icon:'💯'},
    {id:'completionist', name:'Finisher', desc:'Complete a challenge', icon:'🏆'},
  ];

  document.getElementById('achievementsGrid').innerHTML = ACHS.map(a => `
    <div class="achievement-item ${unlocked.has(a.id)?'unlocked':''}">
      <div class="ach-icon">${a.icon}</div>
      <div class="ach-name">${a.name}</div>
      <div class="ach-desc">${a.desc}</div>
    </div>
  `).join('');
}

// ===== HEATMAP =====
function renderHeatmap() {
  const days = [];
  const today = new Date();
  for(let i=27; i>=0; i--) { const d = new Date(today); d.setDate(d.getDate()-i); days.push(d.toISOString().slice(0,10)); }
  const activity = new Map();
  tasks.forEach(t => Object.entries(t.logs||{}).forEach(([d,h]) => { if(h>=1) activity.set(d, (activity.get(d)||0)+1); }));
  document.getElementById('heatmapGrid').innerHTML = days.map(d => `
    <div class="heat-cell ${activity.get(d)?'active':''} ${d===getToday()?'today':''}" title="${d}"></div>
  `).join('');
}

// ===== MODALS =====
function openTaskModal(id=null) {
  editingId = id;
  const m = document.getElementById('taskModal');
  if(id) {
    const t = tasks.find(x => x.id === id);
    document.getElementById('taskName').value = t.name;
    document.getElementById('taskTarget').value = t.target;
    document.getElementById('taskCategory').value = t.category;
  } else {
    document.getElementById('taskName').value = '';
    document.getElementById('taskTarget').value = '';
    document.getElementById('taskCategory').value = 'reading';
  }
  m.classList.add('active');
}
function closeTaskModal() { document.getElementById('taskModal').classList.remove('active'); editingId = null; }
function saveTask() {
  const name = document.getElementById('taskName').value.trim();
  const target = parseFloat(document.getElementById('taskTarget').value);
  const cat = document.getElementById('taskCategory').value;
  if(!name || !target || target < 0.5) { showToast('Please fill all fields'); return; }
  if(editingId) {
    const t = tasks.find(x => x.id === editingId);
    t.name = name; t.target = target; t.category = cat;
  } else {
    tasks.push({ id: Date.now(), name, target, category: cat, current: 0, logs: {} });
  }
  closeTaskModal(); refresh(); showToast(editingId ? 'Updated!' : 'Challenge added!');
}
function deleteTask(id) {
  if(!confirm('Delete this challenge?')) return;
  tasks = tasks.filter(t => t.id !== id);
  if(focusTaskId === id) focusTaskId = null;
  refresh(); showToast('Deleted');
}
function openLogModal(id) {
  loggingId = id;
  document.getElementById('logHours').value = '';
  document.getElementById('logModal').classList.add('active');
}
function closeLogModal() { document.getElementById('logModal').classList.remove('active'); loggingId = null; }
function saveLog() {
  const h = parseFloat(document.getElementById('logHours').value);
  if(!h || h <= 0) { showToast('Enter valid hours'); return; }
  const t = tasks.find(x => x.id === loggingId);
  if(!t) return;
  t.logs = t.logs || {};
  t.logs[getToday()] = (t.logs[getToday()] || 0) + h;
  t.current = Object.values(t.logs).reduce((a,b) => a+b, 0);
  playSound('tick');
  closeLogModal(); refresh(); showToast(`+${h}h logged!`);
}

// ===== REFRESH =====
function refresh() {
  updateStats();
  renderTasks();
  renderFocusTaskSelector();
  renderWeekly();
  renderAchievements();
  renderHeatmap();
}

// Close modals on backdrop click
document.querySelectorAll('.modal-overlay').forEach(overlay => {
  overlay.addEventListener('click', e => { if(e.target === overlay) overlay.classList.remove('active'); });
});

// Init
refresh();
</script>

</body>
</html>'''

with open('/mnt/agents/output/challenge_tracker_focus.html', 'w') as f:
    f.write(html_code)

print(f"File saved! Size: {len(html_code):,} characters")

