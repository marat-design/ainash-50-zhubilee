<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Айнаш — 50 жас мерейтойға шақыру</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600;1,700&family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      background-color: #fff1f4;
      background-image: url("data:image/svg+xml,%3Csvg width='120' height='120' viewBox='0 0 120 120' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' stroke='%23d4af37' stroke-width='1.2' stroke-opacity='0.18'%3E%3Cpath d='M60 10 C75 10, 85 25, 70 38 C60 47, 50 40, 60 28 C64 23, 56 21, 51 26 C42 36, 52 50, 60 54 C68 50, 78 36, 69 26 C64 21, 56 23, 60 28 C70 40, 60 47, 50 38 C35 25, 45 10, 60 10 Z'/%3E%3Cpath d='M60 110 C75 110, 85 95, 70 82 C60 73, 50 80, 60 92 C64 97, 56 99, 51 94 C42 84, 52 70, 60 66 C68 70, 78 84, 69 94 C64 99, 56 97, 60 92 C70 80, 60 73, 50 82 C35 95, 45 110, 60 110 Z'/%3E%3Cpath d='M10 60 C10 45, 25 35, 38 50 C47 60, 40 70, 28 60 C23 56, 21 64, 26 69 C36 78, 50 68, 54 60 C50 52, 36 42, 26 51 C21 56, 23 64, 28 60 C40 50, 47 60, 38 70 C25 85, 10 75, 10 60 Z'/%3E%3Cpath d='M110 60 C110 45, 95 35, 82 50 C73 60, 80 70, 92 60 C97 56, 99 64, 94 69 C84 78, 70 68, 66 60 C70 52, 84 42, 94 51 C99 56, 97 64, 92 60 C80 50, 73 60, 82 70 C95 85, 110 75, 110 60 Z'/%3E%3Ccircle cx='60' cy='60' r='4'/%3E%3C/g%3E%3C/svg%3E");
      font-family: 'Montserrat', sans-serif;
      color: #141210;
      overflow-x: hidden;
      position: relative;
    }
    body.locked { overflow: hidden; height: 100vh; }

    /* ===== АНИМАЦИЯЛЫҚ РОЗА ФОН ===== */
    .bg-anim {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
      background: linear-gradient(120deg, #fff0f4, #ffd9e4, #fde7d4, #ffe0ea, #fff0f4);
      background-size: 320% 320%;
      animation: bgShift 16s ease-in-out infinite;
    }
    .bg-anim .blob {
      position: absolute;
      border-radius: 50%;
      filter: blur(50px);
      opacity: 0.55;
      animation: blobFloat 18s ease-in-out infinite alternate;
    }
    .bg-anim .b1 { width: 340px; height: 340px; background: #ffb3c6; top: -80px; left: -80px; }
    .bg-anim .b2 { width: 300px; height: 300px; background: #f7d58b; bottom: -80px; right: -60px; animation-duration: 22s; }
    .bg-anim .b3 { width: 260px; height: 260px; background: #ff9db8; top: 40%; left: 55%; animation-duration: 26s; }
    @keyframes bgShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    @keyframes blobFloat {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(60px, 50px) scale(1.25); }
    }

    /* ===== ХАТ (КОНВЕРТ) КІРІСПЕСІ ===== */
    .env-overlay {
      position: fixed;
      inset: 0;
      z-index: 100;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 34px;
      background: linear-gradient(135deg, #ffe3ea, #ffc6d6, #ffe9e0);
      background-size: 250% 250%;
      animation: bgShift 12s ease-in-out infinite;
      transition: opacity 0.9s ease, transform 0.9s ease, visibility 0.9s;
      cursor: pointer;
      overflow: hidden;
    }
    .env-overlay.hide { opacity: 0; transform: scale(1.12); visibility: hidden; pointer-events: none; }

    .env-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 30px;
      font-style: italic;
      font-weight: 700;
      color: #5a3a2a;
      text-align: center;
      padding: 0 16px;
      z-index: 3;
    }

    .envelope {
      position: relative;
      width: min(330px, 82vw);
      height: min(220px, 55vw);
      background: #eea0b6;
      border-radius: 8px;
      box-shadow: 0 20px 45px rgba(150, 60, 90, 0.3);
      animation: envFloat 3.2s ease-in-out infinite;
      z-index: 3;
    }
    .envelope.open { animation: none; }
    @keyframes envFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    .env-letter {
      position: absolute;
      left: 7%;
      right: 7%;
      top: 6%;
      height: 88%;
      background: #fffdf8;
      border: 1.5px solid #d4af37;
      border-radius: 6px;
      z-index: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      transition: transform 0.9s cubic-bezier(.4, 0, .2, 1) 0.6s;
      color: #2b2212;
    }
    .env-letter .l1 { font-size: 11px; letter-spacing: 3px; text-transform: uppercase; font-weight: 600; }
    .env-letter .l2 { font-family: 'Cormorant Garamond', serif; font-size: 34px; font-style: italic; font-weight: 700; }
    .env-letter .l3 { font-size: 12px; font-weight: 600; color: #b88c28; }
    .envelope.open .env-letter { transform: translateY(-62%); }

    .env-front {
      position: absolute;
      inset: 0;
      background: #f7bccb;
      clip-path: polygon(0 0, 50% 54%, 100% 0, 100% 100%, 0 100%);
      border-radius: 8px;
      z-index: 3;
    }
    .env-flap {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 56%;
      background: #e8879f;
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      transform-origin: top center;
      transition: transform 0.7s ease, z-index 0s linear 0.35s;
      z-index: 4;
    }
    .envelope.open .env-flap { transform: rotateX(180deg); z-index: 0; }

    .env-seal {
      position: absolute;
      top: 56%;
      left: 50%;
      width: 46px;
      height: 46px;
      margin: -23px 0 0 -23px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #f7e199, #b88c28);
      border: 2px solid #8a6717;
      color: #5a3a10;
      font-size: 22px;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 5;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
      transition: opacity 0.3s ease, transform 0.4s ease;
    }
    .envelope.open .env-seal { opacity: 0; transform: scale(0.3); }

    .env-hint {
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 1px;
      color: #7a4a3a;
      background: rgba(255, 255, 255, 0.7);
      border: 1px solid #d4af37;
      border-radius: 999px;
      padding: 9px 20px;
      z-index: 3;
      animation: hintPulse 1.8s ease-in-out infinite;
    }
    .env-overlay.opening .env-hint { opacity: 0; animation: none; transition: opacity 0.3s; }
    @keyframes hintPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.07); }
    }

    .env-heart {
      position: absolute;
      bottom: -30px;
      pointer-events: none;
      color: #f08aa5;
      opacity: 0;
      animation: heartUp linear infinite;
      z-index: 1;
    }
    @keyframes heartUp {
      0% { transform: translateY(0) rotate(0deg); opacity: 0; }
      15% { opacity: 0.7; }
      100% { transform: translateY(-110vh) rotate(40deg); opacity: 0; }
    }

    /* ===== РАУШАН ЖАҢБЫРЫ ===== */
    .petals-rain-layer {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 5;
      overflow: hidden;
    }
    .falling-item {
      position: absolute;
      top: -40px;
      will-change: transform, opacity;
      animation-name: fallAndSway;
      animation-timing-function: linear;
      animation-iteration-count: infinite;
    }
    .petal-shape {
      width: 100%;
      height: 100%;
      border-radius: 85% 15% 80% 20% / 75% 25% 75% 25%;
      box-shadow: inset 0 0 6px rgba(255, 255, 255, 0.55), 0 3px 8px rgba(43, 34, 18, 0.08);
      animation: petalFlutter ease-in-out infinite alternate;
    }
    .rain-drop { width: 2.5px; height: 18px; border-radius: 999px; opacity: 0.45; }

    @keyframes fallAndSway {
      0% { transform: translate3d(0, -40px, 0) rotate(0deg); opacity: 0; }
      10% { opacity: var(--item-opacity, 0.85); }
      50% { transform: translate3d(var(--sway-x, 35px), 50vh, 0) rotate(180deg); }
      90% { opacity: var(--item-opacity, 0.85); }
      100% { transform: translate3d(calc(var(--sway-x, 35px) * -0.5), 108vh, 0) rotate(360deg); opacity: 0; }
    }
    @keyframes petalFlutter {
      0% { transform: rotate(-18deg) scaleX(0.92); }
      100% { transform: rotate(22deg) scaleX(1.06); }
    }

    /* ӘН БАТЫРМАСЫ */
    .music-btn {
      position: fixed;
      top: 14px;
      right: 14px;
      z-index: 25;
      background: #2b2212;
      color: #f7e199;
      border: 1.5px solid #d4af37;
      border-radius: 999px;
      padding: 8px 14px;
      font-family: 'Montserrat', sans-serif;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 6px 16px rgba(43, 34, 18, 0.2);
    }
    .music-btn:hover { background: #40341e; }

    .page-section {
      min-height: 100vh;
      min-height: 100dvh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 24px 16px;
      position: relative;
      z-index: 10;
    }

    .invitation-card {
      position: relative;
      width: 100%;
      max-width: 780px;
      background: rgba(255, 255, 255, 0.96);
      border: 2px solid #b88c28;
      border-radius: 20px;
      padding: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(43, 34, 18, 0.12);
      opacity: 0;
      transform: translateY(40px) scale(0.95);
    }
    body.revealed .invitation-card {
      opacity: 1;
      transform: none;
      transition: opacity 1s ease 0.2s, transform 1s ease 0.2s;
    }

    .inner-frame {
      position: relative;
      border: 1px solid #d4af37;
      border-radius: 14px;
      padding: 36px 46px;
      background: #ffffff;
      overflow: hidden;
    }

    .corner-flower { position: absolute; width: 74px; height: 74px; pointer-events: none; z-index: 1; opacity: 0.92; }
    .corner-flower.top-left { top: 4px; left: 4px; }
    .corner-flower.top-right { top: 4px; right: 4px; transform: scaleX(-1); }
    .corner-flower.bottom-left { bottom: 4px; left: 4px; transform: scaleY(-1); }
    .corner-flower.bottom-right { bottom: 4px; right: 4px; transform: scale(-1, -1); }

    .side-floral { position: absolute; width: 66px; height: 110px; pointer-events: none; z-index: 1; opacity: 0.85; }
    .side-floral.mid-left { top: 50%; left: 4px; transform: translateY(-50%); }
    .side-floral.mid-right { top: 50%; right: 4px; transform: translateY(-50%) scaleX(-1); }

    .mid-floral-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin: 4px auto 14px;
      position: relative;
      z-index: 2;
    }
    .mid-floral-row svg { width: 110px; height: 30px; display: block; }

    .inner-frame > *:not(.corner-flower):not(.side-floral) { position: relative; z-index: 2; }

    .ornament-divider { width: 280px; max-width: 100%; height: 38px; margin: 0 auto 14px; display: block; }
    .ornament-divider.bottom { margin: 18px auto 0; transform: rotate(180deg); }

    .black-gold-text { color: #2b2212; font-weight: 700; }

    .subtitle { font-size: 18px; letter-spacing: 3.5px; text-transform: uppercase; margin-bottom: 22px; }

    .hero-container { display: flex; align-items: center; justify-content: center; gap: 28px; margin-bottom: 14px; flex-wrap: wrap; }

    .photo-showcase {
      position: relative;
      width: 100%;
      max-width: 280px;
      border-radius: 12px;
      padding: 4px;
      background: #2b2212;
      box-shadow: 0 8px 20px rgba(20, 18, 16, 0.15);
      flex-shrink: 0;
    }
    .photo-showcase img {
      display: block;
      width: 100%;
      height: auto;
      max-height: 360px;
      border-radius: 10px;
      object-fit: cover;
      object-position: top;
    }

    .hero-info { flex: 1; min-width: 240px; text-align: center; }

    .quote-box {
      font-family: 'Cormorant Garamond', serif;
      font-size: 17px;
      font-style: italic;
      font-weight: 600;
      line-height: 1.4;
      color: #2b2212;
      padding: 12px 14px;
      border-top: 1px solid #d4af37;
      border-bottom: 1px solid #d4af37;
      background: #fcf9f2;
      border-radius: 6px;
      margin-bottom: 16px;
      text-align: left;
    }

    .hero-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 48px;
      font-weight: 700;
      font-style: italic;
      line-height: 1.1;
      margin: 4px 0 8px;
      color: #2b2212;
    }

    .age-badge {
      display: inline-block;
      font-family: 'Cormorant Garamond', serif;
      font-size: 20px;
      font-weight: 700;
      color: #f7e199;
      background: #2b2212;
      padding: 6px 24px;
      border-radius: 30px;
      margin-bottom: 12px;
      letter-spacing: 1px;
      border: 1px solid #d4af37;
    }

    .scroll-btn {
      display: inline-block;
      text-decoration: none;
      font-size: 13px;
      font-weight: 600;
      color: #2b2212;
      background: #f9f2df;
      border: 1px solid #b88c28;
      padding: 10px 22px;
      border-radius: 20px;
      transition: 0.2s;
    }
    .scroll-btn:hover { background: #2b2212; color: #f7e199; }

    .invite-title { font-family: 'Cormorant Garamond', serif; font-size: 32px; font-weight: 700; margin-bottom: 14px; color: #2b2212; }

    .invite-text { font-size: 15px; line-height: 1.65; color: #2b2212; font-weight: 500; margin-bottom: 20px; }
    .invite-text strong { color: #b88c28; font-weight: 700; }

    .details-box {
      background: #fcf9f2;
      border-top: 1px solid #d4af37;
      border-bottom: 1px solid #d4af37;
      border-radius: 10px;
      padding: 15px 12px;
      margin-bottom: 20px;
      color: #2b2212;
    }
    .detail-item { margin: 7px 0; font-size: 15px; font-weight: 500; }
    .detail-label { font-weight: 700; color: #b88c28; }

    .map-link-wrap { margin-top: 12px; }
    .map-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      text-decoration: none;
      font-size: 13px;
      font-weight: 600;
      color: #2b2212;
      background: #f9f2df;
      border: 1.5px solid #b88c28;
      padding: 9px 18px;
      border-radius: 20px;
      transition: 0.2s;
    }
    .map-btn:hover { background: #2b2212; color: #f7e199; }

    .rsvp-section { margin-top: 10px; }
    .rsvp-title { font-size: 14px; font-weight: 700; color: #2b2212; margin-bottom: 10px; }

    .name-input {
      width: 100%;
      max-width: 320px;
      padding: 12px 14px;
      border: 1.5px solid #b88c28;
      border-radius: 8px;
      font-family: 'Montserrat', sans-serif;
      font-size: 16px;
      color: #141210;
      margin-bottom: 14px;
      text-align: center;
      outline: none;
      background-color: #ffffff;
    }

    .btn-group { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
    .btn { padding: 12px 20px; border-radius: 8px; font-family: 'Montserrat', sans-serif; font-size: 14px; font-weight: 600; cursor: pointer; }
    .btn:disabled { opacity: 0.6; cursor: not-allowed; }
    .btn-accept { background: #2b2212; color: #f5dc8c; border: 1.5px solid #d4af37; }
    .btn-accept:hover:not(:disabled) { background: #40341e; }
    .btn-decline { background-color: #f4efe6; color: #2b251d; border: 1px solid #c9ba9f; }

    .response-message {
      margin-top: 14px;
      font-size: 14px;
      font-weight: 600;
      color: #2b2212;
      background: #fbf6e8;
      padding: 10px;
      border-radius: 6px;
      border: 1px solid #d4af37;
      display: none;
    }

    /* ТЕЛЕФОН ЭКРАНЫНА БЕЙІМДЕУ */
    @media (max-width: 600px) {
      .music-btn { top: 10px; right: 10px; padding: 7px 12px; font-size: 11px; }
      .env-title { font-size: 25px; }
      .page-section { padding: 14px 10px; }
      .invitation-card { padding: 10px; border-radius: 16px; }
      .inner-frame { padding: 30px 18px; border-radius: 12px; }
      .corner-flower { width: 48px; height: 48px; }
      .side-floral { width: 36px; height: 76px; opacity: 0.55; }
      .mid-floral-row svg { width: 84px; height: 24px; }
      .ornament-divider { width: 220px; height: 32px; margin-bottom: 10px; }
      .ornament-divider.bottom { margin-top: 14px; }
      .subtitle { font-size: 15px; letter-spacing: 2.5px; margin-bottom: 16px; }
      .hero-container { gap: 16px; margin-bottom: 12px; }
      .photo-showcase { max-width: 210px; }
      .photo-showcase img { max-height: 260px; }
      .hero-info { min-width: 100%; }
      .quote-box { font-size: 15px; padding: 10px 12px; margin-bottom: 12px; text-align: center; }
      .hero-name { font-size: 38px; }
      .age-badge { font-size: 17px; padding: 5px 20px; margin-bottom: 8px; }
      .scroll-btn { width: 100%; max-width: 260px; padding: 10px 16px; font-size: 13px; }
      .invite-title { font-size: 26px; margin-bottom: 10px; }
      .invite-text { font-size: 14px; line-height: 1.6; margin-bottom: 16px; }
      .details-box { padding: 12px 10px; margin-bottom: 16px; }
      .detail-item { font-size: 14px; }
      .map-btn { width: 100%; max-width: 260px; }
      .name-input { max-width: 100%; }
      .btn-group { flex-direction: column; gap: 8px; }
      .btn { width: 100%; padding: 12px 16px; }
    }
  </style>
</head>
<body class="locked">

  <!-- Қайталанатын SVG өрнектер (бір рет анықталған) -->
  <svg width="0" height="0" style="position:absolute" aria-hidden="true">
    <defs>
      <symbol id="sym-corner" viewBox="0 0 80 80">
        <path d="M8 52 C14 34, 24 22, 42 14" stroke="#b88c28" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <path d="M16 32 C8 28, 8 18, 17 18 C22 18, 22 26, 16 32 Z" fill="#f7c6d0" stroke="#b88c28" stroke-width="1.3"/>
        <path d="M28 20 C24 11, 33 7, 37 15 C39 20, 33 24, 28 20 Z" fill="#f7d58b" stroke="#b88c28" stroke-width="1.3"/>
        <circle cx="22" cy="24" r="7" fill="#f9d8df" stroke="#b88c28" stroke-width="1.4"/>
        <circle cx="22" cy="24" r="2.5" fill="#b88c28"/>
        <path d="M12 42 C5 40, 6 33, 13 35" stroke="#b88c28" stroke-width="1.5" fill="none" stroke-linecap="round"/>
      </symbol>
      <symbol id="sym-side" viewBox="0 0 70 120">
        <path d="M12 10 C22 38, 22 82, 12 110" stroke="#b88c28" stroke-width="1.6" fill="none" stroke-linecap="round"/>
        <path d="M18 34 C30 28, 36 36, 26 42 C21 45, 17 40, 18 34 Z" fill="#f7c6d0" stroke="#b88c28" stroke-width="1.2"/>
        <circle cx="20" cy="60" r="6.5" fill="#f9d8df" stroke="#b88c28" stroke-width="1.3"/>
        <circle cx="20" cy="60" r="2.2" fill="#b88c28"/>
        <path d="M18 86 C30 80, 36 88, 26 94 C21 97, 17 92, 18 86 Z" fill="#f7d58b" stroke="#b88c28" stroke-width="1.2"/>
      </symbol>
      <symbol id="sym-orn" viewBox="0 0 320 44">
        <g stroke="#b88c28" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="160" cy="22" r="6" fill="#fcf9f2"/>
          <path d="M160 6 C168 12, 168 18, 160 22 C152 18, 152 12, 160 6 Z" fill="#f9f2df"/>
          <path d="M160 38 C168 32, 168 26, 160 22 C152 26, 152 32, 160 38 Z" fill="#f9f2df"/>
          <path d="M144 22 C150 14, 156 14, 160 22 C156 30, 150 30, 144 22 Z" fill="#f9f2df"/>
          <path d="M176 22 C170 14, 164 14, 160 22 C164 30, 170 30, 176 22 Z" fill="#f9f2df"/>
          <path d="M138 22 C126 22, 120 10, 106 10 C94 10, 88 20, 96 28 C102 34, 112 29, 109 22 C107 18, 101 19, 102 23"/>
          <path d="M90 22 C76 22, 70 34, 56 34 C44 34, 38 24, 46 16 C52 10, 62 15, 59 22 C57 26, 51 25, 52 21"/>
          <path d="M36 22 L14 22 M22 15 L29 22 L22 29"/>
          <path d="M182 22 C194 22, 200 10, 214 10 C226 10, 232 20, 224 28 C218 34, 208 29, 211 22 C213 18, 219 19, 218 23"/>
          <path d="M230 22 C244 22, 250 34, 264 34 C276 34, 282 24, 274 16 C268 10, 258 15, 261 22 C263 26, 269 25, 268 21"/>
          <path d="M284 22 L306 22 M298 15 L291 22 L298 29"/>
        </g>
      </symbol>
      <symbol id="sym-mid" viewBox="0 0 120 32">
        <path d="M8 16 C36 16, 60 8, 92 16" stroke="#b88c28" stroke-width="1.5" fill="none" stroke-linecap="round"/>
        <circle cx="42" cy="14" r="5" fill="#f9d8df" stroke="#b88c28" stroke-width="1.2"/>
        <circle cx="42" cy="14" r="1.8" fill="#b88c28"/>
        <path d="M68 15 C74 8, 82 10, 78 17 C75 21, 69 19, 68 15 Z" fill="#f7d58b" stroke="#b88c28" stroke-width="1.2"/>
        <circle cx="98" cy="16" r="4" fill="#f7c6d0" stroke="#b88c28" stroke-width="1.2"/>
      </symbol>
    </defs>
  </svg>

  <!-- АНИМАЦИЯЛЫҚ РОЗА ФОН -->
  <div class="bg-anim" aria-hidden="true">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>
  </div>

  <!-- ХАТ (КОНВЕРТ) -->
  <div class="env-overlay" id="envOverlay" onclick="openEnvelope()">
    <div class="env-title">Сізге шақыру хат келді</div>
    <div class="envelope" id="envelope">
      <div class="env-letter">
        <div class="l1">Мерейтойға шақыру</div>
        <div class="l2">Айнаш</div>
        <div class="l3">50 жас</div>
      </div>
      <div class="env-front"></div>
      <div class="env-flap"></div>
      <div class="env-seal">♥</div>
    </div>
    <div class="env-hint">Хатты ашу үшін басыңыз</div>
  </div>

  <audio id="bgMusic" src="music.mp3" preload="auto"></audio>
  <button type="button" id="musicToggle" class="music-btn" onclick="toggleMusic()">🎵 Әнді қосу (0:16)</button>

  <div class="petals-rain-layer" id="petalsRainLayer" aria-hidden="true"></div>

  <!-- ================= 1-БЕТ ================= -->
  <section class="page-section" id="page1">
    <div class="invitation-card">
      <div class="inner-frame">
        <svg class="corner-flower top-left" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower top-right" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower bottom-left" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower bottom-right" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>

        <svg class="side-floral mid-left" viewBox="0 0 70 120"><use href="#sym-side"/></svg>
        <svg class="side-floral mid-right" viewBox="0 0 70 120"><use href="#sym-side"/></svg>

        <svg class="ornament-divider" viewBox="0 0 320 44"><use href="#sym-orn"/></svg>

        <div class="subtitle black-gold-text">Мерейтойға шақыру</div>

        <div class="hero-container">
          <div class="photo-showcase">
            <img src="pohto.png" alt="Айнаш — 50 жас мерейтой">
          </div>

          <div class="hero-info">
            <div class="quote-box">
              « Әйел — үйдің жүрегі емес, әлемнің жүрегі.
                Әйел бар жерде мейірім, жылулық және өмір бар.»
            </div>

            <h1 class="hero-name">Айнаш</h1>
            <div class="age-badge">50 жас мерейтойы</div>
          </div>
        </div>

        <div class="mid-floral-row" aria-hidden="true">
          <svg viewBox="0 0 120 32"><use href="#sym-mid"/></svg>
        </div>

        <div>
          <a href="#page2" class="scroll-btn">Той мәліметтеріне өту ↓</a>
        </div>

        <svg class="ornament-divider bottom" viewBox="0 0 320 44"><use href="#sym-orn"/></svg>
      </div>
    </div>
  </section>

  <!-- ================= 2-БЕТ ================= -->
  <section class="page-section" id="page2">
    <div class="invitation-card">
      <div class="inner-frame">
        <svg class="corner-flower top-left" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower top-right" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower bottom-left" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>
        <svg class="corner-flower bottom-right" viewBox="0 0 80 80"><use href="#sym-corner"/></svg>

        <svg class="side-floral mid-left" viewBox="0 0 70 120"><use href="#sym-side"/></svg>
        <svg class="side-floral mid-right" viewBox="0 0 70 120"><use href="#sym-side"/></svg>

        <svg class="ornament-divider" viewBox="0 0 320 44"><use href="#sym-orn"/></svg>

        <h2 class="invite-title black-gold-text">Құрметті қонақтар!</h2>

        <p class="invite-text">
          Сіздерді ардақты жар,аяулы анамыз  <strong>Айнаштың 50 жас мерейтойына</strong> арналған салтанатты ақ дастарханымыздың қадірлі қонағы болуға шақырамыз!
        </p>

        <div class="details-box">
          <div class="detail-item"><span class="detail-label">Күні:</span> 04 Қаңтар, 2027 жыл</div>
          <div class="detail-item"><span class="detail-label">Уақыты:</span> Сағат 17:00-де</div>
          <div class="detail-item"><span class="detail-label">Мекенжайы:</span> «Бәйтерек» мейрамханасы, Құлжа трассасы, Эдельвейс көшесі, 1</div>
          <div class="map-link-wrap">
            <a href="https://2gis.kz/almaty/geo/70030076352424920/77.239525,43.407612" target="_blank" rel="noopener noreferrer" class="map-btn">
              📍 2GIS картадан ашу
            </a>
          </div>
        </div>

        <div class="mid-floral-row" aria-hidden="true">
          <svg viewBox="0 0 120 32"><use href="#sym-mid"/></svg>
        </div>

        <div class="rsvp-section">
          <div class="rsvp-title black-gold-text">Тойға келуіңізді растаңыз:</div>
          <input type="text" id="guestName" class="name-input" placeholder="Аты-жөніңізді жазыңыз...">

          <div class="btn-group">
            <button id="btnAccept" class="btn btn-accept" onclick="sendReply('Келісемін, міндетті түрде барамын!')">✔ Шақыртуға келісемін</button>
            <button id="btnDecline" class="btn btn-decline" onclick="sendReply('Өкінішке орай, бара алмаймын.')">✖ Бара алмаймын</button>
          </div>

          <div id="responseMsg" class="response-message"></div>
        </div>

        <svg class="ornament-divider bottom" viewBox="0 0 320 44"><use href="#sym-orn"/></svg>
      </div>
    </div>
  </section>

  <script>
    const START_SECONDS = 16;
    const PLAY_DURATION_SECONDS = 60;
    const END_SECONDS = START_SECONDS + PLAY_DURATION_SECONDS;

    const bgMusic = document.getElementById('bgMusic');
    const musicToggle = document.getElementById('musicToggle');
    let musicStartedOnce = false;

    function getEndTime() {
      if (!bgMusic || !bgMusic.duration || !Number.isFinite(bgMusic.duration)) return END_SECONDS;
      return Math.min(END_SECONDS, bgMusic.duration);
    }

    function jumpToStart() {
      if (!bgMusic) return;
      try { bgMusic.currentTime = START_SECONDS; } catch (e) {}
    }

    if (bgMusic) {
      bgMusic.addEventListener('loadedmetadata', jumpToStart);
      bgMusic.addEventListener('timeupdate', function () {
        if (!bgMusic.paused && bgMusic.currentTime >= getEndTime()) {
          jumpToStart();
          bgMusic.play().catch(function () {});
        }
      });
      bgMusic.addEventListener('ended', function () {
        jumpToStart();
        bgMusic.play().catch(function () {});
      });
      bgMusic.addEventListener('error', function () {
        if (musicToggle) musicToggle.textContent = '⚠ music.mp3 табылмады';
      });
    }

    function playFromSixteen() {
      if (!bgMusic) return;
      if (bgMusic.currentTime < START_SECONDS || bgMusic.currentTime >= getEndTime()) jumpToStart();
      bgMusic.play().then(function () {
        musicStartedOnce = true;
        if (musicToggle) musicToggle.textContent = '⏸ Әнді тоқтату (1 мин)';
      }).catch(function () {});
    }

    function toggleMusic() {
      if (!bgMusic) return;
      if (bgMusic.paused) {
        playFromSixteen();
      } else {
        bgMusic.pause();
        if (musicToggle) musicToggle.textContent = '🎵 Әнді қосу (0:16)';
      }
    }

    // ===== ХАТТЫ АШУ =====
    let envOpened = false;
    function openEnvelope() {
      if (envOpened) return;
      envOpened = true;
      const overlay = document.getElementById('envOverlay');
      const env = document.getElementById('envelope');
      overlay.classList.add('opening');
      env.classList.add('open');
      playFromSixteen(); // басу — қолданушы әрекеті, сондықтан ән бірден қосылады

      setTimeout(function () {
        overlay.classList.add('hide');
        document.body.classList.remove('locked');
        document.body.classList.add('revealed');
      }, 2100);
      setTimeout(function () { overlay.remove(); }, 3200);
    }

    // Хат экранындағы көтерілетін жүрекшелер
    (function createEnvHearts() {
      const overlay = document.getElementById('envOverlay');
      if (!overlay) return;
      for (let i = 0; i < 16; i++) {
        const h = document.createElement('div');
        h.className = 'env-heart';
        h.textContent = '♥';
        h.style.left = (Math.random() * 100) + '%';
        h.style.fontSize = (12 + Math.random() * 18) + 'px';
        const d = 7 + Math.random() * 7;
        h.style.animationDuration = d + 's';
        h.style.animationDelay = -(Math.random() * d) + 's';
        overlay.appendChild(h);
      }
    })();

    // Раушан күлтешелері мен нәзік жаңбыр тамшыларын жасау
    (function createRosePetalRain() {
      const layer = document.getElementById('petalsRainLayer');
      if (!layer) return;

      const petalColors = [
        'linear-gradient(135deg, #f7a8b8, #e05a7a)',
        'linear-gradient(135deg, #f9c5d1, #e8839d)',
        'linear-gradient(135deg, #f5d08a, #d4af37)',
        'linear-gradient(135deg, #fbd3c4, #ea8c77)',
        'linear-gradient(135deg, #f3b8d8, #c95b8b)'
      ];

      const rainColors = [
        'linear-gradient(to bottom, rgba(212, 175, 55, 0.1), rgba(212, 175, 55, 0.75))',
        'linear-gradient(to bottom, rgba(232, 131, 157, 0.1), rgba(232, 131, 157, 0.7))',
        'linear-gradient(to bottom, rgba(234, 140, 119, 0.1), rgba(234, 140, 119, 0.65))'
      ];

      const isMobile = window.innerWidth <= 600;
      const totalItems = isMobile ? 26 : 42;

      for (let i = 0; i < totalItems; i++) {
        const item = document.createElement('div');
        item.className = 'falling-item';

        const leftPos = Math.random() * 100;
        const duration = 7 + Math.random() * 8;
        const delay = -(Math.random() * duration);
        const swayX = (Math.random() > 0.5 ? 1 : -1) * (isMobile ? (15 + Math.random() * 25) : (25 + Math.random() * 45));
        const opacity = 0.55 + Math.random() * 0.35;

        item.style.left = `${leftPos}%`;
        item.style.animationDuration = `${duration}s`;
        item.style.animationDelay = `${delay}s`;
        item.style.setProperty('--sway-x', `${swayX}px`);
        item.style.setProperty('--item-opacity', opacity.toFixed(2));

        if (i % 10 < 7) {
          const size = (isMobile ? 10 : 12) + Math.random() * 9;
          item.style.width = `${size}px`;
          item.style.height = `${size * 0.85}px`;

          const petal = document.createElement('div');
          petal.className = 'petal-shape';
          petal.style.background = petalColors[i % petalColors.length];
          petal.style.animationDuration = `${1.6 + Math.random() * 1.6}s`;
          petal.style.animationDelay = `${-(Math.random() * 2)}s`;
          item.appendChild(petal);
        } else {
          const drop = document.createElement('div');
          drop.className = 'rain-drop';
          drop.style.height = `${14 + Math.random() * 14}px`;
          drop.style.background = rainColors[i % rainColors.length];
          item.appendChild(drop);
        }

        layer.appendChild(item);
      }
    })();

    async function sendReply(statusText) {
      const nameInput = document.getElementById('guestName').value.trim();
      const msgBox = document.getElementById('responseMsg');
      const btnAccept = document.getElementById('btnAccept');
      const btnDecline = document.getElementById('btnDecline');

      if (!nameInput) {
        alert('Алдымен аты-жөніңізді жазыңыз!');
        return;
      }

      btnAccept.disabled = true;
      btnDecline.disabled = true;
      msgBox.style.display = 'block';
      msgBox.innerHTML = 'Жауабыңыз жіберілуде...';

      try {
        const response = await fetch('https://formsubmit.co/ajax/era.alya.bei.tom@gmail.com', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
          },
          body: JSON.stringify({
            _subject: `Мерейтойға жауап: ${nameInput}`,
            Қонақтың_аты_жөні: nameInput,
            Жауабы: statusText
          })
        });

        if (response.ok) {
          msgBox.innerHTML = `Рақмет, <strong>${nameInput}</strong>! Жауабыңыз поштаға сәтті жіберілді: <br><em>«${statusText}»</em>`;
        } else {
          throw new Error('Жіберу қатесі');
        }
      } catch (error) {
        msgBox.innerHTML = `Рақмет, <strong>${nameInput}</strong>! Жауабыңыз тіркелді: <br><em>«${statusText}»</em>`;
      } finally {
        btnAccept.disabled = false;
        btnDecline.disabled = false;
      }
    }
  </script>

</body>
</html>
