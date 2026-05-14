# Paladin
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Paladin: Learn History</title>
<link href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/dist/tabler-icons.min.css" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    background: #0a0a0f;
    color: #f0ead6;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding: 20px 0;
  }

  .app {
    width: 390px;
    min-height: 100vh;
    background: #0e0e1a;
    position: relative;
    overflow: hidden;
    border-radius: 24px;
    box-shadow: 0 0 60px rgba(160,112,224,0.15);
  }

  /* Top Bar */
  .topbar {
    background: linear-gradient(180deg, #1a1030 0%, #0e0e1a 100%);
    padding: 16px 20px 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid rgba(255,200,100,0.15);
  }
  .topbar-logo { font-size: 18px; font-weight: 700; letter-spacing: 2px; color: #f0c060; text-transform: uppercase; }
  .topbar-logo span { color: #a070e0; }
  .xp-bar-wrap { flex: 1; margin: 0 16px; }
  .xp-label { font-size: 10px; color: #a090b0; letter-spacing: 1px; margin-bottom: 3px; }
  .xp-bar { height: 6px; background: rgba(255,255,255,0.08); border-radius: 3px; overflow: hidden; }
  .xp-fill { height: 100%; width: 62%; background: linear-gradient(90deg, #a070e0, #f0c060); border-radius: 3px; }
  .level-badge { background: #f0c060; color: #1a0a00; font-size: 11px; font-weight: 700; padding: 3px 8px; border-radius: 10px; letter-spacing: 0.5px; }

  /* Streak Banner */
  .streak-banner {
    background: linear-gradient(135deg, #2a1040 0%, #1a0828 100%);
    margin: 12px 16px;
    border-radius: 12px;
    padding: 12px 16px;
    display: flex;
    align-items: center;
    gap: 12px;
    border: 1px solid rgba(240,150,60,0.3);
  }
  .streak-fire { font-size: 28px; }
  .streak-info { flex: 1; }
  .streak-count { font-size: 22px; font-weight: 700; color: #f09030; line-height: 1; }
  .streak-label { font-size: 11px; color: #a090b0; letter-spacing: 1px; margin-top: 2px; }
  .streak-badge { background: rgba(240,150,60,0.15); border: 1px solid rgba(240,150,60,0.4); color: #f09030; font-size: 11px; padding: 4px 10px; border-radius: 8px; }

  /* Nav */
  .nav {
    display: flex;
    background: #0e0e1a;
    border-bottom: 1px solid rgba(255,255,255,0.06);
    margin-bottom: 4px;
    position: relative;
  }
  .nav-btn {
    flex: 1;
    padding: 10px 4px;
    background: none;
    border: none;
    color: #7060a0;
    font-size: 10px;
    letter-spacing: 0.5px;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
    transition: color 0.2s;
  }
  .nav-btn i { font-size: 20px; }
  .nav-btn.active { color: #f0c060; }
  .nav-btn.active i { text-shadow: 0 0 12px rgba(240,192,96,0.5); }

  /* Screens */
  .screen { display: none; padding: 8px 0 80px; }
  .screen.active { display: block; }

  /* Lesson Hero */
  .lesson-hero {
    margin: 0 16px 16px;
    border-radius: 14px;
    overflow: hidden;
    background: linear-gradient(135deg, #1e0e3a 0%, #0a2040 100%);
    border: 1px solid rgba(160,112,224,0.3);
    padding: 20px;
    position: relative;
  }
  .lesson-era { font-size: 10px; letter-spacing: 2px; color: #a070e0; text-transform: uppercase; margin-bottom: 6px; }
  .lesson-title { font-size: 20px; font-weight: 700; color: #f0ead6; line-height: 1.2; margin-bottom: 10px; }
  .lesson-subtitle { font-size: 13px; color: #8080a8; line-height: 1.5; }
  .lesson-meta { display: flex; gap: 12px; margin-top: 14px; flex-wrap: wrap; }
  .lesson-tag { background: rgba(160,112,224,0.15); border: 1px solid rgba(160,112,224,0.3); color: #b090d8; font-size: 11px; padding: 3px 10px; border-radius: 8px; }
  .lesson-xp-tag { background: rgba(240,192,96,0.12); border: 1px solid rgba(240,192,96,0.3); color: #f0c060; font-size: 11px; padding: 3px 10px; border-radius: 8px; }

  .section-label {
    font-size: 11px;
    letter-spacing: 2px;
    color: #6050a0;
    text-transform: uppercase;
    padding: 0 16px;
    margin: 16px 0 10px;
  }

  /* Story Card */
  .story-card { margin: 0 16px 10px; background: #141224; border: 1px solid rgba(255,255,255,0.07); border-radius: 12px; padding: 14px 16px; }
  .story-text { font-size: 14px; color: #c0b8d8; line-height: 1.6; margin-bottom: 14px; font-style: italic; border-left: 2px solid #a070e0; padding-left: 12px; }
  .choice-label { font-size: 10px; letter-spacing: 1.5px; color: #6050a0; margin-bottom: 10px; text-transform: uppercase; }
  .choice-btn {
    width: 100%;
    text-align: left;
    background: rgba(160,112,224,0.08);
    border: 1px solid rgba(160,112,224,0.2);
    color: #d0c8f0;
    font-size: 13px;
    padding: 10px 14px;
    border-radius: 10px;
    cursor: pointer;
    margin-bottom: 8px;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .choice-btn:hover { background: rgba(160,112,224,0.18); border-color: rgba(160,112,224,0.5); }
  .choice-btn i { color: #a070e0; font-size: 16px; flex-shrink: 0; }
  .choice-btn.chosen { background: rgba(240,192,96,0.12); border-color: rgba(240,192,96,0.4); color: #f0ead6; }
  .choice-btn.chosen i { color: #f0c060; }

  /* Quiz Card */
  .quiz-card { margin: 0 16px 10px; background: #141224; border: 1px solid rgba(255,255,255,0.07); border-radius: 12px; padding: 16px; }
  .quiz-q { font-size: 15px; color: #e0d8f8; font-weight: 500; margin-bottom: 14px; line-height: 1.4; }
  .quiz-opt {
    width: 100%;
    text-align: left;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    color: #b0a8c8;
    font-size: 13px;
    padding: 10px 14px;
    border-radius: 10px;
    cursor: pointer;
    margin-bottom: 8px;
    transition: all 0.2s;
  }
  .quiz-opt:hover { background: rgba(160,112,224,0.1); border-color: rgba(160,112,224,0.3); color: #d0c8f0; }
  .quiz-opt.correct { background: rgba(60,180,100,0.15); border-color: rgba(60,180,100,0.5); color: #80e0a0; }
  .quiz-opt.wrong { background: rgba(220,60,60,0.12); border-color: rgba(220,60,60,0.4); color: #e08080; }
  .quiz-feedback { margin-top: 12px; padding: 10px 14px; border-radius: 10px; font-size: 13px; line-height: 1.5; display: none; }
  .quiz-feedback.show { display: block; }
  .quiz-feedback.ok { background: rgba(60,180,100,0.1); border: 1px solid rgba(60,180,100,0.3); color: #80e0a0; }
  .quiz-feedback.bad { background: rgba(220,60,60,0.1); border: 1px solid rgba(220,60,60,0.3); color: #e08080; }

  /* Start Btn */
  .start-btn {
    display: block;
    margin: 16px 16px 8px;
    background: linear-gradient(135deg, #a070e0, #7040c0);
    border: none;
    color: #fff;
    font-size: 15px;
    font-weight: 600;
    padding: 14px 20px;
    border-radius: 12px;
    cursor: pointer;
    text-align: center;
    letter-spacing: 0.5px;
    transition: opacity 0.2s;
    width: calc(100% - 32px);
  }
  .start-btn:hover { opacity: 0.9; }

  /* Skill Tree */
  .tree-wrap { padding: 0 16px; }
  .era-node { margin-bottom: 8px; border-radius: 12px; overflow: hidden; }
  .era-header { padding: 12px 16px; display: flex; align-items: center; gap: 12px; cursor: pointer; }
  .era-icon { width: 38px; height: 38px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
  .era-info { flex: 1; }
  .era-name { font-size: 14px; font-weight: 600; margin-bottom: 2px; }
  .era-progress { font-size: 11px; opacity: 0.7; }
  .era-unlocked .era-header { background: #1a1430; border: 1px solid rgba(160,112,224,0.25); border-radius: 12px; }
  .era-locked .era-header { background: #111118; border: 1px solid rgba(255,255,255,0.05); border-radius: 12px; opacity: 0.55; }
  .era-active .era-header { background: linear-gradient(135deg, #251540 0%, #1a0e30 100%); border: 1px solid rgba(240,192,96,0.35); border-radius: 12px; }
  .era-lessons { background: #12101f; border: 1px solid rgba(160,112,224,0.15); border-top: none; border-radius: 0 0 12px 12px; overflow: hidden; display: none; }
  .era-lessons.open { display: block; }
  .lesson-row { display: flex; align-items: center; gap: 10px; padding: 10px 16px; border-bottom: 1px solid rgba(255,255,255,0.04); cursor: pointer; transition: background 0.15s; }
  .lesson-row:last-child { border-bottom: none; }
  .lesson-row:hover { background: rgba(160,112,224,0.08); }
  .lesson-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
  .dot-done { background: #f0c060; }
  .dot-cur { background: #a070e0; box-shadow: 0 0 8px rgba(160,112,224,0.6); }
  .dot-lock { background: #2a2a40; border: 1px solid #3a3a58; }
  .lesson-row-name { font-size: 13px; color: #c0b8d8; flex: 1; }
  .lesson-row-xp { font-size: 11px; color: #6050a0; }

  /* Daily Challenge */
  .daily-hero {
    margin: 0 16px 16px;
    border-radius: 14px;
    background: linear-gradient(135deg, #0a2010 0%, #0e1a08 100%);
    border: 1px solid rgba(80,200,100,0.3);
    padding: 18px;
  }
  .daily-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
  .daily-title { font-size: 16px; font-weight: 700; color: #80e0a0; }
  .daily-timer { background: rgba(80,200,100,0.12); border: 1px solid rgba(80,200,100,0.3); color: #60c080; font-size: 12px; padding: 4px 10px; border-radius: 8px; font-variant-numeric: tabular-nums; }
  .daily-q { font-size: 14px; color: #d0ead8; line-height: 1.5; margin-bottom: 14px; }
  .daily-opt {
    width: 100%;
    text-align: left;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    color: #a0b8a8;
    font-size: 13px;
    padding: 10px 14px;
    border-radius: 10px;
    cursor: pointer;
    margin-bottom: 8px;
    transition: all 0.2s;
  }
  .daily-opt:hover { background: rgba(80,200,100,0.1); border-color: rgba(80,200,100,0.3); color: #c0e8c8; }
  .daily-opt.correct { background: rgba(60,180,100,0.18); border-color: rgba(60,180,100,0.5); color: #80e0a0; }
  .daily-opt.wrong { background: rgba(220,60,60,0.12); border-color: rgba(220,60,60,0.4); color: #e08080; }

  /* Leaderboard */
  .leaderboard { margin: 0 16px; }
  .lb-row { display: flex; align-items: center; gap: 12px; padding: 11px 14px; border-radius: 10px; margin-bottom: 6px; background: #141224; border: 1px solid rgba(255,255,255,0.06); }
  .lb-row.me { background: rgba(160,112,224,0.12); border-color: rgba(160,112,224,0.35); }
  .lb-rank { font-size: 13px; font-weight: 700; color: #6050a0; width: 20px; text-align: center; }
  .lb-rank.top1 { color: #f0c060; }
  .lb-rank.top2 { color: #c0c0d0; }
  .lb-rank.top3 { color: #d08060; }
  .lb-avatar { width: 32px; height: 32px; border-radius: 50%; background: #2a1a50; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 600; color: #b090e0; flex-shrink: 0; }
  .lb-name { flex: 1; font-size: 13px; color: #d0c8e8; }
  .lb-name span { font-size: 11px; color: #6050a0; display: block; margin-top: 1px; }
  .lb-xp { font-size: 13px; font-weight: 600; color: #f0c060; }

  /* Notification dot */
  .notif-dot { width: 6px; height: 6px; background: #f05050; border-radius: 50%; position: absolute; top: 8px; right: 6px; }
  .nav-btn { position: relative; }
</style>
</head>
<body>
<div class="app">

  <!-- Top Bar -->
  <div class="topbar">
    <div class="topbar-logo"><span>⚔</span> PALADIN</div>
    <div class="xp-bar-wrap">
      <div class="xp-label">XP TO LEVEL 8</div>
      <div class="xp-bar"><div class="xp-fill"></div></div>
    </div>
    <div class="level-badge">LVL 7</div>
  </div>

  <!-- Nav -->
  <div class="nav">
    <button class="nav-btn active" onclick="showScreen('learn', this)">
      <i class="ti ti-book-2"></i>Learn
    </button>
    <button class="nav-btn" onclick="showScreen('tree', this)">
      <i class="ti ti-topology-star-3"></i>Skill Tree
    </button>
    <button class="nav-btn" onclick="showScreen('daily', this)" style="position:relative;">
      <i class="ti ti-sword"></i>Daily
      <div class="notif-dot"></div>
    </button>
    <button class="nav-btn" onclick="showScreen('ranks', this)">
      <i class="ti ti-trophy"></i>Ranks
    </button>
  </div>

  <!-- ═══ SCREEN: Learn ═══ -->
  <div class="screen active" id="screen-learn">

    <div class="streak-banner">
      <div class="streak-fire">🔥</div>
      <div class="streak-info">
        <div class="streak-count">14</div>
        <div class="streak-label">DAY STREAK</div>
      </div>
      <div class="streak-badge">
        <i class="ti ti-bell" style="font-size:13px;vertical-align:-1px;margin-right:4px;"></i>Remind me
      </div>
    </div>

    <div class="lesson-hero">
      <div class="lesson-era">Ancient Rome · Chapter 3</div>
      <div class="lesson-title">The Fall of the Republic</div>
      <div class="lesson-subtitle">Caesar crosses the Rubicon. An empire is born from the ashes of democracy.</div>
      <div class="lesson-meta">
        <span class="lesson-tag"><i class="ti ti-clock" style="font-size:12px;vertical-align:-1px;margin-right:4px;"></i>4 min</span>
        <span class="lesson-xp-tag">+120 XP</span>
        <span class="lesson-tag" style="background:rgba(240,80,80,0.1);border-color:rgba(240,80,80,0.3);color:#e08070;">War</span>
      </div>
    </div>

    <div class="section-label">Story so far…</div>
    <div class="story-card">
      <div class="story-text">
        "The die is cast," says Caesar, standing at the banks of the Rubicon. To cross with his legion is to declare war on the Senate. The year is 49 BC. Rome holds its breath.
      </div>
      <div class="choice-label">Your role: Advisor to Caesar</div>
      <button class="choice-btn" onclick="pickChoice(this)">
        <i class="ti ti-shield-check"></i>
        Counsel restraint — negotiate with the Senate first
      </button>
      <button class="choice-btn" onclick="pickChoice(this)">
        <i class="ti ti-sword"></i>
        Urge him to cross — destiny cannot be delayed
      </button>
      <button class="choice-btn" onclick="pickChoice(this)">
        <i class="ti ti-run"></i>
        Advise retreat to Gaul and regroup
      </button>
    </div>

    <div class="section-label">Quick check</div>
    <div class="quiz-card">
      <div class="quiz-q">What law did Caesar break by crossing the Rubicon with his army?</div>
      <button class="quiz-opt" onclick="answer(this, false)">The Twelve Tables</button>
      <button class="quiz-opt" onclick="answer(this, true)">The lex Cornelia de maiestate</button>
      <button class="quiz-opt" onclick="answer(this, false)">The Pax Romana decree</button>
      <button class="quiz-opt" onclick="answer(this, false)">The Senatus Consultum Ultimum</button>
      <div class="quiz-feedback" id="qfb"></div>
    </div>

    <button class="start-btn" onclick="startLesson()">
      <i class="ti ti-player-play" style="margin-right:8px;vertical-align:-2px;"></i>Continue Lesson
    </button>

  </div>

  <!-- ═══ SCREEN: Skill Tree ═══ -->
  <div class="screen" id="screen-tree">

    <div class="section-label" style="margin-top:12px;">Your learning path</div>
    <div class="tree-wrap">

      <!-- Era: Ancient Egypt (completed) -->
      <div class="era-node era-unlocked">
        <div class="era-header" onclick="toggleEra(this)">
          <div class="era-icon" style="background:rgba(240,192,96,0.15);color:#f0c060;">🏺</div>
          <div class="era-info">
            <div class="era-name" style="color:#f0ead6;">Ancient Egypt</div>
            <div class="era-progress" style="color:#f0c060;">✓ Completed · 480 XP earned</div>
          </div>
          <i class="ti ti-chevron-down" style="color:#6050a0;font-size:16px;transition:transform 0.2s;"></i>
        </div>
        <div class="era-lessons">
          <div class="lesson-row"><div class="lesson-dot dot-done"></div><span class="lesson-row-name">Pharaohs and the Nile</span><span class="lesson-row-xp">+80 XP</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-done"></div><span class="lesson-row-name">The Pyramid Builders</span><span class="lesson-row-xp">+100 XP</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-done"></div><span class="lesson-row-name">Gods of the Desert</span><span class="lesson-row-xp">+90 XP</span></div>
        </div>
      </div>

      <!-- Era: Ancient Rome (active) -->
      <div class="era-node era-active">
        <div class="era-header" onclick="toggleEra(this)">
          <div class="era-icon" style="background:rgba(160,112,224,0.2);color:#c090f0;">🏛️</div>
          <div class="era-info">
            <div class="era-name" style="color:#f0ead6;">Ancient Rome</div>
            <div class="era-progress" style="color:#a070e0;">Chapter 3 of 6 · In progress</div>
          </div>
          <i class="ti ti-chevron-down" style="color:#f0c060;font-size:16px;transition:transform 0.2s;"></i>
        </div>
        <div class="era-lessons open">
          <div class="lesson-row"><div class="lesson-dot dot-done"></div><span class="lesson-row-name">Founding of Rome</span><span class="lesson-row-xp">+80 XP</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-done"></div><span class="lesson-row-name">The Roman Republic</span><span class="lesson-row-xp">+100 XP</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-cur"></div><span class="lesson-row-name">Fall of the Republic ← Now</span><span class="lesson-row-xp">+120 XP</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-lock"></div><span class="lesson-row-name" style="color:#504868;">The Roman Empire</span><span class="lesson-row-xp" style="color:#3a3050;">locked</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-lock"></div><span class="lesson-row-name" style="color:#504868;">Pax Romana</span><span class="lesson-row-xp" style="color:#3a3050;">locked</span></div>
          <div class="lesson-row"><div class="lesson-dot dot-lock"></div><span class="lesson-row-name" style="color:#504868;">The Fall of Rome</span><span class="lesson-row-xp" style="color:#3a3050;">locked</span></div>
        </div>
      </div>

      <!-- Era: Feudal Japan (locked) -->
      <div class="era-node era-locked">
        <div class="era-header">
          <div class="era-icon" style="background:rgba(255,255,255,0.05);color:#504870;">🏯</div>
          <div class="era-info">
            <div class="era-name" style="color:#604870;">Feudal Japan</div>
            <div class="era-progress">Unlocks at Level 10</div>
          </div>
          <i class="ti ti-lock" style="color:#404060;font-size:16px;"></i>
        </div>
      </div>

      <!-- Era: African Kingdoms (locked) -->
      <div class="era-node era-locked">
        <div class="era-header">
          <div class="era-icon" style="background:rgba(255,255,255,0.04);color:#3a3060;">🌍</div>
          <div class="era-info">
            <div class="era-name" style="color:#503860;">African Kingdoms</div>
            <div class="era-progress">Unlocks at Level 15</div>
          </div>
          <i class="ti ti-lock" style="color:#404060;font-size:16px;"></i>
        </div>
      </div>

      <!-- Era: The Renaissance (locked) -->
      <div class="era-node era-locked">
        <div class="era-header">
          <div class="era-icon" style="background:rgba(255,255,255,0.04);color:#3a4060;">🎨</div>
          <div class="era-info">
            <div class="era-name" style="color:#405060;">The Renaissance</div>
            <div class="era-progress">Unlocks at Level 20</div>
          </div>
          <i class="ti ti-lock" style="color:#404060;font-size:16px;"></i>
        </div>
      </div>

    </div>
  </div>

  <!-- ═══ SCREEN: Daily Challenge ═══ -->
  <div class="screen" id="screen-daily">

    <div style="padding:0 16px;margin-top:12px;margin-bottom:16px;">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;">
        <div style="font-size:18px;font-weight:700;color:#f0ead6;">Daily Challenge</div>
        <div style="font-size:11px;color:#6050a0;letter-spacing:1px;">TODAY ONLY</div>
      </div>
      <div style="font-size:13px;color:#7060a0;line-height:1.5;">
        Answer 3 questions from any era. Beat your streak. Climb the board.
      </div>
    </div>

    <div class="daily-hero">
      <div class="daily-header">
        <div class="daily-title">
          <i class="ti ti-flame" style="font-size:16px;margin-right:6px;vertical-align:-2px;"></i>Question 1 of 3
        </div>
        <div class="daily-timer" id="timer">14:32</div>
      </div>
      <div class="daily-q">
        Which Chinese dynasty built the first continuous Great Wall as a unified defensive structure?
      </div>
      <button class="daily-opt" onclick="dailyAnswer(this, false)">Han Dynasty</button>
      <button class="daily-opt" onclick="dailyAnswer(this, true)">Qin Dynasty</button>
      <button class="daily-opt" onclick="dailyAnswer(this, false)">Ming Dynasty</button>
      <button class="daily-opt" onclick="dailyAnswer(this, false)">Tang Dynasty</button>
    </div>

    <div class="section-label">Today's top scholars</div>
    <div class="leaderboard">
      <div class="lb-row">
        <div class="lb-rank top1">1</div>
        <div class="lb-avatar" style="background:#2a1a00;color:#f0c060;">SK</div>
        <div class="lb-name">Samira K.<span>3/3 correct · 18.2s avg</span></div>
        <div class="lb-xp">+150 XP</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank top2">2</div>
        <div class="lb-avatar" style="background:#1a1a28;color:#c0c0e0;">HT</div>
        <div class="lb-name">Hiroshi T.<span>3/3 correct · 22.4s avg</span></div>
        <div class="lb-xp">+140 XP</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank top3">3</div>
        <div class="lb-avatar" style="background:#200a00;color:#d08060;">AR</div>
        <div class="lb-name">Amara R.<span>2/3 correct · 19.1s avg</span></div>
        <div class="lb-xp">+90 XP</div>
      </div>
      <div class="lb-row me">
        <div class="lb-rank" style="color:#a070e0;">7</div>
        <div class="lb-avatar" style="background:#1a0e38;color:#a070e0;">YK</div>
        <div class="lb-name">You<span>0/3 · playing now</span></div>
        <div class="lb-xp" style="color:#a070e0;">—</div>
      </div>
    </div>

  </div>

  <!-- ═══ SCREEN: Ranks ═══ -->
  <div class="screen" id="screen-ranks">

    <div style="padding:12px 16px 0;">
      <div style="font-size:18px;font-weight:700;color:#f0ead6;margin-bottom:4px;">Global Leaderboard</div>
      <div style="font-size:13px;color:#6050a0;">Weekly ranking · Resets Sunday</div>
    </div>

    <div style="margin:16px 16px 8px;background:#141224;border:1px solid rgba(240,192,96,0.2);border-radius:12px;padding:14px 16px;display:flex;align-items:center;gap:14px;">
      <div style="font-size:32px;">🥇</div>
      <div>
        <div style="font-size:13px;color:#a090b0;margin-bottom:2px;">Your rank this week</div>
        <div style="font-size:24px;font-weight:700;color:#f0c060;">
          #7 <span style="font-size:14px;color:#80608a;font-weight:400;">of 2,841</span>
        </div>
      </div>
      <div style="margin-left:auto;text-align:right;">
        <div style="font-size:11px;color:#6050a0;margin-bottom:2px;">WEEKLY XP</div>
        <div style="font-size:18px;font-weight:700;color:#d0b0f0;">1,240</div>
      </div>
    </div>

    <div class="section-label">Top scholars</div>
    <div class="leaderboard">
      <div class="lb-row">
        <div class="lb-rank top1">1</div>
        <div class="lb-avatar" style="background:#1e1000;color:#f0c060;">SK</div>
        <div class="lb-name">Samira K.<span>Ancient Rome · Streak 22</span></div>
        <div class="lb-xp">4,280</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank top2">2</div>
        <div class="lb-avatar" style="background:#10101e;color:#c0c0e0;">HT</div>
        <div class="lb-name">Hiroshi T.<span>Feudal Japan · Streak 18</span></div>
        <div class="lb-xp">3,990</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank top3">3</div>
        <div class="lb-avatar" style="background:#1a0800;color:#d08060;">AR</div>
        <div class="lb-name">Amara R.<span>African Kingdoms · Streak 31</span></div>
        <div class="lb-xp">3,750</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank" style="color:#6050a0;">4</div>
        <div class="lb-avatar" style="background:#120a1e;color:#9070b0;">JM</div>
        <div class="lb-name">Joel M.<span>Ancient Egypt · Streak 9</span></div>
        <div class="lb-xp">2,910</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank" style="color:#6050a0;">5</div>
        <div class="lb-avatar" style="background:#0a1210;color:#508060;">LP</div>
        <div class="lb-name">Lena P.<span>Ancient Rome · Streak 15</span></div>
        <div class="lb-xp">2,640</div>
      </div>
      <div class="lb-row">
        <div class="lb-rank" style="color:#6050a0;">6</div>
        <div class="lb-avatar" style="background:#0e0a1a;color:#7060b0;">DV</div>
        <div class="lb-name">Dev V.<span>Ancient Egypt · Streak 7</span></div>
        <div class="lb-xp">1,380</div>
      </div>
      <div class="lb-row me">
        <div class="lb-rank" style="color:#a070e0;">7</div>
        <div class="lb-avatar" style="background:#1a0e38;color:#a070e0;">YK</div>
        <div class="lb-name">You<span>Ancient Rome · Streak 14</span></div>
        <div class="lb-xp" style="color:#a070e0;">1,240</div>
      </div>
    </div>

  </div>

</div><!-- end .app -->

<script>
  // ── Navigation ──────────────────────────────────────────────
  function showScreen(id, btn) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('screen-' + id).classList.add('active');
    btn.classList.add('active');
  }

  // ── Story Choices ────────────────────────────────────────────
  function pickChoice(btn) {
    document.querySelectorAll('.choice-btn').forEach(b => {
      b.classList.remove('chosen');
      b.querySelector('i').className = b.dataset.icon || b.querySelector('i').className;
    });
    btn.classList.add('chosen');
    btn.querySelector('i').className = 'ti ti-check';
  }

  // ── Lesson Quiz ──────────────────────────────────────────────
  function answer(btn, correct) {
    if (document.querySelector('.quiz-opt.correct, .quiz-opt.wrong')) return;
    const fb = document.getElementById('qfb');
    if (correct) {
      btn.classList.add('correct');
      fb.className = 'quiz-feedback show ok';
      fb.innerHTML = '<i class="ti ti-check" style="margin-right:6px;"></i>Correct! Roman commanders were forbidden by law from bringing armies into Italy to prevent military coups.';
    } else {
      btn.classList.add('wrong');
      document.querySelectorAll('.quiz-opt')[1].classList.add('correct');
      fb.className = 'quiz-feedback show bad';
      fb.innerHTML = '<i class="ti ti-x" style="margin-right:6px;"></i>Not quite — the lex Cornelia de maiestate prohibited generals from entering Italy with their armies.';
    }
  }

  // ── Daily Challenge Quiz ─────────────────────────────────────
  function dailyAnswer(btn, correct) {
    if (document.querySelector('.daily-opt.correct, .daily-opt.wrong')) return;
    if (correct) {
      btn.classList.add('correct');
    } else {
      btn.classList.add('wrong');
      // Highlight the correct answer (Qin Dynasty = index 1)
      document.querySelectorAll('.daily-opt')[1].classList.add('correct');
    }
  }

  // ── Skill Tree Toggle ────────────────────────────────────────
  function toggleEra(header) {
    const lessons = header.nextElementSibling;
    if (!lessons || !lessons.classList.contains('era-lessons')) return;
    const icon = header.querySelector('i.ti-chevron-down');
    lessons.classList.toggle('open');
    if (icon) icon.style.transform = lessons.classList.contains('open') ? 'rotate(180deg)' : '';
  }

  // ── Continue Lesson button ───────────────────────────────────
  function startLesson() {
    const btn = event.currentTarget;
    btn.disabled = true;
    btn.innerHTML = '<i class="ti ti-loader-2" style="margin-right:8px;vertical-align:-2px;"></i>Loading lesson…';
    setTimeout(() => {
      btn.innerHTML = '<i class="ti ti-check" style="margin-right:8px;vertical-align:-2px;"></i>Lesson in progress!';
      btn.style.background = 'linear-gradient(135deg, #306030, #204020)';
    }, 800);
  }

  // ── Countdown Timer ──────────────────────────────────────────
  let secs = 14 * 60 + 32;
  setInterval(() => {
    secs = Math.max(0, secs - 1);
    const m = Math.floor(secs / 60);
    const s = secs % 60;
    const el = document.getElementById('timer');
    if (el) el.textContent = m + ':' + String(s).padStart(2, '0');
  }, 1000);
</script>
</body>
</html>
