<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ภารกิจพิชิตเวลา ป.2</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;600;700;800&family=Mali:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-night: #271a47;
      --bg-purple: #3f286e;
      --card-bg: #fffdf7;
      --border-dark: #251542;
      --zombie-green: #84cc16;
      --fairy-pink: #f472b6;
      --fairy-lavender: #c084fc;
      --sun-yellow: #facc15;
      --sky-blue: #38bdf8;
      --shadow-chunky: 0 6px 0 #251542;
      --shadow-btn: 0 5px 0 #251542;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    input {
      user-select: text;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: 'Mali', 'Kanit', sans-serif;
      background: radial-gradient(circle at top center, #583596 0%, #2a184d 72%, #190e30 100%);
      color: #251542;
      overflow-x: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    /* Twinkling fairy stars background */
    .stars-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .star-dot {
      position: absolute;
      background: #fef08a;
      border-radius: 50%;
      animation: twinkle 3s infinite ease-in-out;
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0.25; transform: scale(0.8); }
      50% { opacity: 0.95; transform: scale(1.3); }
    }

    .app-container {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 960px;
      padding: 14px 16px 28px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .screen {
      display: none;
      flex-direction: column;
      gap: 14px;
      animation: popIn 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .screen.active { display: flex; }
    @keyframes popIn {
      from { opacity: 0; transform: translateY(14px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .cartoon-card {
      background: var(--card-bg);
      border: 4px solid var(--border-dark);
      border-radius: 26px;
      box-shadow: var(--shadow-chunky);
      padding: 18px;
    }

    .btn {
      font-family: 'Mali', 'Kanit', sans-serif;
      font-weight: 700;
      border: 3.5px solid var(--border-dark);
      border-radius: 18px;
      box-shadow: var(--shadow-btn);
      cursor: pointer;
      transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.15s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 10px 18px;
      font-size: 1.05rem;
      color: var(--border-dark);
      background: #fff;
    }
    .btn:hover:not(:disabled) {
      filter: brightness(1.04);
      transform: translateY(-2px);
      box-shadow: 0 7px 0 #251542;
    }
    .btn:active:not(:disabled) {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #251542;
    }
    .btn:disabled { opacity: 0.7; cursor: default; }

    .btn-green { background: #a3e635; }
    .btn-yellow { background: #fde047; }
    .btn-pink { background: #f9a8d4; }
    .btn-blue { background: #7dd3fc; }
    .btn-purple { background: #d8b4fe; }
    .btn-gold { background: linear-gradient(135deg, #fde047, #f59e0b); }

    /* HOME SCREEN */
    .hero-banner {
      background: linear-gradient(135deg, #fce7f3 0%, #fef9c3 50%, #dcfce7 100%);
      text-align: center;
      position: relative;
      overflow: hidden;
      padding: 22px 18px;
    }

    .badge-curriculum {
      display: inline-block;
      background: #251542;
      color: #fde047;
      padding: 5px 14px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .game-title {
      margin: 4px 0 6px;
      font-size: clamp(1.8rem, 4.6vw, 2.55rem);
      font-weight: 800;
      color: #251542;
      line-height: 1.22;
      text-shadow: 2px 2px 0 #fbcfe8;
    }

    .game-subtitle {
      margin: 0 auto 12px;
      font-size: 1.02rem;
      font-weight: 600;
      color: #6b21a8;
    }

    .mascot-row {
      display: flex;
      justify-content: center;
      align-items: flex-end;
      gap: 18px;
      margin: 8px 0 6px;
      flex-wrap: wrap;
    }

    .float-anim { animation: floatBob 2.4s ease-in-out infinite; }
    .float-anim-delay { animation: floatBob 2.6s ease-in-out infinite 0.7s; }
    @keyframes floatBob {
      0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
      50% { transform: translateY(-9px) rotate(2deg); }
    }

    .wing-flutter {
      transform-origin: center;
      animation: flutter 0.45s ease-in-out infinite alternate;
    }
    @keyframes flutter {
      from { transform: scaleX(1); }
      to { transform: scaleX(0.86); }
    }

    /* Student Name Input Bar */
    .student-input-wrap {
      background: #fff;
      border: 3px solid var(--border-dark);
      border-radius: 18px;
      padding: 10px 14px;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      margin: 8px auto 4px;
      box-shadow: 0 4px 0 #251542;
    }
    .student-input {
      font-family: 'Mali', 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 1rem;
      padding: 6px 12px;
      border: 2.5px solid #9333ea;
      border-radius: 12px;
      outline: none;
      width: 220px;
      color: #1e1b4b;
      background: #fdf4ff;
    }
    .student-input:focus {
      border-color: #ec4899;
      background: #fff;
    }

    /* Creator Credit Box */
    .creator-box {
      background: linear-gradient(90deg, #fffbeb, #fdf2f8);
      border: 3px dashed #9333ea;
      border-radius: 18px;
      padding: 10px 18px;
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      margin-top: 10px;
    }
    .creator-label { font-size: 0.85rem; color: #7e22ce; font-weight: 700; }
    .creator-name { font-size: 1.15rem; font-weight: 800; color: #1e1b4b; }
    .creator-role { font-size: 0.92rem; font-weight: 600; color: #be185d; }

    /* Stage Grid */
    .stages-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 14px;
    }

    .stage-card {
      background: #fff;
      border: 4px solid var(--border-dark);
      border-radius: 24px;
      box-shadow: var(--shadow-chunky);
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
      transition: transform 0.15s ease;
    }
    .stage-card:hover { transform: translateY(-4px); }
    .stage-card.easy { background: linear-gradient(180deg, #f0fdf4 0%, #ffffff 60%); }
    .stage-card.medium { background: linear-gradient(180deg, #fefce8 0%, #ffffff 60%); }
    .stage-card.hard { background: linear-gradient(180deg, #fdf2f8 0%, #ffffff 60%); }

    .stage-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .diff-pill {
      padding: 4px 12px;
      border-radius: 999px;
      border: 2.5px solid var(--border-dark);
      font-weight: 700;
      font-size: 0.85rem;
    }
    .diff-easy { background: #86efac; }
    .diff-medium { background: #fde047; }
    .diff-hard { background: #f9a8d4; }
    .stage-stars { font-size: 1.15rem; letter-spacing: 2px; }
    .stage-title { font-size: 1.18rem; font-weight: 800; margin: 2px 0; color: #251542; }
    .stage-desc { font-size: 0.92rem; color: #475569; line-height: 1.45; margin: 0; flex: 1; }

    .home-actions {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    /* GAME SCREEN HUD */
    .hud-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      background: #fffdf7;
      border: 4px solid var(--border-dark);
      border-radius: 22px;
      box-shadow: var(--shadow-chunky);
      padding: 10px 14px;
    }
    .hud-group { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .hud-pill {
      background: #f3e8ff;
      border: 2.5px solid var(--border-dark);
      border-radius: 14px;
      padding: 5px 12px;
      font-weight: 700;
      font-size: 0.95rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .hud-hearts { background: #ffe4e6; font-size: 1.05rem; }
    .hud-score { background: #fef9c3; }
    .hud-combo { background: #fce7f3; color: #be185d; display: none; }
    .hud-combo.show { display: inline-flex; animation: popIn 0.25s ease; }

    /* BATTLE ARENA */
    .battle-arena {
      position: relative;
      height: 152px;
      border: 4px solid var(--border-dark);
      border-radius: 24px;
      box-shadow: var(--shadow-chunky);
      overflow: hidden;
      background: linear-gradient(180deg, #bae6fd 0%, #e0f2fe 58%, #86efac 58%, #4ade80 100%);
      transition: background 0.5s ease;
    }
    .battle-arena.night-mode {
      background: linear-gradient(180deg, #1e1b4b 0%, #3b0764 58%, #15803d 58%, #166534 100%);
    }

    .arena-sky-icon {
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 2rem;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
    }

    .fairy-castle {
      position: absolute;
      left: 8px;
      bottom: 18px;
      display: flex;
      align-items: flex-end;
      gap: 4px;
      z-index: 2;
    }

    .hero-unit {
      animation: fairyHover 2s ease-in-out infinite;
      transition: transform 0.2s ease;
    }
    @keyframes fairyHover {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .hero-unit.attacking {
      transform: translateX(20px) scale(1.1) !important;
    }

    .zombie-walker {
      position: absolute;
      bottom: 18px;
      transition: left 0.5s cubic-bezier(0.34, 1.56, 0.64, 1), transform 0.25s ease;
      z-index: 3;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .zombie-bubble {
      background: #fff;
      border: 2.5px solid var(--border-dark);
      border-radius: 12px;
      padding: 2px 8px;
      font-size: 0.78rem;
      font-weight: 700;
      white-space: nowrap;
      margin-bottom: 2px;
      box-shadow: 0 2px 0 #251542;
    }

    .zombie-body-wrap { animation: zombieWaddle 0.9s infinite alternate ease-in-out; }
    @keyframes zombieWaddle {
      from { transform: rotate(-4deg) translateY(0); }
      to { transform: rotate(4deg) translateY(-3px); }
    }

    .zombie-walker.zapped { animation: fairyPoof 0.5s ease forwards; }
    @keyframes fairyPoof {
      0% { transform: scale(1); filter: brightness(1); }
      35% { transform: scale(1.22) rotate(12deg); filter: brightness(1.7) drop-shadow(0 0 12px #f472b6); }
      100% { transform: scale(0) translateY(-45px) rotate(-25deg); opacity: 0; }
    }

    .magic-beam {
      position: absolute;
      bottom: 62px;
      left: 122px;
      height: 14px;
      background: linear-gradient(90deg, #f472b6, #fde047, #38bdf8, #c084fc);
      border: 2.5px solid #251542;
      border-radius: 99px;
      box-shadow: 0 0 12px #f9a8d4;
      z-index: 4;
      opacity: 0;
      pointer-events: none;
    }
    .magic-beam.fire { animation: beamShoot 0.38s ease-out forwards; }
    @keyframes beamShoot {
      0% { opacity: 1; width: 12px; }
      55% { opacity: 1; width: 65%; }
      100% { opacity: 0; width: 75%; }
    }

    .float-fx {
      position: absolute;
      font-size: 1.3rem;
      font-weight: 800;
      color: #fde047;
      text-shadow: -2px -2px 0 #251542, 2px -2px 0 #251542, -2px 2px 0 #251542, 2px 2px 0 #251542;
      z-index: 5;
      pointer-events: none;
      animation: floatUpFade 0.95s ease-out forwards;
    }
    @keyframes floatUpFade {
      0% { opacity: 1; transform: translateY(0) scale(0.8); }
      100% { opacity: 0; transform: translateY(-48px) scale(1.22); }
    }

    /* QUESTION AREA */
    .question-layout {
      display: grid;
      grid-template-columns: minmax(240px, 1fr) 1.3fr;
      gap: 18px;
      align-items: center;
    }
    @media (max-width: 740px) {
      .question-layout { grid-template-columns: 1fr; }
    }

    .visual-box {
      background: #f8fafc;
      border: 3.5px solid var(--border-dark);
      border-radius: 22px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 215px;
    }
    .visual-box.day-bg { background: linear-gradient(180deg, #fef9c3 0%, #ffffff 100%); }
    .visual-box.night-bg { background: linear-gradient(180deg, #e0e7ff 0%, #ffffff 100%); }

    .time-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 12px;
      border-radius: 999px;
      border: 2.5px solid var(--border-dark);
      font-weight: 700;
      font-size: 0.9rem;
      margin-bottom: 8px;
    }
    .time-badge.day { background: #fde047; color: #251542; }
    .time-badge.night { background: #312e81; color: #fef08a; }

    .dual-clocks {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .clock-wrap { display: flex; flex-direction: column; align-items: center; gap: 4px; }
    .clock-caption {
      font-size: 0.85rem;
      font-weight: 700;
      background: #e2e8f0;
      padding: 2px 10px;
      border-radius: 999px;
      border: 2px solid var(--border-dark);
    }

    .question-text-box { display: flex; flex-direction: column; gap: 14px; }
    .q-category-tag {
      display: inline-block;
      align-self: flex-start;
      background: #fae8ff;
      border: 2px solid var(--border-dark);
      padding: 3px 10px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 700;
      color: #701a75;
    }
    .q-prompt {
      font-size: clamp(1.12rem, 2.5vw, 1.35rem);
      font-weight: 700;
      line-height: 1.45;
      margin: 0;
      color: #1e1b4b;
    }

    .choices-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    @media (max-width: 480px) { .choices-grid { grid-template-columns: 1fr; } }

    .choice-btn {
      font-family: 'Mali', 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 1.05rem;
      padding: 13px 14px;
      background: #fff;
      border: 3.5px solid var(--border-dark);
      border-radius: 18px;
      box-shadow: 0 5px 0 var(--border-dark);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 10px;
      text-align: left;
      color: #251542;
      transition: transform 0.1s ease, background 0.15s ease;
    }
    .choice-btn:hover:not(:disabled) { background: #fdf2f8; transform: translateY(-2px); }
    .choice-btn:active:not(:disabled) { transform: translateY(3px); box-shadow: 0 2px 0 var(--border-dark); }
    .choice-letter {
      width: 30px;
      height: 30px;
      border-radius: 10px;
      background: #f5d0fe;
      border: 2px solid var(--border-dark);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      font-size: 0.95rem;
    }
    .choice-btn.correct { background: #86efac !important; animation: bouncePop 0.35s ease; }
    .choice-btn.wrong { background: #fda4af !important; animation: wobbleWrong 0.35s ease; }
    @keyframes bouncePop { 0%,100% { transform: scale(1); } 50% { transform: scale(1.04); } }
    @keyframes wobbleWrong { 0%,100% { transform: translateX(0); } 25% { transform: translateX(-6px); } 75% { transform: translateX(6px); } }

    .feedback-box {
      display: none;
      margin-top: 4px;
      padding: 12px 16px;
      border-radius: 18px;
      border: 3px solid var(--border-dark);
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      animation: popIn 0.25s ease;
    }
    .feedback-box.show { display: flex; }
    .feedback-box.ok { background: #dcfce7; }
    .feedback-box.err { background: #ffe4e6; }
    .feedback-text { font-weight: 700; font-size: 0.98rem; flex: 1; line-height: 1.4; }

    /* MINI CALENDAR */
    .mini-cal {
      width: 100%;
      max-width: 270px;
      background: #fff;
      border: 3px solid var(--border-dark);
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 4px 0 var(--border-dark);
    }
    .cal-header {
      background: #ec4899;
      color: #fff;
      font-weight: 800;
      text-align: center;
      padding: 6px 8px;
      font-size: 1rem;
      border-bottom: 3px solid var(--border-dark);
    }
    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-size: 0.78rem;
      padding: 6px;
      gap: 3px;
    }
    .cal-dow { font-weight: 800; padding: 3px 0; border-radius: 6px; color: #251542; font-size: 0.72rem; }
    .cal-day { padding: 4px 2px; border-radius: 8px; font-weight: 700; color: #1e293b; }
    .cal-day.sun { color: #dc2626; }
    .cal-day.sat { color: #7e22ce; }
    .cal-day.highlight { background: #fde047; border: 2px solid #251542; color: #251542; transform: scale(1.08); }
    .cal-note {
      background: #fef9c3;
      border-top: 2px dashed #ca8a04;
      padding: 4px 8px;
      font-size: 0.78rem;
      font-weight: 700;
      text-align: center;
      color: #854d0e;
    }

    /* RESULT SCREEN & VIP REWARD CARD */
    .result-card {
      text-align: center;
      background: linear-gradient(180deg, #fdf2f8 0%, #ffffff 55%, #f0fdf4 100%);
      padding: 24px 20px;
    }
    .result-stars { font-size: 2.8rem; margin: 6px 0; letter-spacing: 6px; }
    .result-stats { display: flex; justify-content: center; gap: 12px; flex-wrap: wrap; margin: 14px 0; }
    .stat-box {
      background: #fae8ff;
      border: 3px solid var(--border-dark);
      border-radius: 16px;
      padding: 10px 16px;
      min-width: 112px;
    }
    .stat-val { font-size: 1.45rem; font-weight: 800; color: #701a75; }
    .stat-lbl { font-size: 0.85rem; font-weight: 700; color: #64748b; }

    /* VIP Point Redemption Card (90%+) */
    .vip-card-section {
      margin: 16px auto;
      max-width: 560px;
    }
    .vip-reward-card {
      position: relative;
      background: linear-gradient(135deg, #fef08a 0%, #fbcfe8 48%, #bae6fd 100%);
      border: 4px solid #251542;
      border-radius: 24px;
      padding: 18px 20px;
      box-shadow: 0 8px 0 #251542, 0 0 24px rgba(250, 204, 21, 0.6);
      text-align: left;
      overflow: hidden;
    }
    .vip-card-inner {
      background: rgba(255, 255, 255, 0.9);
      border: 3px dashed #9333ea;
      border-radius: 18px;
      padding: 14px 16px;
    }
    .vip-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      border-bottom: 2.5px solid #e9d5ff;
      padding-bottom: 8px;
      margin-bottom: 10px;
    }
    .vip-title {
      font-size: 1.2rem;
      font-weight: 800;
      color: #701a75;
    }
    .vip-badge {
      background: #f59e0b;
      color: #fff;
      border: 2.5px solid #251542;
      padding: 3px 12px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.9rem;
    }
    .vip-body {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
    }
    .vip-details {
      flex: 1;
      min-width: 220px;
      font-size: 0.95rem;
      line-height: 1.6;
      font-weight: 600;
    }
    .vip-points-pill {
      display: inline-block;
      margin-top: 6px;
      background: #a3e635;
      border: 2.5px solid #251542;
      border-radius: 12px;
      padding: 4px 12px;
      font-weight: 800;
      font-size: 1.02rem;
      color: #1a2e05;
    }
    .vip-footer {
      margin-top: 10px;
      padding-top: 8px;
      border-top: 2px dashed #cbd5e1;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
      font-size: 0.8rem;
      font-weight: 700;
      color: #475569;
    }

    .vip-locked-box {
      margin: 14px auto;
      max-width: 520px;
      background: #f1f5f9;
      border: 3px dashed #64748b;
      border-radius: 18px;
      padding: 14px 18px;
      font-weight: 700;
      color: #475569;
      font-size: 0.95rem;
      line-height: 1.5;
    }

    /* MODAL (Time Lab) */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(18, 9, 36, 0.75);
      z-index: 50;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal-card {
      background: #fffdf7;
      border: 4px solid var(--border-dark);
      border-radius: 26px;
      box-shadow: 0 10px 0 var(--border-dark);
      max-width: 680px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      padding: 20px;
      animation: popIn 0.25s ease;
    }
    .lab-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; align-items: center; margin-top: 12px; }
    @media (max-width: 600px) { .lab-grid { grid-template-columns: 1fr; } }
    .lab-readout {
      background: #fdf2f8;
      border: 3px solid var(--border-dark);
      border-radius: 18px;
      padding: 12px;
      text-align: center;
    }
    .lab-time-thai { font-size: 1.35rem; font-weight: 800; color: #1e1b4b; margin: 4px 0; }

    .footer-credit {
      text-align: center;
      color: #f5d0fe;
      font-size: 0.85rem;
      margin-top: auto;
      padding-top: 14px;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="stars-bg" id="starsBg"></div>

  <div class="app-container">
    <!-- ==================== HOME SCREEN ==================== -->
    <section id="homeScreen" class="screen active">
      <div class="cartoon-card hero-banner">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:6px;">
          <span class="badge-curriculum">📘 คณิตศาสตร์ ป.2 บทที่ 7 : เวลา (สสวท.)</span>
          <button class="btn btn-yellow" style="padding:5px 12px; font-size:0.9rem;" onclick="toggleSound()" id="soundBtnHome">🔊 เสียง: เปิด</button>
        </div>

        <h1 class="game-title">ภารกิจพิชิตเวลา ป.2</h1>
        <p class="game-subtitle">ช่วยนางฟ้าเสกเวทมนตร์นาฬิกาหยุดซอมบี้! ได้คะแนน <strong>90% ขึ้นไป</strong> รับการ์ดแลกแต้มกับคุณครู 🎟️✨</p>

        <div class="mascot-row">
          <!-- Cute Fairy SVG -->
          <div class="float-anim" title="นางฟ้าพิทักษ์เวลา" id="homeFairySlot"></div>

          <div style="font-size:1.6rem; font-weight:800; color:#9333ea; padding-bottom:28px;">✨ VS ✨</div>

          <!-- Cute Zombie SVG -->
          <div class="float-anim-delay" title="ซอมบี้คิวท์">
            <svg width="104" height="104" viewBox="0 0 120 120">
              <rect x="16" y="72" width="28" height="12" rx="6" fill="#a3e635" stroke="#251542" stroke-width="4" transform="rotate(-12 30 78)"/>
              <rect x="76" y="72" width="28" height="12" rx="6" fill="#a3e635" stroke="#251542" stroke-width="4" transform="rotate(12 90 78)"/>
              <rect x="38" y="68" width="44" height="36" rx="14" fill="#a855f7" stroke="#251542" stroke-width="4"/>
              <path d="M46 68 L54 84 L60 72 L66 84 L74 68" fill="#fef08a" stroke="#251542" stroke-width="3"/>
              <rect x="31" y="20" width="58" height="52" rx="22" fill="#a3e635" stroke="#251542" stroke-width="4"/>
              <circle cx="60" cy="18" r="12" fill="#fde047" stroke="#251542" stroke-width="3.5"/>
              <circle cx="48" cy="10" r="5" fill="#fb7185" stroke="#251542" stroke-width="3"/>
              <circle cx="72" cy="10" r="5" fill="#fb7185" stroke="#251542" stroke-width="3"/>
              <line x1="60" y1="18" x2="60" y2="11" stroke="#251542" stroke-width="2.5" stroke-linecap="round"/>
              <line x1="60" y1="18" x2="65" y2="18" stroke="#ef4444" stroke-width="2.5" stroke-linecap="round"/>
              <circle cx="48" cy="44" r="8" fill="#fff" stroke="#251542" stroke-width="3"/>
              <circle cx="72" cy="44" r="7" fill="#fff" stroke="#251542" stroke-width="3"/>
              <circle cx="49" cy="44" r="3.5" fill="#251542"/>
              <circle cx="71" cy="45" r="3" fill="#251542"/>
              <rect x="68" y="27" width="14" height="7" rx="3" fill="#fed7aa" stroke="#251542" stroke-width="2" transform="rotate(18 75 30)"/>
              <path d="M47 58 Q60 66 73 58" fill="#fb7185" stroke="#251542" stroke-width="3"/>
              <rect x="53" y="59" width="6" height="5" fill="#fff" stroke="#251542" stroke-width="2"/>
            </svg>
          </div>
        </div>

        <!-- Student Name Input -->
        <div>
          <div class="student-input-wrap">
            <label for="studentNameHome" style="font-weight:800; color:#4c1d95;">👧🏻 ชื่อนักเรียน / ชั้น:</label>
            <input type="text" id="studentNameHome" class="student-input" placeholder="เช่น น้องกันดั้ม ป.2/5" oninput="syncStudentName(this.value)" />
          </div>
        </div>

        <div class="creator-box">
          <span class="creator-label">👩‍🏫 ผู้จัดทำสื่อการเรียนรู้</span>
          <span class="creator-name">นางวิรัลพัชษ์ สว่างเดือน</span>
          <span class="creator-role">ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP</span>
        </div>
      </div>

      <!-- 3 Difficulty Levels -->
      <div class="stages-grid">
        <div class="stage-card easy">
          <div>
            <div class="stage-header">
              <span class="diff-pill diff-easy">⭐ ด่าน 1 : ง่าย</span>
              <span class="stage-stars" id="stars-1">☆☆☆</span>
            </div>
            <h2 class="stage-title">ซอมบี้ตื่นสายกับนางฟ้า</h2>
            <p class="stage-desc">
              • อ่านปฏิทิน วัน เดือน จำนวนวัน (คม/ยน/ก.พ.)<br>
              • บอกเวลาเป็น <strong>นาฬิกา</strong> ช่วงกลางวัน (☀️) และกลางคืน (🌙)
            </p>
          </div>
          <button class="btn btn-green" onclick="startStage(1)">🧚‍♀️ ลุยด่าน 1 (10 ข้อ)</button>
        </div>

        <div class="stage-card medium">
          <div>
            <div class="stage-header">
              <span class="diff-pill diff-medium">⭐⭐ ด่าน 2 : ปานกลาง</span>
              <span class="stage-stars" id="stars-2">☆☆☆</span>
            </div>
            <h2 class="stage-title">เวทมนตร์ช่วง 5 นาที</h2>
            <p class="stage-desc">
              • อ่านเวลาเป็น <strong>นาฬิกาและนาที (ช่วง 5 นาที)</strong><br>
              • แยกแยะเวลากลางวัน (☀️) และกลางคืน (🌙) และปฏิทิน
            </p>
          </div>
          <button class="btn btn-yellow" onclick="startStage(2)">✨ ลุยด่าน 2 (10 ข้อ)</button>
        </div>

        <div class="stage-card hard">
          <div>
            <div class="stage-header">
              <span class="diff-pill diff-hard">⭐⭐⭐ ด่าน 3 : ยาก</span>
              <span class="stage-stars" id="stars-3">☆☆☆</span>
            </div>
            <h2 class="stage-title">บอสซอมบี้เจ้าแห่งระยะเวลา</h2>
            <p class="stage-desc">
              • บอกระยะเวลาเป็น <strong>ชั่วโมง</strong> และเป็น <strong>นาที</strong><br>
              • หาเวลาสิ้นสุด เปรียบเทียบระยะเวลา และโจทย์ปัญหา
            </p>
          </div>
          <button class="btn btn-pink" onclick="startStage(3)">🌟 ลุยด่าน 3 (10 ข้อ)</button>
        </div>
      </div>

      <div class="home-actions">
        <button class="btn btn-blue" onclick="openLab()">🕰️ ห้องเรียนทบทวนเวลา (Time Lab)</button>
      </div>
    </section>

    <!-- ==================== GAME SCREEN ==================== -->
    <section id="gameScreen" class="screen">
      <div class="hud-bar">
        <div class="hud-group">
          <button class="btn btn-purple" style="padding:6px 12px; font-size:0.9rem;" onclick="exitToMenu()">🏠 หน้าแรก</button>
          <span class="hud-pill" id="hudStageLabel">ด่าน 1</span>
          <span class="hud-pill" id="hudProgress">ข้อ 1 / 10</span>
        </div>
        <div class="hud-group">
          <span class="hud-pill hud-hearts" id="hudHearts">❤️❤️❤️</span>
          <span class="hud-pill hud-score">🌟 <span id="hudScore">0</span></span>
          <span class="hud-pill hud-combo" id="hudCombo">✨ คอมโบ x2</span>
          <button class="btn btn-yellow" style="padding:6px 10px; font-size:0.9rem;" onclick="toggleSound()" id="soundBtnGame">🔊</button>
        </div>
      </div>

      <!-- Fairy vs Zombie Arena -->
      <div class="battle-arena" id="battleArena">
        <div class="arena-sky-icon" id="arenaSkyIcon">☀️</div>

        <div class="fairy-castle">
          <div style="background:#fdf2f8; border:3px solid #251542; border-radius:14px 14px 0 0; padding:6px 8px; text-align:center; font-weight:800; font-size:0.75rem; line-height:1.15;">
            🏰<br>ป.2
          </div>
          <div class="hero-unit" id="heroUnit"></div>
        </div>

        <div class="magic-beam" id="magicBeam"></div>

        <div class="zombie-walker" id="zombieWalker" style="left: 72%;">
          <div class="zombie-bubble" id="zombieBubble">แบร่! กี่โมงแล้ว?</div>
          <div class="zombie-body-wrap" id="zombieSvgHolder"></div>
        </div>
      </div>

      <!-- Question Card -->
      <div class="cartoon-card">
        <div class="question-layout">
          <div class="visual-box" id="visualBox"></div>

          <div class="question-text-box">
            <span class="q-category-tag" id="qCategoryTag">หมวดเวลา</span>
            <p class="q-prompt" id="qPrompt">กำลังโหลดคำถาม...</p>

            <div class="choices-grid" id="choicesGrid"></div>

            <div class="feedback-box" id="feedbackBox">
              <div class="feedback-text" id="feedbackText"></div>
              <button class="btn btn-green" id="nextBtn" onclick="nextQuestion()">ข้อต่อไป ➡️</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== RESULT SCREEN ==================== -->
    <section id="resultScreen" class="screen">
      <div class="cartoon-card result-card">
        <div id="resultMascot" style="margin-bottom:4px;"></div>
        <h2 id="resultTitle" style="font-size:1.85rem; margin:4px 0; color:#251542;">ภารกิจสำเร็จ! 🎉</h2>
        <p id="resultSub" style="margin:0; font-weight:700; color:#7e22ce;"></p>

        <div class="result-stars" id="resultStars">⭐⭐⭐</div>

        <div class="result-stats">
          <div class="stat-box">
            <div class="stat-val" id="resAccuracy">100%</div>
            <div class="stat-lbl">ความแม่นยำ</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="resCorrect">0 / 10</div>
            <div class="stat-lbl">ตอบถูก</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="resScore">0</div>
            <div class="stat-lbl">คะแนนรวม</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="resBestCombo">x0</div>
            <div class="stat-lbl">คอมโบสูงสุด</div>
          </div>
        </div>

        <!-- VIP Reward Card (Only for 90% and above!) -->
        <div id="vipRewardSection" class="vip-card-section" style="display:none;">
          <div style="margin-bottom:10px; display:flex; justify-content:center; align-items:center; gap:8px; flex-wrap:wrap;">
            <label for="studentNameResult" style="font-weight:800; color:#701a75;">✏️ แก้ไขชื่อบนการ์ด:</label>
            <input type="text" id="studentNameResult" class="student-input" placeholder="พิมพ์ชื่อ-ชั้น เช่น น้องกันดั้ม ป.2/5" oninput="syncStudentName(this.value)" />
          </div>

          <div class="vip-reward-card" id="vipCardVisual">
            <div class="vip-card-inner">
              <div class="vip-header">
                <span class="vip-title">🎟️ การ์ดแลกแต้มคะแนนกับคุณครู</span>
                <span class="vip-badge" id="vipAccBadge">🏆 100% VIP</span>
              </div>
              <div class="vip-body">
                <div id="vipFairyBadge"></div>
                <div class="vip-details">
                  <div>👧🏻 <strong>ชื่อนักเรียน :</strong> <span id="vipStudentName">นักเรียนคนเก่ง ป.2</span></div>
                  <div>🎯 <strong>ผ่านด่าน :</strong> <span id="vipStageName">ด่าน 1 : ง่าย</span></div>
                  <div>📊 <strong>ผลคะแนน :</strong> <span id="vipScoreLine">10 / 10 ข้อ (100%)</span></div>
                  <div class="vip-points-pill" id="vipPointValue">🎁 แลก +1 แต้มคะแนนกับคุณครู</div>
                </div>
              </div>
              <div class="vip-footer">
                <span>📅 <span id="vipDateTime"></span></span>
                <span>🔐 รหัสการ์ด: <strong id="vipCode">MEP-0000</strong></span>
              </div>
              <div style="text-align:center; font-size:0.8rem; font-weight:700; color:#be185d; margin-top:6px;">
                👩‍🏫 รับรองโดย : นางวิรัลพัชษ์ สว่างเดือน (ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP)
              </div>
            </div>
          </div>

          <div style="margin-top:12px;">
            <button class="btn btn-gold" onclick="downloadRewardCardPNG()">💾 บันทึกการ์ดเป็นรูปภาพ (ส่งคุณครู)</button>
          </div>
        </div>

        <!-- Locked Notice if < 90% -->
        <div id="vipLockedBox" class="vip-locked-box" style="display:none;">
          🔒 <strong>การ์ดแลกแต้มคะแนนกับคุณครูยังไม่ปลดล็อก</strong><br>
          <span id="vipLockedMsg">ต้องทำคะแนนให้ได้ 90% ขึ้นไป (ตอบถูกอย่างน้อย 9 จาก 10 ข้อ) จึงจะได้รับสิทธิ์การ์ดแลกแต้มนะจ๊ะ สู้ๆ!</span>
        </div>

        <div class="home-actions" style="margin-top:16px;">
          <button class="btn btn-green" onclick="replayStage()">🔄 เล่นด่านนี้อีกครั้ง</button>
          <button class="btn btn-yellow" id="nextStageBtn" onclick="goNextStage()">🧚‍♀️ ไปด่านถัดไป</button>
          <button class="btn btn-purple" onclick="exitToMenu()">🏠 กลับหน้าเลือกด่าน</button>
        </div>
      </div>
    </section>

    <div class="footer-credit">
      สื่อการสอนคณิตศาสตร์ ป.2 บทที่ 7 เรื่องเวลา (สสวท.) 
      • ผู้จัดทำ: นางวิรัลพัชษ์ สว่างเดือน (ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP)
    </div>
  </div>

  <!-- ==================== TIME LAB MODAL ==================== -->
  <div class="modal-backdrop" id="labModal">
    <div class="modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
        <h2 style="margin:0; font-size:1.35rem;">🧚‍♀️ ห้องเรียนทบทวนเวลาของนางฟ้า (Time Lab)</h2>
        <button class="btn btn-pink" style="padding:5px 12px;" onclick="closeLab()">✖ ปิด</button>
      </div>

      <div class="lab-grid">
        <div style="display:flex; flex-direction:column; align-items:center; gap:8px;">
          <div id="labClockHolder"></div>
          <div style="display:flex; gap:8px; flex-wrap:wrap; justify-content:center;">
            <button class="btn btn-yellow" style="padding:6px 12px; font-size:0.9rem;" onclick="labToggleDay()">☀️/🌙 สลับกลางวัน-กลางคืน</button>
          </div>
        </div>

        <div style="display:flex; flex-direction:column; gap:10px;">
          <div class="lab-readout">
            <div id="labPeriodTag" style="font-weight:800; color:#be185d;">☀️ เวลากลางวัน (6:00 - 17:55)</div>
            <div class="lab-time-thai" id="labThaiText">9 นาฬิกา 15 นาที</div>
            <div style="font-size:0.85rem; color:#475569; font-weight:600;">เข็มสั้น (สีแดง) บอกชั่วโมง • เข็มยาว (สีน้ำเงิน) บอกนาที</div>
          </div>

          <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
            <button class="btn btn-blue" onclick="labAddMinutes(-60)">⏪ -1 ชั่วโมง</button>
            <button class="btn btn-blue" onclick="labAddMinutes(60)">⏩ +1 ชั่วโมง</button>
            <button class="btn btn-green" onclick="labAddMinutes(-5)">◀️ -5 นาที</button>
            <button class="btn btn-green" onclick="labAddMinutes(5)">▶️ +5 นาที</button>
          </div>

          <div style="background:#fef3c7; border:2.5px solid #251542; border-radius:14px; padding:10px; font-size:0.85rem; line-height:1.45;">
            <strong>📅 เคล็ดลับจำปฏิทิน (สสวท. ป.2):</strong><br>
            • ลงท้ายด้วย <strong>"คม"</strong> มี <strong>31 วัน</strong> (7 เดือน)<br>
            • ลงท้ายด้วย <strong>"ยน"</strong> มี <strong>30 วัน</strong> (4 เดือน)<br>
            • <strong>กุมภาพันธ์</strong> มี <strong>28 หรือ 29 วัน</strong> (1 ปีมี 12 เดือน)
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Hidden canvas for exporting Reward Card PNG -->
  <canvas id="rewardCanvas" width="900" height="540" style="display:none;"></canvas>

  <script>
    /* ============================================================
       SOUND ENGINE (Web Audio API)
       ============================================================ */
    let soundEnabled = true;
    let audioCtx = null;

    function getAudioCtx() {
      if (!audioCtx) {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (Ctx) audioCtx = new Ctx();
      }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    function playTone(freq, duration, type = 'sine', vol = 0.14, delay = 0) {
      if (!soundEnabled) return;
      const ctx = getAudioCtx();
      if (!ctx) return;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
      gain.gain.setValueAtTime(0.001, ctx.currentTime + delay);
      gain.gain.exponentialRampToValueAtTime(vol, ctx.currentTime + delay + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + delay);
      osc.stop(ctx.currentTime + delay + duration + 0.02);
    }

    function playClick() { playTone(620, 0.07, 'sine', 0.1); }
    function playCorrect() {
      playTone(659.25, 0.12, 'sine', 0.15, 0);
      playTone(783.99, 0.12, 'sine', 0.15, 0.07);
      playTone(987.77, 0.15, 'sine', 0.15, 0.14);
      playTone(1318.5, 0.28, 'triangle', 0.14, 0.21);
    }
    function playWrong() {
      playTone(310, 0.14, 'triangle', 0.12, 0);
      playTone(230, 0.24, 'triangle', 0.12, 0.12);
    }
    function playWin() {
      const notes = [587, 740, 880, 1175, 880, 1175];
      const times = [0, 0.1, 0.2, 0.32, 0.48, 0.6];
      notes.forEach((n, i) => playTone(n, 0.24, 'triangle', 0.15, times[i]));
    }
    function playLose() {
      const notes = [392, 349, 330, 261];
      notes.forEach((n, i) => playTone(n, 0.24, 'triangle', 0.13, i * 0.18));
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('soundBtnHome').textContent = soundEnabled ? '🔊 เสียง: เปิด' : '🔇 เสียง: ปิด';
      document.getElementById('soundBtnGame').textContent = soundEnabled ? '🔊' : '🔇';
      if (soundEnabled) playClick();
    }

    /* ============================================================
       STAR BACKGROUND & STUDENT NAME SYNC
       ============================================================ */
    (function initStars() {
      const box = document.getElementById('starsBg');
      const colors = ['#fef08a', '#fbcfe8', '#bae6fd'];
      for (let i = 0; i < 40; i++) {
        const s = document.createElement('div');
        s.className = 'star-dot';
        const size = (Math.random() * 4 + 2).toFixed(1);
        s.style.width = size + 'px';
        s.style.height = size + 'px';
        s.style.background = colors[i % colors.length];
        s.style.left = (Math.random() * 100) + '%';
        s.style.top = (Math.random() * 100) + '%';
        s.style.animationDelay = (Math.random() * 3) + 's';
        box.appendChild(s);
      }
    })();

    let studentName = localStorage.getItem('zombieFairyTimeP2_studentName') || '';
    document.getElementById('studentNameHome').value = studentName;
    document.getElementById('studentNameResult').value = studentName;

    function syncStudentName(val) {
      studentName = val;
      localStorage.setItem('zombieFairyTimeP2_studentName', val);
      document.getElementById('studentNameHome').value = val;
      document.getElementById('studentNameResult').value = val;
      const displayEl = document.getElementById('vipStudentName');
      if (displayEl) {
        displayEl.textContent = val.trim() ? val.trim() : 'นักเรียนคนเก่ง ป.2';
      }
    }

    /* ============================================================
       CUTE FAIRY SVG & ZOMBIE SVGs
       ============================================================ */
    function getFairySVG(size = 104) {
      return `
        <svg width="${size}" height="${size}" viewBox="0 0 130 130">
          <g class="wing-flutter">
            <path d="M54 62 C20 34, 8 58, 22 76 C30 85, 48 80, 56 72 Z" fill="#a5f3fc" fill-opacity="0.88" stroke="#251542" stroke-width="3.5"/>
            <path d="M52 74 C24 78, 18 98, 34 104 C44 107, 52 94, 56 82 Z" fill="#fbcfe8" fill-opacity="0.88" stroke="#251542" stroke-width="3.5"/>
            <path d="M72 62 C104 34, 116 58, 102 76 C94 85, 76 80, 68 72 Z" fill="#a5f3fc" fill-opacity="0.88" stroke="#251542" stroke-width="3.5"/>
            <path d="M74 74 C100 78, 106 98, 90 104 C80 107, 72 94, 68 82 Z" fill="#fbcfe8" fill-opacity="0.88" stroke="#251542" stroke-width="3.5"/>
          </g>
          <path d="M46 72 L34 106 Q62 114 90 106 L78 72 Z" fill="#f472b6" stroke="#251542" stroke-width="4" stroke-linejoin="round"/>
          <path d="M44 90 Q62 98 80 90" fill="none" stroke="#fef08a" stroke-width="3" stroke-linecap="round"/>
          <circle cx="62" cy="82" r="6" fill="#fde047" stroke="#251542" stroke-width="2.5"/>
          <circle cx="38" cy="40" r="13" fill="#7c3aed" stroke="#251542" stroke-width="3.5"/>
          <circle cx="86" cy="40" r="13" fill="#7c3aed" stroke="#251542" stroke-width="3.5"/>
          <circle cx="62" cy="46" r="25" fill="#fde68a" stroke="#251542" stroke-width="4"/>
          <path d="M37 42 C40 20, 84 20, 87 42 C78 30, 68 30, 62 35 C56 30, 46 30, 37 42 Z" fill="#8b5cf6" stroke="#251542" stroke-width="3.5"/>
          <polygon points="48,24 54,10 62,20 70,10 76,24" fill="#fde047" stroke="#251542" stroke-width="3" stroke-linejoin="round"/>
          <circle cx="62" cy="18" r="3" fill="#f43f5e"/>
          <circle cx="52" cy="49" r="4.2" fill="#251542"/>
          <circle cx="72" cy="49" r="4.2" fill="#251542"/>
          <circle cx="53.5" cy="47.2" r="1.5" fill="#fff"/>
          <circle cx="73.5" cy="47.2" r="1.5" fill="#fff"/>
          <circle cx="44" cy="56" r="4" fill="#fb7185" opacity="0.7"/>
          <circle cx="80" cy="56" r="4" fill="#fb7185" opacity="0.7"/>
          <path d="M56 58 Q62 64 68 58" fill="none" stroke="#251542" stroke-width="3" stroke-linecap="round"/>
          <line x1="92" y1="88" x2="112" y2="50" stroke="#f59e0b" stroke-width="5" stroke-linecap="round"/>
          <polygon points="113,30 117,40 128,40 119,47 122,57 113,51 104,57 107,47 98,40 109,40" fill="#fde047" stroke="#251542" stroke-width="3"/>
          <circle cx="113" cy="45" r="7" fill="#fff" stroke="#251542" stroke-width="2.5"/>
          <line x1="113" y1="45" x2="113" y2="40" stroke="#ef4444" stroke-width="2" stroke-linecap="round"/>
          <line x1="113" y1="45" x2="117" y2="45" stroke="#2563eb" stroke-width="2" stroke-linecap="round"/>
        </svg>
      `;
    }

    function getZombieSVG(stage) {
      if (stage === 1) {
        return `
          <svg width="74" height="74" viewBox="0 0 120 120">
            <rect x="16" y="72" width="28" height="12" rx="6" fill="#a3e635" stroke="#251542" stroke-width="4" transform="rotate(-12 30 78)"/>
            <rect x="38" y="68" width="44" height="36" rx="14" fill="#a855f7" stroke="#251542" stroke-width="4"/>
            <rect x="31" y="20" width="58" height="52" rx="22" fill="#a3e635" stroke="#251542" stroke-width="4"/>
            <circle cx="60" cy="18" r="12" fill="#fde047" stroke="#251542" stroke-width="3.5"/>
            <circle cx="48" cy="44" r="8" fill="#fff" stroke="#251542" stroke-width="3"/>
            <circle cx="72" cy="44" r="7" fill="#fff" stroke="#251542" stroke-width="3"/>
            <circle cx="49" cy="44" r="3.5" fill="#251542"/>
            <circle cx="71" cy="45" r="3" fill="#251542"/>
            <path d="M47 58 Q60 66 73 58" fill="#fb7185" stroke="#251542" stroke-width="3"/>
          </svg>`;
      } else if (stage === 2) {
        return `
          <svg width="74" height="74" viewBox="0 0 120 120">
            <rect x="16" y="72" width="28" height="12" rx="6" fill="#6ee7b7" stroke="#251542" stroke-width="4" transform="rotate(-12 30 78)"/>
            <rect x="38" y="68" width="44" height="36" rx="14" fill="#0284c7" stroke="#251542" stroke-width="4"/>
            <rect x="31" y="22" width="58" height="50" rx="22" fill="#6ee7b7" stroke="#251542" stroke-width="4"/>
            <path d="M32 30 Q60 2 88 30 Z" fill="#f43f5e" stroke="#251542" stroke-width="4"/>
            <circle cx="60" cy="10" r="6" fill="#fff" stroke="#251542" stroke-width="3"/>
            <circle cx="48" cy="45" r="7.5" fill="#fff" stroke="#251542" stroke-width="3"/>
            <circle cx="72" cy="45" r="7.5" fill="#fff" stroke="#251542" stroke-width="3"/>
            <circle cx="47" cy="46" r="3.2" fill="#251542"/>
            <circle cx="71" cy="46" r="3.2" fill="#251542"/>
            <ellipse cx="60" cy="60" rx="8" ry="5" fill="#fb7185" stroke="#251542" stroke-width="3"/>
          </svg>`;
      }
      return `
        <svg width="82" height="82" viewBox="0 0 120 120">
          <path d="M24 72 L12 108 L108 108 L96 72 Z" fill="#be123c" stroke="#251542" stroke-width="4"/>
          <rect x="36" y="68" width="48" height="38" rx="14" fill="#4c1d95" stroke="#251542" stroke-width="4"/>
          <rect x="29" y="22" width="62" height="52" rx="22" fill="#86efac" stroke="#251542" stroke-width="4"/>
          <polygon points="36,24 42,6 54,18 60,4 66,18 78,6 84,24" fill="#facc15" stroke="#251542" stroke-width="3.5" stroke-linejoin="round"/>
          <circle cx="48" cy="45" r="8" fill="#fef08a" stroke="#251542" stroke-width="3"/>
          <circle cx="72" cy="45" r="8" fill="#fef08a" stroke="#251542" stroke-width="3"/>
          <circle cx="48" cy="45" r="3.5" fill="#dc2626"/>
          <circle cx="72" cy="45" r="3.5" fill="#dc2626"/>
          <path d="M46 58 L54 63 L60 58 L66 63 L74 58" fill="none" stroke="#251542" stroke-width="3.5" stroke-linecap="round"/>
        </svg>`;
    }

    document.getElementById('homeFairySlot').innerHTML = getFairySVG(108);
    document.getElementById('heroUnit').innerHTML = getFairySVG(78);
    document.getElementById('vipFairyBadge').innerHTML = getFairySVG(88);

    /* ============================================================
       HELPERS: THAI TIME, CALENDARS, SVG CLOCKS
       ============================================================ */
    const THAI_DAYS = ['อาทิตย์', 'จันทร์', 'อังคาร', 'พุธ', 'พฤหัสบดี', 'ศุกร์', 'เสาร์'];
    const THAI_DAYS_SHORT = ['อา.', 'จ.', 'อ.', 'พ.', 'พฤ.', 'ศ.', 'ส.'];
    const THAI_MONTHS = [
      { name: 'มกราคม', days: 31, note: 'วันขึ้นปีใหม่ (1 ม.ค.)' },
      { name: 'กุมภาพันธ์', days: 28, note: 'มี 28 หรือ 29 วัน' },
      { name: 'มีนาคม', days: 31, note: 'ลงท้ายด้วย คม (31 วัน)' },
      { name: 'เมษายน', days: 30, note: 'วันสงกรานต์ (13-15 เม.ย.)' },
      { name: 'พฤษภาคม', days: 31, note: 'ลงท้ายด้วย คม (31 วัน)' },
      { name: 'มิถุนายน', days: 30, note: 'ลงท้ายด้วย ยน (30 วัน)' },
      { name: 'กรกฎาคม', days: 31, note: 'ลงท้ายด้วย คม (31 วัน)' },
      { name: 'สิงหาคม', days: 31, note: 'วันแม่แห่งชาติ (12 ส.ค.)' },
      { name: 'กันยายน', days: 30, note: 'ลงท้ายด้วย ยน (30 วัน)' },
      { name: 'ตุลาคม', days: 31, note: 'ลงท้ายด้วย คม (31 วัน)' },
      { name: 'พฤศจิกายน', days: 30, note: 'วันลอยกระทง' },
      { name: 'ธันวาคม', days: 31, note: 'วันพ่อแห่งชาติ (5 ธ.ค.)' }
    ];

    function randInt(min, max) { return Math.floor(Math.random() * (max - min + 1)) + min; }
    function pickRandom(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function formatThaiTime(h, m = 0) {
      return m === 0 ? `${h} นาฬิกา` : `${h} นาฬิกา ${m} นาที`;
    }
    function isDayHour(h) { return h >= 6 && h < 18; }

    function buildAnalogClockSVG(hour, minute, size = 165, isDay = true) {
      const hourAngle = ((hour % 12) + minute / 60) * 30;
      const minAngle = minute * 6;
      const bgRing = isDay ? '#fef08a' : '#c7d2fe';
      const rimColor = isDay ? '#f472b6' : '#6366f1';

      let ticks = '';
      for (let i = 0; i < 60; i++) {
        const angle = i * 6 * Math.PI / 180;
        const isMajor = i % 5 === 0;
        const r1 = isMajor ? 70 : 74;
        const r2 = 79;
        const x1 = 100 + r1 * Math.sin(angle);
        const y1 = 100 - r1 * Math.cos(angle);
        const x2 = 100 + r2 * Math.sin(angle);
        const y2 = 100 - r2 * Math.cos(angle);
        ticks += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="#251542" stroke-width="${isMajor ? 3 : 1.4}" stroke-linecap="round"/>`;
      }

      let nums = '';
      for (let n = 1; n <= 12; n++) {
        const angle = n * 30 * Math.PI / 180;
        const x = 100 + 57 * Math.sin(angle);
        const y = 100 - 57 * Math.cos(angle) + 5;
        nums += `<text x="${x.toFixed(1)}" y="${y.toFixed(1)}" text-anchor="middle" font-family="Kanit, Mali, sans-serif" font-size="14.5" font-weight="800" fill="#251542">${n}</text>`;
      }

      const hrRad = hourAngle * Math.PI / 180;
      const hx = 100 + 36 * Math.sin(hrRad);
      const hy = 100 - 36 * Math.cos(hrRad);
      const mnRad = minAngle * Math.PI / 180;
      const mx = 100 + 58 * Math.sin(mnRad);
      const my = 100 - 58 * Math.cos(mnRad);

      return `
        <svg width="${size}" height="${size}" viewBox="0 0 200 200">
          <circle cx="42" cy="36" r="16" fill="${rimColor}" stroke="#251542" stroke-width="5"/>
          <circle cx="158" cy="36" r="16" fill="${rimColor}" stroke="#251542" stroke-width="5"/>
          <circle cx="100" cy="100" r="88" fill="${bgRing}" stroke="#251542" stroke-width="6"/>
          <circle cx="100" cy="100" r="80" fill="#ffffff" stroke="#251542" stroke-width="3.5"/>
          ${ticks}
          ${nums}
          <line x1="100" y1="100" x2="${hx.toFixed(1)}" y2="${hy.toFixed(1)}" stroke="#ef4444" stroke-width="7.5" stroke-linecap="round"/>
          <line x1="100" y1="100" x2="${mx.toFixed(1)}" y2="${my.toFixed(1)}" stroke="#2563eb" stroke-width="5" stroke-linecap="round"/>
          <circle cx="100" cy="100" r="6.5" fill="#fde047" stroke="#251542" stroke-width="3"/>
        </svg>
      `;
    }

    function buildMiniCalendarHTML(monthIdx, startDow, highlightDay = null, customNote = null) {
      const m = THAI_MONTHS[monthIdx];
      let cells = THAI_DAYS_SHORT.map((d, idx) => {
        const bg = ['#fecaca', '#fef08a', '#fbcfe8', '#bbf7d0', '#fed7aa', '#bae6fd', '#e9d5ff'][idx];
        return `<div class="cal-dow" style="background:${bg}">${d}</div>`;
      }).join('');

      for (let i = 0; i < startDow; i++) cells += `<div class="cal-day"></div>`;
      for (let d = 1; d <= m.days; d++) {
        const dow = (startDow + d - 1) % 7;
        let cls = 'cal-day';
        if (dow === 0) cls += ' sun';
        if (dow === 6) cls += ' sat';
        if (d === highlightDay) cls += ' highlight';
        cells += `<div class="${cls}">${d}</div>`;
      }

      return `
        <div class="mini-cal">
          <div class="cal-header">📅 ${m.name}</div>
          <div class="cal-grid">${cells}</div>
          <div class="cal-note">${customNote || m.note}</div>
        </div>
      `;
    }

    function makeUniqueChoices(correctStr, candidates) {
      const set = new Set([correctStr]);
      for (const c of candidates) {
        if (set.size >= 4) break;
        if (c && c !== correctStr) set.add(c);
      }
      return shuffle(Array.from(set));
    }

    /* ============================================================
       QUESTION GENERATORS (IPST Grade 2 Chapter 7 - 10 Questions)
       ============================================================ */
    function genStage1Question(index) {
      const type = index % 4;

      if (type === 0) {
        const h = pickRandom([6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]);
        const contexts = {
          6: 'ตอนเช้าพระอาทิตย์ขึ้น ☀️', 7: 'ตอนเช้าก่อนไปโรงเรียน ☀️', 8: 'เวลาเคารพธงชาติตอนเช้า ☀️',
          9: 'ช่วงเวลาเรียนตอนสาย ☀️', 10: 'ช่วงเวลาเรียนตอนสาย ☀️', 11: 'ช่วงสายใกล้เที่ยง ☀️',
          12: 'เวลาพักกลางวัน ☀️', 13: 'ช่วงบ่ายหลังอาหารกลางวัน ☀️', 14: 'ช่วงบ่ายในห้องเรียน ☀️',
          15: 'ช่วงบ่ายใกล้เลิกเรียน ☀️', 16: 'เวลาเลิกเรียนตอนเย็น ☀️', 17: 'ช่วงเย็นก่อนพระอาทิตย์ตก ☀️'
        };
        const correct = formatThaiTime(h, 0);
        const nightAlt = h === 12 ? 24 : (h < 12 ? h + 12 : h - 12);
        const cands = [
          formatThaiTime(nightAlt, 0),
          formatThaiTime(h === 17 ? 16 : h + 1, 0),
          formatThaiTime(h === 6 ? 7 : h - 1, 0),
          formatThaiTime((h % 12) || 12, 0)
        ];
        return {
          category: '⏰ การบอกเวลาเป็นนาฬิกา (กลางวัน)',
          isDay: true,
          visualHTML: `<div class="time-badge day">☀️ เวลากลางวัน</div>${buildAnalogClockSVG(h, 0, 170, true)}`,
          prompt: `นางฟ้าตัวน้อยมองนาฬิกาใน${contexts[h]} นาฬิกาบอกเวลาใด?`,
          choices: makeUniqueChoices(correct, cands),
          correct,
          explain: `เวลากลางวัน เข็มสั้นชี้เลข ${h % 12 || 12} เข็มยาวชี้เลข 12 คือ ${correct}`
        };
      }

      if (type === 1) {
        const h = pickRandom([18, 19, 20, 21, 22, 23, 24, 1, 2, 3, 4, 5]);
        const desc = h >= 18 && h <= 23 ? 'เวลากลางคืน 🌙' : (h === 24 ? 'เวลาเที่ยงคืน 🌙' : 'เวลากลางคืน (หลังเที่ยงคืน) 🌙');
        const correct = formatThaiTime(h, 0);
        const dayAlt = h === 24 ? 12 : (h >= 18 ? h - 12 : h + 12);
        const cands = [
          formatThaiTime(dayAlt, 0),
          formatThaiTime(h === 24 ? 23 : h + 1, 0),
          formatThaiTime(h === 1 ? 2 : h - 1, 0),
          formatThaiTime(h === 24 ? 1 : 24, 0)
        ];
        return {
          category: '⏰ การบอกเวลาเป็นนาฬิกา (กลางคืน)',
          isDay: false,
          visualHTML: `<div class="time-badge night">🌙 เวลากลางคืน</div>${buildAnalogClockSVG(h, 0, 170, false)}`,
          prompt: `ซอมบี้คิวท์แอบดูนาฬิกาของนางฟ้าใน${desc} นาฬิกาบอกเวลาใด?`,
          choices: makeUniqueChoices(correct, cands),
          correct,
          explain: `เวลากลางคืน เข็มสั้นชี้เลข ${h % 12 || 12} เข็มยาวชี้เลข 12 อ่านว่า ${correct}`
        };
      }

      if (type === 2) {
        const bank = [
          { q: 'เดือนที่ลงท้ายด้วย "คม" เช่น มกราคม มีนาคม มีทั้งหมดกี่วัน?', a: '31 วัน', c: ['30 วัน', '28 วัน', '29 วัน'], ex: 'เดือนที่ลงท้ายด้วย "คม" ทุกเดือนมี 31 วัน' },
          { q: 'เดือนที่ลงท้ายด้วย "ยน" เช่น เมษายน กันยายน มีทั้งหมดกี่วัน?', a: '30 วัน', c: ['31 วัน', '28 วัน', '29 วัน'], ex: 'เดือนที่ลงท้ายด้วย "ยน" ทุกเดือนมี 30 วัน' },
          { q: 'เดือนใดที่มีจำนวนวันน้อยกว่า 30 วัน?', a: 'เดือนกุมภาพันธ์', c: ['เดือนมกราคม', 'เดือนเมษายน', 'เดือนธันวาคม'], ex: 'เดือนกุมภาพันธ์มี 28 วัน หรือ 29 วัน จึงน้อยกว่า 30 วัน' },
          { q: 'ใน 1 ปี มีทั้งหมดกี่เดือน?', a: '12 เดือน', c: ['7 เดือน', '10 เดือน', '24 เดือน'], ex: '1 ปี มี 12 เดือน ตั้งแต่มกราคมถึงธันวาคม' },
          { q: 'เดือนแรกของปี คือเดือนใด และเดือนสุดท้ายของปี คือเดือนใด?', a: 'มกราคม และ ธันวาคม', c: ['มกราคม และ พฤศจิกายน', 'กุมภาพันธ์ และ ธันวาคม', 'มีนาคม และ ธันวาคม'], ex: 'เดือนที่ 1 คือ มกราคม และเดือนที่ 12 คือ ธันวาคม' },
          { q: 'เดือนสิงหาคม เป็นเดือนที่ 8 ของปี มีจำนวนกี่วัน?', a: '31 วัน', c: ['30 วัน', '28 วัน', '29 วัน'], ex: 'สิงหาคม ลงท้ายด้วย "คม" จึงมี 31 วัน' }
        ];
        const item = pickRandom(bank);
        return {
          category: '📅 ความรู้เรื่องปฏิทิน',
          isDay: true,
          visualHTML: `<div style="font-size:4.2rem; line-height:1;">🧚‍♀️📅</div><div style="font-weight:800; color:#701a75; margin-top:8px; text-align:center;">1 ปี มี 12 เดือน<br>1 สัปดาห์ มี 7 วัน</div>`,
          prompt: item.q,
          choices: makeUniqueChoices(item.a, item.c),
          correct: item.a,
          explain: item.ex
        };
      }

      const monthIdx = pickRandom([0, 3, 7, 11]);
      const startDow = randInt(0, 6);
      const targetDay = randInt(2, 26);
      const ansDow = THAI_DAYS[(startDow + targetDay - 1) % 7];
      return {
        category: '📅 การอ่านปฏิทิน',
        isDay: true,
        visualHTML: buildMiniCalendarHTML(monthIdx, startDow, targetDay, `นางฟ้าชี้ช่องสีเหลืองวันที่ ${targetDay}`),
        prompt: `จากปฏิทินเดือน${THAI_MONTHS[monthIdx].name} วันที่ ${targetDay} ตรงกับวันอะไร?`,
        choices: makeUniqueChoices(`วัน${ansDow}`, THAI_DAYS.map(d => `วัน${d}`)),
        correct: `วัน${ansDow}`,
        explain: `ดูแถวบนสุดตรงกับเลข ${targetDay} คือ วัน${ansDow}`
      };
    }

    function genStage2Question(index) {
      if (index === 3 || index === 7 || index === 9) {
        const monthIdx = randInt(0, 11);
        const startDow = randInt(0, 6);
        const m = THAI_MONTHS[monthIdx];
        if (index === 3) {
          let sunCount = 0;
          for (let d = 1; d <= m.days; d++) if ((startDow + d - 1) % 7 === 0) sunCount++;
          return {
            category: '📅 วิเคราะห์ปฏิทิน',
            isDay: true,
            visualHTML: buildMiniCalendarHTML(monthIdx, startDow, null, 'นับวันอาทิตย์ (อา.) ในปฏิทิน'),
            prompt: `จากปฏิทิน เดือน${m.name}นี้ มีวันอาทิตย์ทั้งหมดกี่วัน?`,
            choices: makeUniqueChoices(`${sunCount} วัน`, [`${sunCount - 1} วัน`, `${sunCount + 1} วัน`, `${sunCount + 2} วัน`]),
            correct: `${sunCount} วัน`,
            explain: `นับเลขในช่องคอลัมน์วันอาทิตย์ (อา.) มีทั้งหมด ${sunCount} วัน`
          };
        } else {
          const d1 = randInt(2, 18);
          const dowName = THAI_DAYS[(startDow + d1 - 1) % 7];
          const ans = d1 + 7;
          return {
            category: '📅 วิเคราะห์ปฏิทิน',
            isDay: true,
            visualHTML: buildMiniCalendarHTML(monthIdx, startDow, d1, `วันนี้คือวันที่ ${d1}`),
            prompt: `จากปฏิทิน ถ้านางฟ้านัดซอมบี้กินขนมวัน${dowName}ที่ ${d1} และนัดอีกทีในอีก 1 สัปดาห์ข้างหน้า (7 วัน) จะตรงกับวันที่เท่าไร?`,
            choices: makeUniqueChoices(`วันที่ ${ans}`, [`วันที่ ${d1 + 6}`, `วันที่ ${d1 + 8}`, `วันที่ ${d1 + 5}`]),
            correct: `วันที่ ${ans}`,
            explain: `1 สัปดาห์ มี 7 วัน ดังนั้น ${d1} + 7 = วันที่ ${ans}`
          };
        }
      }

      const isDay = index % 2 === 0;
      const h = isDay ? pickRandom([6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]) : pickRandom([18, 19, 20, 21, 22, 23, 1, 2, 3, 4, 5]);
      const m = pickRandom([5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55]);
      const correct = formatThaiTime(h, m);

      const altPeriodH = isDay ? (h === 12 ? 1 : (h < 12 ? h + 12 : h - 12)) : (h >= 18 ? h - 12 : h + 12);
      const cands = [
        formatThaiTime(altPeriodH, m),
        formatThaiTime(h, m / 5),
        formatThaiTime(h, m === 55 ? 50 : m + 5),
        formatThaiTime(h, m === 5 ? 10 : m - 5),
        formatThaiTime(h === 23 ? 22 : h + 1, m)
      ];

      return {
        category: `⏰ การบอกเวลาช่วง 5 นาที (${isDay ? 'กลางวัน' : 'กลางคืน'})`,
        isDay,
        visualHTML: `<div class="time-badge ${isDay ? 'day' : 'night'}">${isDay ? '☀️ กลางวัน' : '🌙 กลางคืน'}</div>${buildAnalogClockSVG(h, m, 172, isDay)}`,
        prompt: `ขณะนี้เป็นช่วงเวลา${isDay ? 'กลางวัน ☀️' : 'กลางคืน 🌙'} นาฬิกาของนางฟ้าบอกเวลาใด?`,
        choices: makeUniqueChoices(correct, cands),
        correct,
        explain: `เข็มสั้นเลยเลข ${h % 12 || 12} (นับแบบ${isDay ? 'กลางวัน' : 'กลางคืน'}ได้ ${h} นาฬิกา) และเข็มยาวชี้เลข ${m / 5} คือ ${m} นาที`
      };
    }

    function genStage3Question(index) {
      const type = index % 4;

      if (type === 0) {
        const isDay = pickRandom([true, false]);
        const h = isDay ? randInt(7, 16) : randInt(18, 22);
        const m1 = pickRandom([0, 5, 10, 15, 20]);
        const dur = pickRandom([15, 20, 25, 30, 35]);
        const m2 = m1 + dur;
        const act = pickRandom(['ปรุงยาละอองดาว', 'ทำความสะอาดปราสาท', 'อ่านหนังสือเวทมนตร์', 'วาดรูปซอมบี้']);

        const correct = `${dur} นาที`;
        return {
          category: '⏱️ ระยะเวลาเป็นนาที',
          isDay,
          visualHTML: `
            <div class="time-badge ${isDay ? 'day' : 'night'}">${isDay ? '☀️ กลางวัน' : '🌙 กลางคืน'}</div>
            <div class="dual-clocks">
              <div class="clock-wrap">${buildAnalogClockSVG(h, m1, 128, isDay)}<span class="clock-caption">เริ่ม: ${formatThaiTime(h, m1)}</span></div>
              <div style="font-size:1.5rem; font-weight:800;">➡️</div>
              <div class="clock-wrap">${buildAnalogClockSVG(h, m2, 128, isDay)}<span class="clock-caption">เสร็จ: ${formatThaiTime(h, m2)}</span></div>
            </div>
          `,
          prompt: `นางฟ้าลิลลี่เริ่ม${act}เวลา ${formatThaiTime(h, m1)} และเสร็จเวลา ${formatThaiTime(h, m2)} ใช้เวลาทั้งหมดกี่นาที?`,
          choices: makeUniqueChoices(correct, [`${dur + 5} นาที`, `${dur - 5} นาที`, `${dur + 10} นาที`, `${m2} นาที`]),
          correct,
          explain: `เข็มยาวเดินจาก ${m1} นาที ไปถึง ${m2} นาที คิดเป็น ${m2} - ${m1} = ${dur} นาที`
        };
      }

      if (type === 1) {
        const dur = pickRandom([2, 3, 4, 5]);
        const crossMidnight = Math.random() < 0.4;
        let h1, h2, day1, day2, act;
        if (crossMidnight) {
          h1 = pickRandom([21, 22, 23]);
          h2 = (h1 + dur) - 24;
          if (h2 === 0) h2 = 24;
          day1 = false; day2 = false;
          act = 'นอนหลับพักผ่อน';
        } else {
          h1 = pickRandom([8, 9, 10, 13, 14]);
          h2 = h1 + dur;
          day1 = true; day2 = h2 < 18;
          act = 'ฝึกบินกับนางฟ้า';
        }
        const m = pickRandom([0, 30]);
        const correct = `${dur} ชั่วโมง`;
        return {
          category: '⏱️ ระยะเวลาเป็นชั่วโมง',
          isDay: day1,
          visualHTML: `
            <div class="dual-clocks">
              <div class="clock-wrap">${buildAnalogClockSVG(h1, m, 128, day1)}<span class="clock-caption">${day1 ? '☀️' : '🌙'} เริ่ม ${formatThaiTime(h1, m)}</span></div>
              <div style="font-size:1.5rem; font-weight:800;">➡️</div>
              <div class="clock-wrap">${buildAnalogClockSVG(h2, m, 128, day2)}<span class="clock-caption">${day2 ? '☀️' : '🌙'} เสร็จ ${formatThaiTime(h2, m)}</span></div>
            </div>
          `,
          prompt: `ซอมบี้น้อย${act}ตั้งแต่เวลา ${formatThaiTime(h1, m)} จนถึงเวลา ${formatThaiTime(h2, m)} ใช้เวลาทั้งหมดกี่ชั่วโมง?`,
          choices: makeUniqueChoices(correct, [`${dur + 1} ชั่วโมง`, `${dur - 1} ชั่วโมง`, `${dur + 2} ชั่วโมง`, `${dur * 10} นาที`]),
          correct,
          explain: `นับระยะเวลาเป็นชั่วโมง จาก ${formatThaiTime(h1, m)} ถึง ${formatThaiTime(h2, m)} คือ ${dur} ชั่วโมง`
        };
      }

      if (type === 2) {
        const inMinutes = Math.random() < 0.55;
        if (inMinutes) {
          const h = randInt(8, 16);
          const m1 = pickRandom([5, 10, 15, 20]);
          const dur = pickRandom([15, 20, 25, 30]);
          const m2 = m1 + dur;
          const correct = formatThaiTime(h, m2);
          return {
            category: '🧩 หาเวลาสิ้นสุดกิจกรรม',
            isDay: true,
            visualHTML: `<div class="time-badge day">☀️ เวลาเริ่มต้น</div>${buildAnalogClockSVG(h, m1, 162, true)}`,
            prompt: `นางฟ้าทิวลิปเริ่มอบเค้กสายรุ้งเวลา ${formatThaiTime(h, m1)} ใช้เวลาอบ ${dur} นาที เค้กจะอบเสร็จเวลาใด?`,
            choices: makeUniqueChoices(correct, [formatThaiTime(h, m2 + 5), formatThaiTime(h, m2 - 5), formatThaiTime(h + 1, m2), formatThaiTime(h, dur)]),
            correct,
            explain: `เริ่ม ${formatThaiTime(h, m1)} บวกเพิ่ม ${dur} นาที (${m1} + ${dur} = ${m2}) จึงเสร็จเวลา ${correct}`
          };
        } else {
          const h1 = randInt(13, 15);
          const dur = pickRandom([2, 3]);
          const h2 = h1 + dur;
          const m = pickRandom([0, 30]);
          const correct = formatThaiTime(h2, m);
          return {
            category: '🧩 หาเวลาสิ้นสุดกิจกรรม',
            isDay: true,
            visualHTML: `<div class="time-badge day">☀️ เวลาเริ่มต้น</div>${buildAnalogClockSVG(h1, m, 162, true)}`,
            prompt: `นางฟ้าและซอมบี้ออกเดินทางไปสวนดอกไม้เวลา ${formatThaiTime(h1, m)} ใช้เวลาเดินทาง ${dur} ชั่วโมง จะถึงสวนดอกไม้เวลาใด?`,
            choices: makeUniqueChoices(correct, [formatThaiTime(h2 + 1, m), formatThaiTime(h2 - 1, m), formatThaiTime(h2 - 12, m), formatThaiTime(h1, m + dur * 5)]),
            correct,
            explain: `เริ่ม ${formatThaiTime(h1, m)} บวกเพิ่ม ${dur} ชั่วโมง (${h1} + ${dur} = ${h2}) จึงถึงเวลา ${correct}`
          };
        }
      }

      const useHours = Math.random() < 0.45;
      if (useHours) {
        const dA = pickRandom([2, 3]);
        const dB = dA + pickRandom([1, 2]);
        const h1A = 8, h2A = h1A + dA;
        const h1B = 13, h2B = h1B + dB;
        const diff = dB - dA;
        const correct = `นางฟ้ามะลิ นานกว่า ${diff} ชั่วโมง`;
        return {
          category: '⚖️ เปรียบเทียบระยะเวลา',
          isDay: true,
          visualHTML: `
            <div style="font-size:3rem; margin-bottom:6px;">🧟‍♂️ ⚖️ 🧚‍♀️</div>
            <div style="font-size:0.9rem; font-weight:700; text-align:center; background:#fef9c3; padding:8px 12px; border-radius:12px; border:2px solid #251542;">
              ซอมบี้คิวท์: ${h1A}:00 ➡️ ${h2A}:00 น.<br>
              นางฟ้ามะลิ: ${h1B}:00 ➡️ ${h2B}:00 น.
            </div>
          `,
          prompt: `ซอมบี้คิวท์ซ้อมเต้นตั้งแต่ ${h1A} นาฬิกา ถึง ${h2A} นาฬิกา ส่วนนางฟ้ามะลิซ้อมร่ายรำตั้งแต่ ${h1B} นาฬิกา ถึง ${h2B} นาฬิกา ใครใช้เวลานานกว่ากัน และนานกว่ากี่ชั่วโมง?`,
          choices: makeUniqueChoices(correct, [`ซอมบี้คิวท์ นานกว่า ${diff} ชั่วโมง`, `นางฟ้ามะลิ นานกว่า ${diff + 1} ชั่วโมง`, `ใช้เวลาเท่ากัน`]),
          correct,
          explain: `ซอมบี้คิวท์ใช้เวลา ${dA} ชม. นางฟ้ามะลิใช้เวลา ${dB} ชม. ดังนั้น นางฟ้ามะลิ นานกว่า ${dB} - ${dA} = ${diff} ชั่วโมง`
        };
      } else {
        const mA = pickRandom([20, 25]);
        const diff = pickRandom([10, 15]);
        const mB = mA + diff;
        const correct = `พี่ซอมบี้ นานกว่า ${diff} นาที`;
        return {
          category: '⚖️ เปรียบเทียบระยะเวลา',
          isDay: false,
          visualHTML: `
            <div style="font-size:3rem; margin-bottom:6px;">🧚‍♀️ ⚖️ 🧟‍♂️</div>
            <div style="font-size:0.9rem; font-weight:700; text-align:center; background:#e0e7ff; padding:8px 12px; border-radius:12px; border:2px solid #251542;">
              นางฟ้าน้อย: 19:05 ➡️ 19:${5 + mA} น.<br>
              พี่ซอมบี้: 19:10 ➡️ 19:${10 + mB} น.
            </div>
          `,
          prompt: `นางฟ้าน้อยแปรงฟันตั้งแต่ 19 นาฬิกา 5 นาที ถึง 19 นาฬิกา ${5 + mA} นาที ส่วนพี่ซอมบี้แปรงฟันตั้งแต่ 19 นาฬิกา 10 นาที ถึง 19 นาฬิกา ${10 + mB} นาที ใครแปรงฟันนานกว่ากัน และนานกว่ากี่นาที?`,
          choices: makeUniqueChoices(correct, [`นางฟ้าน้อย นานกว่า ${diff} นาที`, `พี่ซอมบี้ นานกว่า ${diff + 5} นาที`, `ใช้เวลาเท่ากัน`]),
          correct,
          explain: `นางฟ้าน้อยใช้เวลา ${mA} นาที พี่ซอมบี้ใช้เวลา ${mB} นาที ต่างกัน ${mB} - ${mA} = ${diff} นาที`
        };
      }
    }

    /* ============================================================
       GAME STATE & FLOW
       ============================================================ */
    const TOTAL_QUESTIONS = 10;
    const MAX_HEARTS = 3;
    const ZOMBIE_TAUNTS = [
      'แบร่! นางฟ้า กี่โมงแล้ว?',
      'อยากกินเค้กสายรุ้งจัง!',
      'เวทมนตร์นาฬิกาทำอะไรฉันไม่ได้!',
      'เข็มสั้นชี้เลขไหนเอ่ย?',
      'ระวัง! ซอมบี้กำลังเดินไป!',
      'ว้าว นางฟ้าสาย MEP เก่งจัง!'
    ];

    let state = {
      stage: 1,
      questions: [],
      qIndex: 0,
      hearts: MAX_HEARTS,
      score: 0,
      combo: 0,
      bestCombo: 0,
      correctCount: 0,
      answered: false,
      zombiePos: 74,
      lastCardData: null
    };

    function loadProgressStars() {
      for (let s = 1; s <= 3; s++) {
        const stars = Number(localStorage.getItem(`zombieFairyTimeP2_stars_${s}`) || 0);
        const el = document.getElementById(`stars-${s}`);
        if (el) el.textContent = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);
      }
    }
    loadProgressStars();

    function showScreen(id) {
      document.querySelectorAll('.screen').forEach(sc => sc.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    function startStage(stageNum) {
      playClick();
      state.stage = stageNum;
      state.qIndex = 0;
      state.hearts = MAX_HEARTS;
      state.score = 0;
      state.combo = 0;
      state.bestCombo = 0;
      state.correctCount = 0;
      state.zombiePos = 74;
      state.questions = [];

      for (let i = 0; i < TOTAL_QUESTIONS; i++) {
        if (stageNum === 1) state.questions.push(genStage1Question(i));
        else if (stageNum === 2) state.questions.push(genStage2Question(i));
        else state.questions.push(genStage3Question(i));
      }

      const names = { 1: 'ด่าน 1 : ง่าย', 2: 'ด่าน 2 : ปานกลาง', 3: 'ด่าน 3 : ยาก' };
      document.getElementById('hudStageLabel').textContent = names[stageNum];
      document.getElementById('zombieSvgHolder').innerHTML = getZombieSVG(stageNum);

      showScreen('gameScreen');
      renderQuestion();
    }

    function updateHUD() {
      document.getElementById('hudProgress').textContent = `ข้อ ${state.qIndex + 1} / ${TOTAL_QUESTIONS}`;
      document.getElementById('hudHearts').textContent = '❤️'.repeat(Math.max(0, state.hearts)) + '🤍'.repeat(Math.max(0, MAX_HEARTS - state.hearts));
      document.getElementById('hudScore').textContent = state.score;

      const comboEl = document.getElementById('hudCombo');
      if (state.combo >= 2) {
        comboEl.textContent = `✨ คอมโบ x${state.combo}`;
        comboEl.classList.add('show');
      } else {
        comboEl.classList.remove('show');
      }
    }

    function renderQuestion() {
      state.answered = false;
      const q = state.questions[state.qIndex];
      updateHUD();

      const arena = document.getElementById('battleArena');
      const skyIcon = document.getElementById('arenaSkyIcon');
      const vBox = document.getElementById('visualBox');

      if (q.isDay) {
        arena.classList.remove('night-mode');
        skyIcon.textContent = '☀️';
        vBox.className = 'visual-box day-bg';
      } else {
        arena.classList.add('night-mode');
        skyIcon.textContent = '🌙';
        vBox.className = 'visual-box night-bg';
      }

      const zw = document.getElementById('zombieWalker');
      zw.classList.remove('zapped');
      zw.style.left = state.zombiePos + '%';
      document.getElementById('zombieBubble').textContent = pickRandom(ZOMBIE_TAUNTS);

      vBox.innerHTML = q.visualHTML;
      document.getElementById('qCategoryTag').textContent = q.category;
      document.getElementById('qPrompt').textContent = q.prompt;

      const grid = document.getElementById('choicesGrid');
      grid.innerHTML = '';
      const letters = ['ก', 'ข', 'ค', 'ง'];
      q.choices.forEach((choiceText, idx) => {
        const btn = document.createElement('button');
        btn.className = 'choice-btn';
        btn.innerHTML = `<span class="choice-letter">${letters[idx]}</span><span>${choiceText}</span>`;
        btn.onclick = () => selectAnswer(btn, choiceText, q);
        grid.appendChild(btn);
      });

      document.getElementById('feedbackBox').className = 'feedback-box';
    }

    function spawnFloatingText(text, leftPct) {
      const arena = document.getElementById('battleArena');
      const el = document.createElement('div');
      el.className = 'float-fx';
      el.textContent = text;
      el.style.left = leftPct + '%';
      el.style.bottom = '78px';
      arena.appendChild(el);
      setTimeout(() => el.remove(), 950);
    }

    function selectAnswer(btnEl, selected, q) {
      if (state.answered) return;
      state.answered = true;

      const allBtns = document.querySelectorAll('.choice-btn');
      allBtns.forEach(b => b.disabled = true);

      const isCorrect = selected === q.correct;
      const fbBox = document.getElementById('feedbackBox');
      const fbText = document.getElementById('feedbackText');
      const nextBtn = document.getElementById('nextBtn');

      if (isCorrect) {
        playCorrect();
        btnEl.classList.add('correct');
        state.combo++;
        if (state.combo > state.bestCombo) state.bestCombo = state.combo;
        state.correctCount++;
        const gained = 100 + (state.combo - 1) * 25;
        state.score += gained;

        document.getElementById('heroUnit').classList.add('attacking');
        const beam = document.getElementById('magicBeam');
        beam.classList.remove('fire');
        void beam.offsetWidth;
        beam.classList.add('fire');
        setTimeout(() => document.getElementById('heroUnit').classList.remove('attacking'), 300);

        document.getElementById('zombieWalker').classList.add('zapped');
        spawnFloatingText(`✨ +${gained}`, state.zombiePos);
        state.zombiePos = Math.min(76, state.zombiePos + 4);

        fbBox.className = 'feedback-box show ok';
        fbText.innerHTML = `✅ เก่งมาก! ${q.explain}`;
        nextBtn.textContent = state.qIndex + 1 >= TOTAL_QUESTIONS ? 'ดูสรุปผล 🏆' : 'ข้อต่อไป ➡️';
      } else {
        playWrong();
        btnEl.classList.add('wrong');
        allBtns.forEach(b => {
          if (b.querySelector('span:last-child').textContent === q.correct) b.classList.add('correct');
        });

        state.combo = 0;
        state.hearts--;
        state.zombiePos = Math.max(24, state.zombiePos - 18);
        document.getElementById('zombieWalker').style.left = state.zombiePos + '%';
        document.getElementById('zombieBubble').textContent = 'ฮ่าๆ เดินใกล้เข้าไปอีก!';
        spawnFloatingText('💔 อุ๊ย!', state.zombiePos);

        fbBox.className = 'feedback-box show err';
        fbText.innerHTML = `💡 คำตอบที่ถูกคือ <strong>"${q.correct}"</strong><br><span style="font-weight:600; font-size:0.9rem;">${q.explain}</span>`;
        nextBtn.textContent = state.hearts <= 0 ? 'ดูผลคะแนน 📊' : (state.qIndex + 1 >= TOTAL_QUESTIONS ? 'ดูสรุปผล 🏆' : 'เข้าใจแล้ว ไปต่อ 💪');
      }

      updateHUD();
    }

    function nextQuestion() {
      playClick();
      if (state.hearts <= 0 || state.qIndex + 1 >= TOTAL_QUESTIONS) finishStage();
      else {
        state.qIndex++;
        renderQuestion();
      }
    }

    function formatThaiDateNow() {
      const now = new Date();
      const monthsShort = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.'];
      const d = now.getDate();
      const m = monthsShort[now.getMonth()];
      const y = now.getFullYear() + 543;
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      return `${d} ${m} ${y} เวลา ${hh}:${mm} น.`;
    }

    function finishStage() {
      const accuracy = Math.round((state.correctCount / TOTAL_QUESTIONS) * 100);
      const passed = state.hearts > 0 && accuracy >= 50;
      let stars = 0;
      if (passed) {
        if (accuracy >= 90) stars = 3;
        else if (accuracy >= 70) stars = 2;
        else stars = 1;
      }

      if (passed) {
        playWin();
        const prev = Number(localStorage.getItem(`zombieFairyTimeP2_stars_${state.stage}`) || 0);
        if (stars > prev) localStorage.setItem(`zombieFairyTimeP2_stars_${state.stage}`, stars);
        loadProgressStars();
      } else {
        playLose();
      }

      const stageNames = {
        1: 'ด่าน 1 (ง่าย) : ปฏิทินและเวลาเป็นนาฬิกา',
        2: 'ด่าน 2 (ปานกลาง) : นาฬิกาและนาทีช่วง 5 นาที',
        3: 'ด่าน 3 (ยาก) : ระยะเวลาและโจทย์ปัญหา'
      };

      document.getElementById('resultTitle').textContent = accuracy >= 90
        ? 'สุดยอด! ได้รับการ์ดแลกแต้มกับคุณครู! 🎟️✨'
        : (passed ? 'เย้! นางฟ้าปกป้องปราสาทสำเร็จ! 🎉' : 'ซอมบี้บุกถึงปราสาทแล้ว! 😵');

      document.getElementById('resultSub').textContent = accuracy >= 90
        ? 'เก่งมาก! ทำคะแนนได้ 90% ขึ้นไป นำการ์ดด้านล่างไปแลกแต้มกับคุณครูได้เลย!'
        : (passed ? 'เก่งมาก! ลองเล่นอีกครั้งเพื่อทำคะแนนให้ถึง 90% รับการ์ดแลกแต้มนะจ๊ะ' : 'ไม่เป็นไรนะจ๊ะ ลองฝึกอ่านเวลากับนางฟ้าใน Time Lab แล้วมาสู้ใหม่!');

      document.getElementById('resultStars').textContent = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);
      document.getElementById('resAccuracy').textContent = `${accuracy}%`;
      document.getElementById('resScore').textContent = state.score;
      document.getElementById('resCorrect').textContent = `${state.correctCount} / ${TOTAL_QUESTIONS}`;
      document.getElementById('resBestCombo').textContent = `x${state.bestCombo}`;

      document.getElementById('resultMascot').innerHTML = accuracy >= 90
        ? `<div style="font-size:3.2rem;">🎟️🧚‍♀️🏆✨</div>`
        : (passed ? `<div style="font-size:3.2rem;">🏆🧚‍♀️✨⏰</div>` : `<div style="font-size:3.2rem;">🧟‍♂️💨🧚‍♀️</div>`);

      // VIP Reward Card Logic (>= 90% ONLY)
      const vipSec = document.getElementById('vipRewardSection');
      const lockedBox = document.getElementById('vipLockedBox');

      if (accuracy >= 90) {
        vipSec.style.display = 'block';
        lockedBox.style.display = 'none';

        const bonusPoints = state.stage; // ด่าน 1 = +1 แต้ม, ด่าน 2 = +2 แต้ม, ด่าน 3 = +3 แต้ม
        const dateStr = formatThaiDateNow();
        const code = `MEP-D${state.stage}-${randInt(1000, 9999)}`;

        state.lastCardData = {
          stageLabel: stageNames[state.stage],
          accuracy,
          correctCount: state.correctCount,
          bonusPoints,
          dateStr,
          code
        };

        document.getElementById('vipAccBadge').textContent = `🏆 ${accuracy}% VIP`;
        document.getElementById('vipStudentName').textContent = studentName.trim() ? studentName.trim() : 'นักเรียนคนเก่ง ป.2';
        document.getElementById('vipStageName').textContent = stageNames[state.stage];
        document.getElementById('vipScoreLine').textContent = `${state.correctCount} / ${TOTAL_QUESTIONS} ข้อ (${accuracy}%)`;
        document.getElementById('vipPointValue').textContent = `🎁 แลก +${bonusPoints} แต้มคะแนนกับคุณครู`;
        document.getElementById('vipDateTime').textContent = dateStr;
        document.getElementById('vipCode').textContent = code;
      } else {
        vipSec.style.display = 'none';
        lockedBox.style.display = 'block';
        document.getElementById('vipLockedMsg').textContent =
          `ครั้งนี้หนูได้ ${accuracy}% (${state.correctCount}/${TOTAL_QUESTIONS} ข้อ) — ต้องได้ 90% ขึ้นไป (อย่างน้อย 9/10 ข้อ) จึงจะปลดล็อกการ์ดแลกแต้มกับคุณครูนะจ๊ะ สู้ๆ!`;
      }

      document.getElementById('nextStageBtn').style.display = (state.stage < 3) ? 'inline-flex' : 'none';
      showScreen('resultScreen');
    }

    /* ============================================================
       EXPORT VIP REWARD CARD AS PNG IMAGE
       ============================================================ */
    function drawRoundedRect(ctx, x, y, w, h, r) {
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.lineTo(x + w - r, y);
      ctx.quadraticCurveTo(x + w, y, x + w, y + r);
      ctx.lineTo(x + w, y + h - r);
      ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
      ctx.lineTo(x + r, y + h);
      ctx.quadraticCurveTo(x, y + h, x, y + h - r);
      ctx.lineTo(x, y + r);
      ctx.quadraticCurveTo(x, y, x + r, y);
      ctx.closePath();
    }

    function downloadRewardCardPNG() {
      if (!state.lastCardData) return;
      playClick();

      const canvas = document.getElementById('rewardCanvas');
      const ctx = canvas.getContext('2d');
      const W = canvas.width;
      const H = canvas.height;
      const data = state.lastCardData;
      const sName = studentName.trim() ? studentName.trim() : 'นักเรียนคนเก่ง ป.2';

      ctx.clearRect(0, 0, W, H);

      // Outer gradient card
      const grad = ctx.createLinearGradient(0, 0, W, H);
      grad.addColorStop(0, '#fef08a');
      grad.addColorStop(0.5, '#fbcfe8');
      grad.addColorStop(1, '#bae6fd');
      drawRoundedRect(ctx, 14, 14, W - 28, H - 28, 36);
      ctx.fillStyle = grad;
      ctx.fill();
      ctx.lineWidth = 8;
      ctx.strokeStyle = '#251542';
      ctx.stroke();

      // Inner white ticket
      drawRoundedRect(ctx, 40, 40, W - 80, H - 80, 26);
      ctx.fillStyle = 'rgba(255, 255, 255, 0.94)';
      ctx.fill();
      ctx.save();
      ctx.setLineDash([12, 8]);
      ctx.lineWidth = 4;
      ctx.strokeStyle = '#9333ea';
      ctx.stroke();
      ctx.restore();

      // Header Title
      ctx.fillStyle = '#701a75';
      ctx.font = 'bold 34px Mali, Kanit, sans-serif';
      ctx.fillText('🎟️ การ์ดแลกแต้มคะแนนกับคุณครู (VIP)', 72, 102);

      // VIP Accuracy Pill
      drawRoundedRect(ctx, W - 245, 62, 175, 48, 24);
      ctx.fillStyle = '#f59e0b';
      ctx.fill();
      ctx.lineWidth = 3.5;
      ctx.strokeStyle = '#251542';
      ctx.stroke();
      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 24px Mali, Kanit, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(`🏆 ${data.accuracy}% VIP`, W - 157, 94);
      ctx.textAlign = 'left';

      // Divider
      ctx.beginPath();
      ctx.moveTo(72, 128);
      ctx.lineTo(W - 72, 128);
      ctx.lineWidth = 3;
      ctx.strokeStyle = '#e9d5ff';
      ctx.stroke();

      // Cute Fairy Emoji Badge Circle
      ctx.beginPath();
      ctx.arc(145, 255, 65, 0, Math.PI * 2);
      ctx.fillStyle = '#fdf2f8';
      ctx.fill();
      ctx.lineWidth = 4;
      ctx.strokeStyle = '#ec4899';
      ctx.stroke();
      ctx.font = '68px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('🧚‍♀️', 145, 278);
      ctx.textAlign = 'left';

      // Student & Mission Details
      ctx.fillStyle = '#1e1b4b';
      ctx.font = 'bold 26px Mali, Kanit, sans-serif';
      ctx.fillText(`👧🏻 ชื่อนักเรียน : ${sName}`, 240, 185);
      ctx.font = '600 23px Mali, Kanit, sans-serif';
      ctx.fillText(`🎯 ภารกิจ : ${data.stageLabel}`, 240, 232);
      ctx.fillText(`📊 คะแนน : ${data.correctCount} / ${TOTAL_QUESTIONS} ข้อ (${data.accuracy}%)`, 240, 278);

      // Reward Points Pill
      drawRoundedRect(ctx, 240, 305, 450, 52, 16);
      ctx.fillStyle = '#a3e635';
      ctx.fill();
      ctx.lineWidth = 3.5;
      ctx.strokeStyle = '#251542';
      ctx.stroke();
      ctx.fillStyle = '#1a2e05';
      ctx.font = 'bold 25px Mali, Kanit, sans-serif';
      ctx.fillText(`🎁 แลก +${data.bonusPoints} แต้มคะแนนกับคุณครู`, 262, 340);

      // Footer
      ctx.beginPath();
      ctx.moveTo(72, 392);
      ctx.lineTo(W - 72, 392);
      ctx.lineWidth = 2.5;
      ctx.strokeStyle = '#cbd5e1';
      ctx.stroke();

      ctx.fillStyle = '#475569';
      ctx.font = 'bold 20px Mali, Kanit, sans-serif';
      ctx.fillText(`📅 ${data.dateStr}`, 72, 430);
      ctx.textAlign = 'right';
      ctx.fillText(`🔐 รหัสการ์ด: ${data.code}`, W - 72, 430);

      ctx.textAlign = 'center';
      ctx.fillStyle = '#be185d';
      ctx.font = 'bold 21px Mali, Kanit, sans-serif';
      ctx.fillText('👩‍🏫 รับรองโดย : นางวิรัลพัชษ์ สว่างเดือน (ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP)', W / 2, 472);
      ctx.textAlign = 'left';

      // Trigger PNG download
      const link = document.createElement('a');
      link.download = `การ์ดแลกแต้ม_ป2_${data.code}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
    }

    function replayStage() { startStage(state.stage); }
    function goNextStage() { if (state.stage < 3) startStage(state.stage + 1); }
    function exitToMenu() {
      playClick();
      loadProgressStars();
      showScreen('homeScreen');
    }

    /* ============================================================
       TIME LAB (Interactive Teaching Clock Modal)
       ============================================================ */
    let labHour = 9;
    let labMin = 15;

    function openLab() {
      playClick();
      renderLabClock();
      document.getElementById('labModal').classList.add('open');
    }
    function closeLab() {
      playClick();
      document.getElementById('labModal').classList.remove('open');
    }

    function labAddMinutes(delta) {
      playClick();
      let total = labHour * 60 + labMin + delta;
      while (total < 0) total += 24 * 60;
      total = total % (24 * 60);
      labHour = Math.floor(total / 60);
      labMin = total % 60;
      renderLabClock();
    }

    function labToggleDay() {
      playClick();
      labHour = (labHour + 12) % 24;
      renderLabClock();
    }

    function renderLabClock() {
      const displayHour = (labHour === 0 && labMin === 0) ? 24 : labHour;
      const isDay = isDayHour(labHour);

      document.getElementById('labClockHolder').innerHTML = buildAnalogClockSVG(labHour, labMin, 195, isDay);
      document.getElementById('labPeriodTag').innerHTML = isDay
        ? '☀️ เวลากลางวัน (ตั้งแต่ 6 นาฬิกา ถึงก่อน 18 นาฬิกา)'
        : '🌙 เวลากลางคืน (ตั้งแต่ 18 นาฬิกา ถึงก่อน 6 นาฬิกา)';
      document.getElementById('labPeriodTag').style.color = isDay ? '#b45309' : '#312e81';
      document.getElementById('labThaiText').textContent = formatThaiTime(displayHour, labMin);
    }
  </script>
</body>
</html>
