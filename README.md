<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mistakes Were Made | 7 Days to Die Server</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Teko:wght@500;600;700&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --purple: #a855f7;
      --purple-light: #c084fc;
      --purple-dark: #3b0764;
      --silver: #e7e7e7;
      --bg: #030004;
      --panel: rgba(0, 0, 0, 0.78);
      --border: rgba(168, 85, 247, 0.38);
      --text: #e5e5e5;
      --muted: #a1a1aa;
      --green: #49ff6a;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: #000;
      color: var(--text);
      font-family: 'Rajdhani', sans-serif;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .title {
      font-family: 'Teko', Impact, sans-serif;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      font-weight: 600;
    }

    .hero-title,
    .logo,
    .logo-footer {
      font-family: 'Bebas Neue', Impact, sans-serif;
      letter-spacing: 0.06em;
      font-weight: 400;
    }

    .nav-links,
    .btn,
    .panel h2,
    .button-link,
    .section-title,
    .hero-card h3,
    .stat h3,
    .join-content h2,
    .join-content p {
      font-family: 'Teko', sans-serif;
      font-weight: 600;
      letter-spacing: 0.04em;
    }

    body,
    .panel p,
    .panel li,
    .command-row,
    .staff-row,
    .hero-card p {
      font-family: 'Rajdhani', sans-serif;
    }

    .page {
      background:
        radial-gradient(circle at top, rgba(168, 85, 247, 0.18), transparent 38%),
        linear-gradient(#030004, #000);
      min-height: 100vh;
    }

    .nav {
      position: fixed;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      z-index: 100;
      width: 100%;
      max-width: 1500px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 24px;
      background: rgba(0, 0, 0, 0.9);
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(12px);
    }

    .logo {
      font-family: 'Teko', Impact, sans-serif;
      font-size: 46px;
      letter-spacing: 0.08em;
      color: var(--purple);
    }

    .nav-links {
      display: flex;
      gap: 28px;
      font-size: 14px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    .nav-links a:hover {
      color: var(--purple-light);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 13px 24px;
      border: 1px solid rgba(192, 132, 252, 0.65);
      background: rgba(126, 34, 206, 0.68);
      color: white;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      border-radius: 4px;
      cursor: pointer;
      transition: 0.2s ease;
      font-family: 'Rajdhani', sans-serif;
      font-size: 16px;
    }

    .btn:hover {
      background: rgba(147, 51, 234, 0.9);
      box-shadow: 0 0 22px rgba(168, 85, 247, 0.45);
    }

    .hero {
      position: relative;
      min-height: 900px;
      padding: 115px 20px 30px;
      text-align: center;
      overflow: hidden;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url('https://i.imgur.com/5x8w0HI.jpg');
      background-size: cover;
      background-position: center top;
      opacity: 0.95;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: 0;
      background:
        linear-gradient(to bottom, rgba(0,0,0,0.06), rgba(0,0,0,0.18) 38%, #030004 72%, #000 100%),
        linear-gradient(90deg, rgba(168,85,247,0.08) 1px, transparent 1px),
        linear-gradient(rgba(168,85,247,0.08) 1px, transparent 1px);
      background-size: auto, 42px 42px, 42px 42px;
    }

    .hero-content {
      position: relative;
      z-index: 2;
      max-width: 1500px;
      margin: 0 auto;
    }

    .hero-title {
      line-height: 0.85;
      margin-top: 40px;
    }

    .hero-title .mistakes {
      display: block;
      color: #e7e7e7;
      font-size: clamp(78px, 12vw, 155px);
      text-shadow: 0 2px 0 #000, 0 0 4px rgba(0,0,0,0.9);
      -webkit-text-stroke: 1px rgba(20,20,20,0.75);
    }

    .hero-title .were-made {
      display: block;
      color: #c084fc;
      font-size: clamp(72px, 11vw, 142px);
      text-shadow: 0 2px 0 #000, 0 0 6px rgba(168,85,247,0.18);
      -webkit-text-stroke: 1px rgba(22,0,33,0.65);
    }

    .quote {
      margin-top: 20px;
      font-family: 'Teko', Impact, sans-serif;
      font-size: clamp(28px, 3vw, 44px);
      text-transform: uppercase;
      color: #f4f4f5;
    }

    .subline {
      margin-top: 16px;
      font-size: 18px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.28em;
      color: #d4d4d8;
    }

    .subline span {
      color: var(--purple);
      margin: 0 10px;
    }

    .hero-actions {
      max-width: 1000px;
      margin: 34px auto 0;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .hero-card {
      border: 1px solid rgba(168, 85, 247, 0.62);
      background: rgba(0,0,0,0.74);
      padding: 18px;
      transition: 0.2s ease;
    }

    .hero-card:hover {
      background: rgba(59, 7, 100, 0.42);
      box-shadow: 0 0 22px rgba(168, 85, 247, 0.35);
    }

    .hero-card .icon {
      font-size: 36px;
      margin-bottom: 8px;
      color: var(--purple-light);
    }

    .hero-card h3 {
      color: var(--purple-light);
      font-size: 28px;
    }

    .hero-card p {
      color: #d4d4d8;
      font-weight: 600;
    }

    .stats {
      position: relative;
      z-index: 2;
      max-width: 1500px;
      margin: 30px auto 0;
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      border: 1px solid rgba(168, 85, 247, 0.32);
      background: rgba(0, 0, 0, 0.82);
    }

    .stat {
      padding: 18px 16px;
      border-right: 1px solid rgba(168, 85, 247, 0.24);
      text-align: left;
    }

    .stat:last-child {
      border-right: 0;
    }

    .stat .stat-icon {
      font-size: 30px;
      color: var(--purple);
      margin-bottom: 8px;
    }

    .stat h3 {
      font-size: 28px;
      color: white;
    }

    .stat p {
      font-size: 12px;
      color: var(--muted);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    .section {
      padding: 24px 20px;
      background: #000;
    }

    .container {
      width: 100%;
      max-width: 1500px;
      margin: 0 auto;
    }

    .top-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 16px;
    }

    .panel {
      border: 1px solid rgba(168, 85, 247, 0.36);
      background: rgba(0,0,0,0.78);
      border-radius: 5px;
      padding: 16px;
      box-shadow: 0 0 24px rgba(147, 51, 234, 0.16);
    }

    .panel h2 {
      font-size: 36px;
      color: #fff;
      margin-bottom: 12px;
    }

    .image-box {
      position: relative;
      height: 180px;
      border: 1px solid rgba(168, 85, 247, 0.25);
      border-radius: 4px;
      overflow: hidden;
      margin-bottom: 16px;
      background: #000;
    }

    .image-box::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url('https://i.imgur.com/5x8w0HI.jpg');
      background-size: cover;
      background-position: center;
      opacity: 0.45;
    }

    .image-box::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, #000, rgba(0,0,0,0.4), transparent);
    }

    .image-box-content {
      position: relative;
      z-index: 2;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      padding: 16px;
      text-align: center;
    }

    .image-box-content .emoji {
      font-size: 36px;
      color: var(--purple-light);
      margin-bottom: 8px;
    }

    .image-box-content h3 {
      font-size: 30px;
      color: white;
    }

    .panel p,
    .panel li {
      color: #d4d4d8;
      font-size: 14px;
      line-height: 1.55;
    }

    .purple-text {
      color: var(--purple-light) !important;
    }

    .list {
      list-style: none;
      display: grid;
      gap: 8px;
    }

    .list li::before {
      content: "✦";
      color: var(--purple);
      margin-right: 8px;
    }

    .button-link {
      display: block;
      margin-top: 18px;
      border: 1px solid rgba(168, 85, 247, 0.55);
      padding: 10px 14px;
      text-align: center;
      color: var(--purple-light);
      text-transform: uppercase;
      font-weight: 700;
      border-radius: 4px;
      transition: 0.2s ease;
    }

    .button-link:hover {
      background: rgba(59, 7, 100, 0.4);
    }

    .command-row {
      display: grid;
      grid-template-columns: 70px 1fr;
      gap: 8px;
      margin-bottom: 8px;
      font-size: 14px;
    }

    .command-row b {
      color: var(--purple-light);
      font-family: monospace;
    }

    .staff-row {
      display: flex;
      gap: 10px;
      align-items: flex-start;
      margin-bottom: 12px;
    }

    .staff-icon {
      color: var(--purple);
      font-size: 19px;
    }

    .staff-row b {
      color: var(--purple-light);
      text-transform: uppercase;
    }

    .staff-row small {
      display: block;
      color: #71717a;
      text-transform: uppercase;
      font-size: 11px;
      font-weight: 700;
    }

    .middle-grid {
      display: grid;
      grid-template-columns: 280px 1fr 280px;
      gap: 16px;
    }

    .status-box {
      text-align: center;
    }

    .online {
      color: var(--green) !important;
      font-weight: 700;
      font-size: 18px !important;
    }

    .status-divider {
      border-top: 1px solid rgba(168, 85, 247, 0.22);
      border-bottom: 1px solid rgba(168, 85, 247, 0.22);
      margin: 18px 0;
      padding: 18px 0;
    }

    .status-number {
      color: var(--green) !important;
      font-size: 42px !important;
      font-family: 'Teko', Impact, sans-serif;
    }

    .awaits-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 12px;
    }

    .await-card {
      position: relative;
      height: 210px;
      border: 1px solid rgba(168, 85, 247, 0.32);
      border-radius: 4px;
      overflow: hidden;
      background: #000;
    }

    .await-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url('https://i.imgur.com/5x8w0HI.jpg');
      background-size: cover;
      background-position: center;
      opacity: 0.42;
    }

    .await-card::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, #000, rgba(0,0,0,0.38), transparent);
    }

    .await-content {
      position: relative;
      z-index: 2;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      text-align: center;
      padding: 14px;
    }

    .await-content .emoji {
      color: var(--purple-light);
      font-size: 30px;
      margin-bottom: 10px;
    }

    .await-content p {
      color: #e5e5e5;
      font-size: 12px;
      font-weight: 700;
      text-transform: uppercase;
    }

    .rules-grid,
    .commands-grid,
    .admins-grid,
    .perks-grid {
      display: grid;
      gap: 16px;
    }

    .rules-grid {
      grid-template-columns: repeat(4, 1fr);
    }

    .commands-grid {
      grid-template-columns: repeat(4, 1fr);
    }

    .admins-grid {
      grid-template-columns: repeat(5, 1fr);
    }

    .perks-grid {
      grid-template-columns: repeat(5, 1fr);
    }

    .section-title {
      text-align: center;
      font-size: 70px;
      color: white;
      margin-bottom: 30px;
    }

    .join-section {
      position: relative;
      padding: 90px 20px;
      text-align: center;
      overflow: hidden;
      background: #000;
    }

    .join-section::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url('https://i.imgur.com/5x8w0HI.jpg');
      background-size: cover;
      background-position: center;
      opacity: 0.38;
    }

    .join-section::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to bottom, rgba(0,0,0,0.62), rgba(0,0,0,0.75), #000);
    }

    .join-content {
      position: relative;
      z-index: 2;
      max-width: 1000px;
      margin: 0 auto;
    }

    .join-content h2 {
      font-size: clamp(56px, 8vw, 100px);
      color: white;
    }

    .join-content p {
      font-size: 38px;
      color: var(--purple-light);
    }

    .join-actions {
      margin-top: 30px;
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    footer {
      border-top: 1px solid rgba(168, 85, 247, 0.25);
      padding: 30px 20px;
      text-align: center;
      color: #71717a;
      background: #000;
    }

    footer .logo-footer {
      color: var(--purple);
      font-size: 56px;
      margin-bottom: 8px;
    }

    @media (max-width: 1100px) {
      .nav-links { display: none; }
      .top-grid { grid-template-columns: repeat(2, 1fr); }
      .middle-grid { grid-template-columns: 1fr; }
      .awaits-grid { grid-template-columns: repeat(3, 1fr); }
      .stats { grid-template-columns: repeat(2, 1fr); }
      .stat { border-bottom: 1px solid rgba(168,85,247,0.24); }
      .rules-grid, .commands-grid, .admins-grid, .perks-grid { grid-template-columns: repeat(2, 1fr); }
    }

    @media (max-width: 700px) {
      .hero { padding-top: 90px; min-height: auto; }
      .nav { padding: 12px 16px; }
      .logo { font-size: 34px; }
      .hero-actions { grid-template-columns: 1fr; }
      .top-grid, .rules-grid, .commands-grid, .admins-grid, .perks-grid, .awaits-grid { grid-template-columns: 1fr; }
      .subline { font-size: 14px; letter-spacing: 0.12em; }
      .section-title { font-size: 54px; }
      .join-content p { font-size: 28px; }
    }
  </style>
</head>
<body>
  <div class="page">
    <nav class="nav">
      <a href="#home" class="logo">MWM</a>
      <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about-us">About Us</a>
        <a href="#rules">Rules</a>
        <a href="#commands">Commands</a>
        <a href="#admins">Admins</a>
        <a href="#faq">FAQ</a>
        <a href="#join">Join</a>
      </div>
      <a href="https://discord.gg/RStbDUDn3J" target="_blank" class="btn">💬 Join Discord</a>
    </nav>

    <header id="home" class="hero">
      <div class="hero-content">
        <h1 class="title hero-title">
          <span class="mistakes">Mistakes</span>
          <span class="were-made">Were Made</span>
        </h1>
        <p class="quote">Built On Bad Decisions. Forged By Survivors.</p>
        <p class="subline">Project Z <span>◆</span> Custom POIs <span>◆</span> Mega Cities <span>◆</span> Insane Mode</p>

        <div class="hero-actions">
          <a href="https://discord.gg/RStbDUDn3J" target="_blank" class="hero-card">
            <div class="icon">💬</div>
            <h3 class="title">Join Discord</h3>
            <p>RStbDUDn3J</p>
          </a>
          <button onclick="copyServerIp()" class="hero-card">
            <div class="icon">📦</div>
            <h3 class="title" id="copyText">Copy Server IP</h3>
            <p>Mistakes.joinpls.gg:1050</p>
          </button>
          <a href="http://Mistakes.joinpls.gg:1051/app" target="_blank" class="hero-card">
            <div class="icon">🗺️</div>
            <h3 class="title">View Live Map</h3>
            <p>Explore The World</p>
          </a>
        </div>

        <div class="stats">
          <div class="stat"><div class="stat-icon">👥</div><h3 class="title">20</h3><p>Player Server</p></div>
          <div class="stat"><div class="stat-icon">⚒️</div><h3 class="title">Project Z</h3><p>Overhaul</p></div>
          <div class="stat"><div class="stat-icon">💀</div><h3 class="title">Insane</h3><p>Difficulty</p></div>
          <div class="stat"><div class="stat-icon">⬆️</div><h3 class="title">80%</h3><p>XP</p></div>
          <div class="stat"><div class="stat-icon">📦</div><h3 class="title">100%</h3><p>Loot</p></div>
          <div class="stat"><div class="stat-icon">📅</div><h3 class="title">Day 700-750</h3><p>Wipes</p></div>
          <div class="stat"><div class="stat-icon">👥</div><h3 class="title">Friends First</h3><p>Staying Optional</p></div>
        </div>
      </div>
    </header>

    <section id="about-us" class="section">
      <div class="container top-grid">
        <div class="panel">
          <h2 class="title">About Us</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">👥</div><h3 class="title">Survivors</h3></div></div>
          <p>Mistakes Were Made is a hardcore PVE Project Z server where danger is real, resources are scarce, and every decision could be your last.</p>
          <p style="margin-top: 12px;">We are not here to hold your hand. We are here to build a community of survivors who embrace the chaos, learn from their mistakes, and keep pushing forward.</p>
          <p class="title purple-text" style="margin-top: 18px; font-size: 24px;">Survive. Build. Regret.</p>
        </div>

        <div class="panel">
          <h2 class="title">The World</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">🏙️</div><h3 class="title">Mega Cities</h3></div></div>
          <ul class="list">
            <li>Custom Mega Cities</li>
            <li>Player Market</li>
            <li>Mining Hub</li>
            <li>Community Horde Base</li>
            <li>Custom POIs</li>
            <li>Dynamic Events</li>
          </ul>
          <a href="http://Mistakes.joinpls.gg:1051/app" target="_blank" class="button-link">Explore The World</a>
        </div>

        <div class="panel">
          <h2 class="title">Survivor Code</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">📜</div><h3 class="title">No Rules. Just Consequences.</h3></div></div>
          <ul class="list">
            <li>No hacking / exploits</li>
            <li>No toxicity / harassment</li>
            <li>No base hopping / raiding</li>
            <li>No griefing / trolling</li>
            <li>No begging / spamming</li>
            <li>English in chat</li>
            <li>Follow staff instructions</li>
          </ul>
          <a href="#rules" class="button-link">View All Rules</a>
        </div>

        <div class="panel">
          <h2 class="title">Survival Tools</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">💻</div><h3 class="title">Commands</h3></div></div>
          <div class="command-row"><b>/help</b><span>Show all commands</span></div>
          <div class="command-row"><b>/rules</b><span>View server rules</span></div>
          <div class="command-row"><b>/kit</b><span>View available kits</span></div>
          <div class="command-row"><b>/home</b><span>Set or go to home</span></div>
          <div class="command-row"><b>/trade</b><span>Request a trade</span></div>
          <div class="command-row"><b>/bal</b><span>Check your balance</span></div>
          <div class="command-row"><b>/shop</b><span>Open the server shop</span></div>
          <div class="command-row"><b>/events</b><span>View upcoming events</span></div>
          <a href="#commands" class="button-link">View All Commands</a>
        </div>

        <div class="panel">
          <h2 class="title">The Chaos Crew</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">👑</div><h3 class="title">MWM Staff</h3></div></div>
          <div class="staff-row"><span class="staff-icon">👑</span><div><b>Millie</b><small>Owner | Mistakes Supreme</small></div></div>
          <div class="staff-row"><span class="staff-icon">👑</span><div><b>TheKracKn</b><small>Chief of Chaos | Lead Admin</small></div></div>
          <div class="staff-row"><span class="staff-icon">🛡️</span><div><b>Talon</b><small>Chaos Admin</small></div></div>
          <div class="staff-row"><span class="staff-icon">🛡️</span><div><b>Island</b><small>Chaos Admin</small></div></div>
          <div class="staff-row"><span class="staff-icon">🛡️</span><div><b>Graven</b><small>Chaos Admin</small></div></div>
          <a href="#admins" class="button-link">Meet The Team</a>
        </div>

        <div class="panel">
          <h2 class="title">Donor Perks</h2>
          <div class="image-box"><div class="image-box-content"><div class="emoji">🎁</div><h3 class="title">MWM</h3></div></div>
          <p>Support the server and unlock exclusive perks that enhance your experience and help keep the chaos alive.</p>
          <ul class="list" style="margin-top: 14px;">
            <li>Exclusive In-Game Perks</li>
            <li>Quality of Life Boosts</li>
            <li>Special Commands</li>
            <li>Priority Support</li>
            <li>And Much More</li>
          </ul>
          <p style="margin-top: 14px;">Full donor details are available in Discord.</p>
          <a href="https://discord.gg/RStbDUDn3J" target="_blank" class="button-link">View Donor Perks</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container middle-grid">
        <div class="panel status-box">
          <h2 class="title">Server Status</h2>
          <p class="online">● ONLINE</p>
          <p>Mistakes.joinpls.gg:1050</p>
          <div class="status-divider">
            <p class="purple-text">Players Online</p>
            <p class="status-number">20 Slots</p>
          </div>
          <p class="purple-text">Server Uptime</p>
          <p class="status-number">Stable</p>
          <a href="http://Mistakes.joinpls.gg:1051/app" target="_blank" class="button-link">View Live Map</a>
        </div>

        <div class="panel">
          <h2 class="title" style="text-align:center; font-size: 46px;">What Awaits You</h2>
          <div class="awaits-grid">
            <div class="await-card"><div class="await-content"><div class="emoji">🏠</div><p>Lobby</p></div></div>
            <div class="await-card"><div class="await-content"><div class="emoji">⛏️</div><p>Mining Hub</p></div></div>
            <div class="await-card"><div class="await-content"><div class="emoji">🔥</div><p>Horde Base</p></div></div>
            <div class="await-card"><div class="await-content"><div class="emoji">🏙️</div><p>Mega City</p></div></div>
            <div class="await-card"><div class="await-content"><div class="emoji">🗺️</div><p>Custom POI</p></div></div>
            <div class="await-card"><div class="await-content"><div class="emoji">☣️</div><p>Project Z Bosses</p></div></div>
          </div>
        </div>

        <div class="panel">
          <h2 class="title">Discord</h2>
          <div style="border: 1px solid rgba(168,85,247,.25); background: rgba(59,7,100,.15); padding: 16px; border-radius: 4px;">
            <div style="font-size: 36px; color: var(--purple); margin-bottom: 10px;">💬</div>
            <p style="font-weight: 700; text-transform: uppercase; color: #e5e5e5;">Join the community</p>
            <p style="margin-top: 8px; color: var(--muted);">Get updates, tickets, rules, event info, donor perk details, and server announcements.</p>
            <p class="purple-text" style="margin-top: 14px; font-weight: 700;">discord.gg/RStbDUDn3J</p>
          </div>
          <a href="https://discord.gg/RStbDUDn3J" target="_blank" class="button-link">Join Discord</a>
        </div>
      </div>
    </section>

    <section id="rules" class="section">
      <div class="container">
        <h2 class="title section-title">Server Rules</h2>
        <div class="rules-grid">
          <div class="panel"><p class="purple-text">01</p><h2 class="title">No Hacking / Exploits</h2><p>Keep the server fair, stable, and fun for everyone.</p></div>
          <div class="panel"><p class="purple-text">02</p><h2 class="title">No Toxicity / Harassment</h2><p>Good vibes only. Respect the community.</p></div>
          <div class="panel"><p class="purple-text">03</p><h2 class="title">No Base Hopping / Raiding</h2><p>Respect players, bases, storage, and land claims.</p></div>
          <div class="panel"><p class="purple-text">04</p><h2 class="title">No Griefing / Trolling</h2><p>Do not ruin other people’s gameplay.</p></div>
          <div class="panel"><p class="purple-text">05</p><h2 class="title">No Begging / Spamming</h2><p>Earn it. Grind it. Survive it.</p></div>
          <div class="panel"><p class="purple-text">06</p><h2 class="title">English In Chat</h2><p>So everyone can understand server communication.</p></div>
          <div class="panel"><p class="purple-text">07</p><h2 class="title">Follow Staff Instructions</h2><p>Staff keeps the chaos from becoming a dumpster fire.</p></div>
          <div class="panel"><p class="purple-text">08</p><h2 class="title">Consequences</h2><p>Break rules, face consequences.</p></div>
        </div>
      </div>
    </section>

    <section id="commands" class="section">
      <div class="container">
        <h2 class="title section-title">Useful Commands</h2>
        <div class="commands-grid">
          <div class="panel"><h2 class="title purple-text">/starterkit</h2><p>Claim your starter kit.</p></div>
          <div class="panel"><h2 class="title purple-text">/tplist</h2><p>View public teleports.</p></div>
          <div class="panel"><h2 class="title purple-text">/tp lobby</h2><p>Teleport to the main lobby.</p></div>
          <div class="panel"><h2 class="title purple-text">/hub</h2><p>Teleport to the mining hub.</p></div>
          <div class="panel"><h2 class="title purple-text">/tp horde</h2><p>Teleport to the community horde base.</p></div>
          <div class="panel"><h2 class="title purple-text">/home</h2><p>Return to your bedroll.</p></div>
          <div class="panel"><h2 class="title purple-text">/died</h2><p>Corpse recovery.</p></div>
          <div class="panel"><h2 class="title purple-text">/bjplay</h2><p>Play blackjack with Bad Decision Bucks.</p></div>
        </div>
      </div>
    </section>

    <section id="admins" class="section">
      <div class="container">
        <h2 class="title section-title">Meet The Team</h2>
        <div class="admins-grid">
          <div class="panel"><h2 class="title">Millie</h2><p class="purple-text">Owner | Mistakes Supreme</p></div>
          <div class="panel"><h2 class="title">TheKracKn</h2><p class="purple-text">Chief of Chaos | Lead Admin</p></div>
          <div class="panel"><h2 class="title">Talon</h2><p class="purple-text">Chaos Admin</p></div>
          <div class="panel"><h2 class="title">Island</h2><p class="purple-text">Chaos Admin</p></div>
          <div class="panel"><h2 class="title">Graven</h2><p class="purple-text">Chaos Admin</p></div>
        </div>
      </div>
    </section>

    <section id="faq" class="section">
      <div class="container" style="max-width: 900px;">
        <h2 class="title section-title">FAQ</h2>
        <details class="panel"><summary><b>Is MWM PVE?</b></summary><p>Yes. Mistakes Were Made is a PVE Project Z server built around community, progression, and fair survival.</p></details>
        <br>
        <details class="panel"><summary><b>Is it beginner friendly?</b></summary><p>Yes, but it is still Insane Mode. You get starter tools, helpful commands, and a community that can help.</p></details>
        <br>
        <details class="panel"><summary><b>How long is the wipe?</b></summary><p>The goal is around day 700-750 so players have time to build, grind, quest, and reach endgame.</p></details>
        <br>
        <details class="panel"><summary><b>Are donor perks pay-to-win?</b></summary><p>No. Donor perks are convenience focused and balanced per wipe.</p></details>
      </div>
    </section>

    <section id="join" class="join-section">
      <div class="join-content">
        <h2 class="title">The Apocalypse Is Waiting.</h2>
        <p class="title">Grab Your Gear. Rally Your Crew. Regrets Start Here.</p>
        <div class="join-actions">
          <a href="https://discord.gg/RStbDUDn3J" target="_blank" class="btn">💬 Join The Movement</a>
          <button onclick="copyServerIp()" class="btn">📦 Copy IP</button>
          <a href="http://Mistakes.joinpls.gg:1051/app" target="_blank" class="btn">🗺️ Live Map</a>
        </div>
      </div>
    </section>

    <footer>
      <p class="title logo-footer">MWM</p>
      <p>© 2026 Mistakes Were Made. All rights reserved. Not affiliated with The Fun Pimps.</p>
    </footer>
  </div>

  <script>
    function copyServerIp() {
      const ip = 'Mistakes.joinpls.gg:1050';
      navigator.clipboard.writeText(ip).then(function() {
        const copyText = document.getElementById('copyText');
        if (copyText) {
          copyText.innerText = 'Copied!';
          setTimeout(function() {
            copyText.innerText = 'Copy Server IP';
          }, 1800);
        }
      });
    }
  </script>
</body>
</html>

