<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LILRAW EDIT – Video Editing & Motion Design Portfolio | Romit Chauhan</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@400;500;600;700&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --cyan: #00f5ff;
    --cyan-dim: #00c8d4;
    --blue-glow: #0a4fff;
    --dark: #050810;
    --dark2: #090d1a;
    --dark3: #0d1225;
    --white: #ffffff;
    --gray: #8892a4;
    --accent: #00f5ff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--white);
    font-family: 'Rajdhani', sans-serif;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    position: fixed;
    width: 12px; height: 12px;
    background: var(--cyan);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.1s;
    mix-blend-mode: difference;
  }
  .cursor-ring {
    position: fixed;
    width: 36px; height: 36px;
    border: 1px solid var(--cyan);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transition: transform 0.3s ease, width 0.3s, height 0.3s;
    opacity: 0.5;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 18px 60px;
    background: rgba(5, 8, 16, 0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(0, 245, 255, 0.08);
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 26px;
    letter-spacing: 3px;
    color: var(--white);
    text-decoration: none;
  }
  .nav-logo span { color: var(--cyan); }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    color: var(--gray);
    text-decoration: none;
    font-size: 13px;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--cyan); }
  .nav-cta {
    padding: 10px 24px;
    border: 1px solid var(--cyan);
    color: var(--cyan);
    text-decoration: none;
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: all 0.3s;
    font-family: 'Rajdhani', sans-serif;
    font-weight: 600;
  }
  .nav-cta:hover { background: var(--cyan); color: var(--dark); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
    padding: 120px 60px 80px;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 80% 60% at 70% 50%, rgba(0, 79, 255, 0.12) 0%, transparent 60%),
                radial-gradient(ellipse 50% 40% at 20% 80%, rgba(0, 245, 255, 0.06) 0%, transparent 60%),
                var(--dark);
  }
  .hero-grid {
    position: absolute; inset: 0;
    background-image: 
      linear-gradient(rgba(0,245,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,245,255,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-content {
    position: relative; z-index: 2;
    max-width: 1200px; width: 100%;
    display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
  }
  .hero-eyebrow {
    font-size: 12px; letter-spacing: 4px; color: var(--cyan);
    text-transform: uppercase; margin-bottom: 20px;
    display: flex; align-items: center; gap: 12px;
  }
  .hero-eyebrow::before {
    content: ''; display: block;
    width: 40px; height: 1px; background: var(--cyan);
  }
  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(64px, 8vw, 110px);
    line-height: 0.92;
    letter-spacing: 2px;
    margin-bottom: 8px;
  }
  .hero-title .outline {
    -webkit-text-stroke: 1px rgba(255,255,255,0.3);
    color: transparent;
  }
  .hero-title .cyan { color: var(--cyan); }
  .hero-sub {
    font-size: 16px; color: var(--gray);
    letter-spacing: 3px; text-transform: uppercase;
    margin-bottom: 32px; margin-top: 16px;
  }
  .hero-desc {
    font-size: 17px; color: rgba(255,255,255,0.6);
    line-height: 1.7; max-width: 440px; margin-bottom: 40px;
  }
  .hero-btns { display: flex; gap: 16px; flex-wrap: wrap; }
  .btn-primary {
    padding: 14px 32px;
    background: var(--cyan);
    color: var(--dark);
    text-decoration: none;
    font-weight: 700;
    font-size: 13px;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: all 0.3s;
    clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 10px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
  }
  .btn-primary:hover { background: var(--cyan-dim); transform: translateY(-2px); }
  .btn-outline {
    padding: 14px 32px;
    border: 1px solid rgba(255,255,255,0.2);
    color: var(--white);
    text-decoration: none;
    font-size: 13px;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: all 0.3s;
  }
  .btn-outline:hover { border-color: var(--cyan); color: var(--cyan); }

  /* Hero right visual */
  .hero-visual {
    position: relative;
    display: flex; align-items: center; justify-content: center;
  }
  .hero-lens {
    width: 380px; height: 380px;
    border-radius: 50%;
    background: radial-gradient(circle at 40% 35%, rgba(0,245,255,0.15) 0%, rgba(0,79,255,0.1) 40%, rgba(5,8,16,0.9) 70%);
    border: 1px solid rgba(0,245,255,0.2);
    display: flex; align-items: center; justify-content: center;
    position: relative;
    animation: pulse 4s ease-in-out infinite;
    box-shadow: 0 0 80px rgba(0,245,255,0.08), inset 0 0 80px rgba(0,79,255,0.08);
  }
  .hero-lens::before {
    content: ''; position: absolute; inset: 20px;
    border-radius: 50%;
    border: 1px solid rgba(0,245,255,0.1);
  }
  .hero-lens::after {
    content: ''; position: absolute; inset: 50px;
    border-radius: 50%;
    border: 1px solid rgba(0,245,255,0.08);
    background: radial-gradient(circle, rgba(0,79,255,0.2), transparent);
  }
  .hero-play {
    width: 72px; height: 72px;
    background: var(--cyan);
    clip-path: polygon(15% 0%, 100% 50%, 15% 100%);
    z-index: 2;
    margin-left: 8px;
    opacity: 0.9;
  }
  .hero-tags {
    position: absolute; right: -20px; top: 20px;
    display: flex; flex-direction: column; gap: 12px;
  }
  .hero-tag {
    padding: 10px 16px;
    background: rgba(0, 245, 255, 0.08);
    border: 1px solid rgba(0,245,255,0.2);
    font-size: 12px; letter-spacing: 1px; color: var(--cyan);
    font-weight: 600;
  }
  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 80px rgba(0,245,255,0.08), inset 0 0 80px rgba(0,79,255,0.08); }
    50% { box-shadow: 0 0 120px rgba(0,245,255,0.15), inset 0 0 80px rgba(0,79,255,0.12); }
  }

  /* Mantra strip */
  .mantra-strip {
    background: rgba(0,245,255,0.04);
    border-top: 1px solid rgba(0,245,255,0.12);
    border-bottom: 1px solid rgba(0,245,255,0.12);
    padding: 18px 0;
    overflow: hidden;
    white-space: nowrap;
  }
  .mantra-inner {
    display: inline-flex; gap: 48px;
    animation: scroll 20s linear infinite;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 20px; letter-spacing: 3px;
    color: rgba(255,255,255,0.3);
  }
  .mantra-inner span.accent { color: var(--cyan); }
  @keyframes scroll {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* SECTION BASE */
  section { padding: 100px 60px; max-width: 1300px; margin: 0 auto; }
  .section-label {
    font-size: 11px; letter-spacing: 4px; color: var(--cyan);
    text-transform: uppercase; margin-bottom: 16px;
    display: flex; align-items: center; gap: 12px;
  }
  .section-label::before {
    content: ''; width: 30px; height: 1px; background: var(--cyan);
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(40px, 5vw, 64px);
    line-height: 1; letter-spacing: 2px;
    margin-bottom: 20px;
  }
  .section-title .cyan { color: var(--cyan); }
  .section-desc { color: var(--gray); font-size: 17px; line-height: 1.7; max-width: 600px; }

  /* ABOUT */
  .about-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
    margin-top: 60px;
  }
  .about-stats {
    display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-top: 40px;
  }
  .stat-card {
    padding: 24px;
    border: 1px solid rgba(0,245,255,0.12);
    background: rgba(0,245,255,0.03);
    position: relative; overflow: hidden;
  }
  .stat-card::before {
    content: ''; position: absolute;
    top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--cyan), transparent);
  }
  .stat-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px; color: var(--cyan); line-height: 1;
  }
  .stat-label { font-size: 13px; color: var(--gray); letter-spacing: 1px; margin-top: 6px; }

  .about-visual {
    position: relative;
  }
  .about-monitor {
    width: 100%;
    border-radius: 12px;
    background: var(--dark3);
    border: 1px solid rgba(0,245,255,0.15);
    padding: 16px;
    box-shadow: 0 0 60px rgba(0,79,255,0.15);
  }
  .monitor-bar {
    display: flex; align-items: center; gap: 8px;
    margin-bottom: 12px;
  }
  .monitor-dot {
    width: 10px; height: 10px; border-radius: 50%;
  }
  .monitor-screen {
    border-radius: 6px; overflow: hidden;
    background: #060a14;
    height: 220px;
    position: relative;
    display: flex; align-items: center; justify-content: center;
  }
  .timeline-sim {
    width: 90%; position: absolute; bottom: 20px;
  }
  .tl-track {
    height: 8px; border-radius: 2px;
    margin-bottom: 6px;
    position: relative; overflow: hidden;
  }
  .tl-track::after {
    content: ''; position: absolute;
    top: 0; left: 0; height: 100%;
    border-radius: 2px;
  }
  .tl-v1 { background: rgba(0,245,255,0.1); }
  .tl-v1::after { background: rgba(0,245,255,0.6); width: 75%; }
  .tl-v2 { background: rgba(255,150,0,0.1); }
  .tl-v2::after { background: rgba(255,150,0,0.5); width: 55%; }
  .tl-v3 { background: rgba(150,0,255,0.1); }
  .tl-v3::after { background: rgba(150,0,255,0.5); width: 85%; }
  .screen-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px; color: var(--white);
    text-align: center; letter-spacing: 2px;
    position: absolute; top: 50%; left: 50%;
    transform: translate(-50%, -60%);
  }
  .screen-title span { color: var(--cyan); }

  /* SERVICES */
  .services-section { background: var(--dark2); border-radius: 0; }
  .services-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 2px;
    margin-top: 60px;
  }
  .service-card {
    padding: 40px 28px;
    background: var(--dark);
    border: 1px solid rgba(0,245,255,0.06);
    transition: all 0.4s;
    position: relative; overflow: hidden;
    cursor: none;
  }
  .service-card::before {
    content: ''; position: absolute;
    top: 0; left: 0; right: 0; height: 0;
    background: linear-gradient(180deg, rgba(0,245,255,0.06), transparent);
    transition: height 0.4s;
  }
  .service-card:hover::before { height: 100%; }
  .service-card:hover { border-color: rgba(0,245,255,0.2); transform: translateY(-4px); }
  .service-icon {
    width: 52px; height: 52px;
    border: 1px solid rgba(0,245,255,0.3);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 24px;
    font-size: 22px;
  }
  .service-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px; letter-spacing: 1px; margin-bottom: 12px;
  }
  .service-desc { font-size: 14px; color: var(--gray); line-height: 1.7; }

  /* WORK / SLIDES */
  .slides-header {
    display: flex; align-items: flex-end; justify-content: space-between;
    margin-bottom: 48px; flex-wrap: wrap; gap: 20px;
  }
  .slides-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 3px;
  }
  .slide-item {
    position: relative; overflow: hidden;
    aspect-ratio: 16/9;
    background: var(--dark3);
    cursor: none;
  }
  .slide-item.tall { grid-row: span 2; aspect-ratio: auto; }
  .slide-img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 0.6s ease;
    filter: brightness(0.8);
  }
  .slide-item:hover .slide-img { transform: scale(1.05); filter: brightness(1); }
  .slide-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(5,8,16,0.9) 0%, transparent 60%);
    opacity: 0; transition: opacity 0.4s;
    display: flex; align-items: flex-end; padding: 24px;
  }
  .slide-item:hover .slide-overlay { opacity: 1; }
  .slide-label { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 2px; }
  .slide-number {
    position: absolute; top: 16px; left: 16px;
    font-family: 'Orbitron', sans-serif;
    font-size: 11px; color: var(--cyan);
    letter-spacing: 2px;
  }

  /* WHY CHOOSE */
  .why-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px;
    margin-top: 60px;
  }
  .why-card {
    padding: 32px 24px;
    border: 1px solid rgba(255,255,255,0.06);
    background: rgba(0,245,255,0.02);
    text-align: center; transition: all 0.4s;
    position: relative;
  }
  .why-card:hover { border-color: rgba(0,245,255,0.2); background: rgba(0,245,255,0.04); }
  .why-icon { font-size: 32px; margin-bottom: 16px; }
  .why-title { font-family: 'Bebas Neue', sans-serif; font-size: 22px; letter-spacing: 1px; margin-bottom: 10px; }
  .why-text { font-size: 14px; color: var(--gray); line-height: 1.6; }

  /* TESTIMONIALS */
  .testi-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-top: 60px; }
  .testi-card {
    padding: 32px;
    background: var(--dark3);
    border: 1px solid rgba(0,245,255,0.08);
    position: relative;
    transition: border-color 0.3s;
  }
  .testi-card:hover { border-color: rgba(0,245,255,0.2); }
  .testi-stars { color: var(--cyan); font-size: 14px; letter-spacing: 2px; margin-bottom: 20px; }
  .testi-text { font-size: 16px; color: rgba(255,255,255,0.75); line-height: 1.7; margin-bottom: 24px; font-style: italic; }
  .testi-author { font-size: 14px; color: var(--cyan); font-weight: 600; letter-spacing: 1px; }
  .testi-role { font-size: 12px; color: var(--gray); margin-top: 4px; }

  /* PROCESS */
  .process-steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0; margin-top: 60px; position: relative; }
  .process-steps::before {
    content: ''; position: absolute;
    top: 36px; left: 10%; right: 10%; height: 1px;
    background: linear-gradient(90deg, transparent, var(--cyan), transparent);
  }
  .process-step { text-align: center; padding: 0 20px; }
  .step-num {
    width: 72px; height: 72px;
    border: 1px solid rgba(0,245,255,0.3);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 24px;
    font-family: 'Orbitron', sans-serif; font-size: 16px; font-weight: 700; color: var(--cyan);
    background: var(--dark);
    position: relative; z-index: 1;
  }
  .step-title { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 1px; margin-bottom: 10px; }
  .step-text { font-size: 14px; color: var(--gray); line-height: 1.6; }

  /* CTA */
  .cta-section {
    text-align: center; padding: 120px 60px;
    position: relative; overflow: hidden;
  }
  .cta-bg {
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 60% 80% at 50% 50%, rgba(0,79,255,0.1) 0%, transparent 70%);
  }
  .cta-content { position: relative; z-index: 2; }
  .cta-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(48px, 7vw, 96px);
    line-height: 0.95; letter-spacing: 2px; margin-bottom: 24px;
  }
  .cta-title .cyan { color: var(--cyan); }
  .cta-sub { font-size: 18px; color: var(--gray); margin-bottom: 48px; }
  .cta-contacts {
    display: flex; align-items: center; justify-content: center; gap: 48px;
    flex-wrap: wrap; margin-bottom: 48px;
  }
  .cta-contact-item { display: flex; align-items: center; gap: 12px; font-size: 15px; color: rgba(255,255,255,0.7); }
  .cta-contact-item .icon { color: var(--cyan); font-size: 18px; }

  /* FOOTER */
  footer {
    border-top: 1px solid rgba(0,245,255,0.08);
    padding: 32px 60px;
    display: flex; align-items: center; justify-content: space-between;
    background: var(--dark2);
  }
  .footer-logo { font-family: 'Bebas Neue', sans-serif; font-size: 22px; letter-spacing: 3px; }
  .footer-logo span { color: var(--cyan); }
  .footer-copy { font-size: 13px; color: var(--gray); }
  .footer-socials { display: flex; gap: 20px; }
  .footer-socials a {
    width: 36px; height: 36px;
    border: 1px solid rgba(255,255,255,0.1);
    display: flex; align-items: center; justify-content: center;
    color: var(--gray); text-decoration: none; font-size: 14px;
    transition: all 0.3s;
  }
  .footer-socials a:hover { border-color: var(--cyan); color: var(--cyan); }

  /* Divider */
  .divider { border: none; border-top: 1px solid rgba(0,245,255,0.06); margin: 0; }

  /* Scroll animations */
  .fade-up { opacity: 0; transform: translateY(30px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .fade-up.visible { opacity: 1; transform: translateY(0); }

  /* corner brackets */
  .bracket {
    display: inline-block;
    border: 1px solid rgba(0,245,255,0.3);
    border-right: none; border-bottom: none;
    width: 16px; height: 16px;
  }
  .bracket.br { border-left: none; border-top: none; border-right: 1px solid rgba(0,245,255,0.3); border-bottom: 1px solid rgba(0,245,255,0.3); }

  /* Slide showcase mockup cards */
  .mockup-card {
    background: var(--dark3);
    border: 1px solid rgba(0,245,255,0.1);
    border-radius: 8px;
    overflow: hidden;
    transition: all 0.4s;
  }
  .mockup-card:hover { border-color: rgba(0,245,255,0.3); transform: translateY(-6px); box-shadow: 0 20px 60px rgba(0,79,255,0.2); }
  .mockup-img { width: 100%; display: block; }
  .mockup-meta { padding: 16px 20px; }
  .mockup-tag { font-size: 11px; color: var(--cyan); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 6px; }
  .mockup-name { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 1px; }

  .portfolio-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; margin-top: 48px; }
  .portfolio-grid .mockup-card.span2 { grid-column: span 2; }

  /* Responsive */
  @media (max-width: 900px) {
    nav { padding: 16px 24px; }
    .nav-links { display: none; }
    .hero { padding: 100px 24px 60px; }
    .hero-content { grid-template-columns: 1fr; gap: 40px; }
    .hero-visual { display: none; }
    section { padding: 60px 24px; }
    .services-grid { grid-template-columns: 1fr 1fr; }
    .why-grid { grid-template-columns: 1fr 1fr; }
    .process-steps { grid-template-columns: 1fr 1fr; gap: 32px; }
    .process-steps::before { display: none; }
    .about-grid { grid-template-columns: 1fr; }
    .testi-grid { grid-template-columns: 1fr; }
    .portfolio-grid { grid-template-columns: 1fr; }
    .portfolio-grid .mockup-card.span2 { grid-column: span 1; }
    footer { flex-direction: column; gap: 16px; text-align: center; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">LILR<span>A</span>W <span>EDIT</span></a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#process">Process</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Hire Me</a>
</nav>

<!-- HERO -->
<div class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-content">
    <div>
      <div class="hero-eyebrow fade-up">Turning Ideas Into Cinematic Stories</div>
      <h1 class="hero-title fade-up">
        <span class="outline">LIL</span><span class="cyan">RAW</span><br>
        EDIT
      </h1>
      <p class="hero-sub fade-up">By Romit Chauhan</p>
      <p class="hero-desc fade-up">Video Editor · Motion Designer · Graphic Designer crafting cinematic visuals that connect, inspire, and create lasting impact.</p>
      <div class="hero-btns fade-up">
        <a href="#work" class="btn-primary">View Portfolio</a>
        <a href="#contact" class="btn-outline">Contact Me</a>
      </div>
    </div>
    <div class="hero-visual fade-up">
      <div class="hero-lens">
        <div class="hero-play"></div>
      </div>
      <div class="hero-tags">
        <div class="hero-tag">▶ PREMIERE PRO</div>
        <div class="hero-tag">Ae AFTER EFFECTS</div>
        <div class="hero-tag">🎬 CINEMATIC</div>
      </div>
    </div>
  </div>
</div>

<!-- MANTRA STRIP -->
<div class="mantra-strip">
  <div class="mantra-inner">
    <span>EDIT</span><span class="accent">•</span>
    <span>CREATE</span><span class="accent">•</span>
    <span>INSPIRE</span><span class="accent">•</span>
    <span>REPEAT</span><span class="accent">•</span>
    <span>LILRAW EDIT</span><span class="accent">•</span>
    <span>ROMIT CHAUHAN</span><span class="accent">•</span>
    <span>VIDEO EDITOR</span><span class="accent">•</span>
    <span>MOTION DESIGNER</span><span class="accent">•</span>
    <span>EDIT</span><span class="accent">•</span>
    <span>CREATE</span><span class="accent">•</span>
    <span>INSPIRE</span><span class="accent">•</span>
    <span>REPEAT</span><span class="accent">•</span>
    <span>LILRAW EDIT</span><span class="accent">•</span>
    <span>ROMIT CHAUHAN</span><span class="accent">•</span>
    <span>VIDEO EDITOR</span><span class="accent">•</span>
    <span>MOTION DESIGNER</span><span class="accent">•</span>
  </div>
</div>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div>
      <div class="section-label fade-up">About Me</div>
      <h2 class="section-title fade-up">WE DON'T JUST EDIT VIDEOS. WE <span class="cyan">CREATE EMOTIONS.</span></h2>
      <p class="section-desc fade-up">From raw footage to final cut, I craft cinematic stories that connect, inspire &amp; leave an impact. I help brands, creators, and businesses grow through professional video editing, creative graphic design, motion graphics &amp; social media content.</p>
      <div class="about-stats fade-up">
        <div class="stat-card">
          <div class="stat-number">50+</div>
          <div class="stat-label">Projects Delivered</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">3+</div>
          <div class="stat-label">Years Experience</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">100%</div>
          <div class="stat-label">Client Satisfaction</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">∞</div>
          <div class="stat-label">Revisions Offered</div>
        </div>
      </div>
    </div>
    <div class="about-visual fade-up">
      <div class="about-monitor">
        <div class="monitor-bar">
          <div class="monitor-dot" style="background:#ff5f57"></div>
          <div class="monitor-dot" style="background:#febc2e"></div>
          <div class="monitor-dot" style="background:#28c840"></div>
        </div>
        <div class="monitor-screen">
          <div class="screen-title">CINEMATIC<br><span>EDIT</span></div>
          <div class="timeline-sim">
            <div class="tl-track tl-v1"></div>
            <div class="tl-track tl-v2"></div>
            <div class="tl-track tl-v3"></div>
          </div>
        </div>
        <div style="display:flex;gap:8px;margin-top:10px;padding:8px 0 4px">
          <div style="flex:1;height:4px;background:rgba(0,245,255,0.3);border-radius:2px"></div>
          <div style="flex:2;height:4px;background:rgba(255,150,0,0.3);border-radius:2px"></div>
          <div style="flex:1;height:4px;background:rgba(150,0,255,0.3);border-radius:2px"></div>
        </div>
      </div>
    </div>
  </div>
</section>

<hr class="divider">

<!-- SERVICES -->
<div style="background:var(--dark2)">
<section id="services" style="max-width:1300px;margin:0 auto">
  <div class="section-label fade-up">What I Do</div>
  <h2 class="section-title fade-up">MY <span class="cyan">SERVICES</span></h2>
  <div class="services-grid fade-up">
    <div class="service-card">
      <div class="service-icon">✂️</div>
      <div class="service-name">Video Editing</div>
      <p class="service-desc">Cinematic edits, smooth transitions &amp; storytelling that bring your vision to life.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">⚡</div>
      <div class="service-name">Motion Graphics &amp; VFX</div>
      <p class="service-desc">Engaging motion graphics, visual effects &amp; animations that add power to your story.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">🔊</div>
      <div class="service-name">Sound Design</div>
      <p class="service-desc">Crisp sound design &amp; audio syncing that elevate every single frame.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">📱</div>
      <div class="service-name">YouTube &amp; Reels</div>
      <p class="service-desc">High-performing edits for YouTube videos, Instagram Reels &amp; Shorts.</p>
    </div>
  </div>
</section>
</div>

<hr class="divider">

<!-- PORTFOLIO WORK -->
<section id="work">
  <div class="slides-header">
    <div>
      <div class="section-label fade-up">Featured Work</div>
      <h2 class="section-title fade-up">MY <span class="cyan">PROJECTS</span></h2>
    </div>
    <a href="#contact" class="btn-outline fade-up" style="align-self:flex-end">Hire Me →</a>
  </div>

  <div class="portfolio-grid">
    <div class="mockup-card span2 fade-up">
      <img src="/mnt/user-data/uploads/le1.png" alt="LilRaw Edit Slide 1" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 01 · Intro</div>
        <div class="mockup-name">Brand Identity – Intro Slide</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/le2.png" alt="LilRaw Edit Slide 2" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 02 · Philosophy</div>
        <div class="mockup-name">We Create Emotions</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/le3.png" alt="Video Editing Slide" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 03 · Service</div>
        <div class="mockup-name">Video Editing</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/le4.png" alt="Motion Graphics Slide" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 04 · Service</div>
        <div class="mockup-name">Motion Graphics &amp; VFX</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/le5.png" alt="Sound Design Slide" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 05 · Service</div>
        <div class="mockup-name">Sound Design</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/le6.png" alt="YouTube & Reels Slide" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 06 · Service</div>
        <div class="mockup-name">YouTube Videos &amp; Reels</div>
      </div>
    </div>
    <div class="mockup-card span2 fade-up">
      <img src="/mnt/user-data/uploads/le7.png" alt="CTA Slide" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Slide 07 · CTA</div>
        <div class="mockup-name">Let's Bring Your Story To Life</div>
      </div>
    </div>
  </div>

  <!-- Billboard & Website mockups -->
  <div style="margin-top:40px;display:grid;grid-template-columns:1fr 1fr;gap:20px">
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/hoadings_mockup.jpg" alt="Billboard Mockup" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Hoarding · Billboard</div>
        <div class="mockup-name">Outdoor Advertising Mockup</div>
      </div>
    </div>
    <div class="mockup-card fade-up">
      <img src="/mnt/user-data/uploads/website_mockup.png" alt="Website Mockup" class="mockup-img">
      <div class="mockup-meta">
        <div class="mockup-tag">Web · Portfolio Site</div>
        <div class="mockup-name">Video Editing Portfolio Website</div>
      </div>
    </div>
  </div>
</section>

<hr class="divider">

<!-- WHY CHOOSE ME -->
<div style="background:var(--dark2)">
<section style="max-width:1300px;margin:0 auto">
  <div class="section-label fade-up">Why Work With Me</div>
  <h2 class="section-title fade-up">CREATIVE · <span class="cyan">RELIABLE</span> · FAST</h2>
  <div class="why-grid fade-up">
    <div class="why-card">
      <div class="why-icon">🏆</div>
      <div class="why-title">High Quality</div>
      <p class="why-text">Top-notch edits with attention to every detail and frame.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">⏱</div>
      <div class="why-title">On-Time Delivery</div>
      <p class="why-text">I respect deadlines and always deliver on time, every time.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">🔄</div>
      <div class="why-title">Unlimited Revisions</div>
      <p class="why-text">Your satisfaction is my priority. We refine until it's perfect.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">💰</div>
      <div class="why-title">Affordable Pricing</div>
      <p class="why-text">Top quality at fair and flexible prices for every budget.</p>
    </div>
  </div>
</section>
</div>

<hr class="divider">

<!-- PROCESS -->
<section id="process">
  <div class="section-label fade-up">How It Works</div>
  <h2 class="section-title fade-up">MY <span class="cyan">PROCESS</span></h2>
  <div class="process-steps fade-up">
    <div class="process-step">
      <div class="step-num">01</div>
      <div class="step-title">Understanding</div>
      <p class="step-text">Deep dive into your idea, vision, and creative goals.</p>
    </div>
    <div class="process-step">
      <div class="step-num">02</div>
      <div class="step-title">Planning</div>
      <p class="step-text">Storyboard and strategy crafted for maximum impact.</p>
    </div>
    <div class="process-step">
      <div class="step-num">03</div>
      <div class="step-title">Execution</div>
      <p class="step-text">Editing, designing, and motion work at its finest.</p>
    </div>
    <div class="process-step">
      <div class="step-num">04</div>
      <div class="step-title">Delivery</div>
      <p class="step-text">Final polished output with your complete satisfaction.</p>
    </div>
  </div>
</section>

<hr class="divider">

<!-- TESTIMONIALS -->
<div style="background:var(--dark2)">
<section style="max-width:1300px;margin:0 auto">
  <div class="section-label fade-up">Client Love</div>
  <h2 class="section-title fade-up">WHAT CLIENTS <span class="cyan">SAY</span></h2>
  <div class="testi-grid fade-up">
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"Amazing work! The video exceeded all my expectations. Truly cinematic and professional output."</p>
      <div class="testi-author">Jayesh P.</div>
      <div class="testi-role">YouTuber</div>
    </div>
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"Super creative and professional. The motion graphics added exactly the energy we needed!"</p>
      <div class="testi-author">Neha S.</div>
      <div class="testi-role">Brand Manager</div>
    </div>
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"Fast delivery and great communication throughout. Will definitely work with Romit again!"</p>
      <div class="testi-author">Rajul K.</div>
      <div class="testi-role">Entrepreneur</div>
    </div>
  </div>
</section>
</div>

<!-- CTA -->
<div class="cta-section" id="contact">
  <div class="cta-bg"></div>
  <div class="cta-content fade-up">
    <h2 class="cta-title">LET'S BRING<br><span class="cyan">YOUR STORY</span><br>TO LIFE</h2>
    <p class="cta-sub">Edit · Create · Inspire · Repeat</p>
    <div class="cta-contacts">
      <div class="cta-contact-item"><span class="icon">📞</span> +91 8200072539</div>
      <div class="cta-contact-item"><span class="icon">✉️</span> romitchauhan22@gmail.com</div>
      <div class="cta-contact-item"><span class="icon">📸</span> @lilraw.edit</div>
    </div>
    <a href="mailto:romitchauhan22@gmail.com" class="btn-primary" style="font-size:14px;padding:16px 48px">Get In Touch</a>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">LILR<span>A</span>W <span>EDIT</span></div>
  <div class="footer-copy">© 2024 LilRaw Edit · By Romit Chauhan · All Rights Reserved</div>
  <div class="footer-socials">
    <a href="#">In</a>
    <a href="#">Yt</a>
    <a href="#">Ig</a>
    <a href="#">Be</a>
  </div>
</footer>

<script>
  // Custom cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
  (function animCursor() {
    cursor.style.left = (mx - 6) + 'px';
    cursor.style.top = (my - 6) + 'px';
    rx += (mx - rx) * 0.12;
    ry += (my - ry) *.12;
    ring.style.left = (rx - 18) + 'px';
    ring.style.top = (ry - 18) + 'px';
    requestAnimationFrame(animCursor);
  })();

  // Scroll fade-up
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.fade-up').forEach(el => obs.observe(el));
</script>
</body>
</html>
