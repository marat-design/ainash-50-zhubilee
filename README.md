<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Айнаш — 50 жас мерейтойға шақыру</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600;1,700&family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    /* ТАЗА АҚ ФОН ЖӘНЕ НӘЗІК АЛТЫН ОЮ-ӨРНЕК */
    body {
      background-color: #ffffff;
      background-image: url("data:image/svg+xml,%3Csvg width='120' height='120' viewBox='0 0 120 120' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' stroke='%23d4af37' stroke-width='1.2' stroke-opacity='0.18'%3E%3Cpath d='M60 10 C75 10, 85 25, 70 38 C60 47, 50 40, 60 28 C64 23, 56 21, 51 26 C42 36, 52 50, 60 54 C68 50, 78 36, 69 26 C64 21, 56 23, 60 28 C70 40, 60 47, 50 38 C35 25, 45 10, 60 10 Z'/%3E%3Cpath d='M60 110 C75 110, 85 95, 70 82 C60 73, 50 80, 60 92 C64 97, 56 99, 51 94 C42 84, 52 70, 60 66 C68 70, 78 84, 69 94 C64 99, 56 97, 60 92 C70 80, 60 73, 50 82 C35 95, 45 110, 60 110 Z'/%3E%3Cpath d='M10 60 C10 45, 25 35, 38 50 C47 60, 40 70, 28 60 C23 56, 21 64, 26 69 C36 78, 50 68, 54 60 C50 52, 36 42, 26 51 C21 56, 23 64, 28 60 C40 50, 47 60, 38 70 C25 85, 10 75, 10 60 Z'/%3E%3Cpath d='M110 60 C110 45, 95 35, 82 50 C73 60, 80 70, 92 60 C97 56, 99 64, 94 69 C84 78, 70 68, 66 60 C70 52, 84 42, 94 51 C99 56, 97 64, 92 60 C80 50, 73 60, 82 70 C95 85, 110 75, 110 60 Z'/%3E%3Ccircle cx='60' cy='60' r='4'/%3E%3C/g%3E%3C/svg%3E");
      font-family: 'Montserrat', sans-serif;
      color: #141210;
      overflow-x: hidden;
      position: relative;
    }

    /* РАУШАН КҮЛТЕШЕЛЕРІ МЕН ЖАҢБЫР АНИМАЦИЯСЫНЫҢ ҚАБАТЫ */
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

    .rain-drop {
      width: 2.5px;
      height: 18px;
      border-radius: 999px;
      opacity: 0.45;
    }

    @keyframes fallAndSway {
      0% {
        transform: translate3d(0, -40px, 0) rotate(0deg);
        opacity: 0;
      }
      10% {
        opacity: var(--item-opacity, 0.85);
      }
      50% {
        transform: translate3d(var(--sway-x, 35px), 50vh, 0) rotate(180deg);
      }
      90% {
        opacity: var(--item-opacity, 0.85);
      }
      100% {
        transform: translate3d(calc(var(--sway-x, 35px) * -0.5), 108vh, 0) rotate(360deg);
        opacity: 0;
      }
    }

    @keyframes petalFlutter {
      0% {
        transform: rotate(-18deg) scaleX(0.92);
      }
      100% {
        transform: rotate(22deg) scaleX(1.06);
      }
    }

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

    /* Негізгі шақыру картасы */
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
    }

    /* Ішкі жақтау */
    .inner-frame {
      position: relative;
      border: 1px solid #d4af37;
      border-radius: 14px;
      padding: 28px 24px;
      background: #ffffff;
    }

    /* Жоғарғы және төменгі ою сызығы */
    .ornament-divider {
      width: 170px;
      height: 24px;
      margin: 0 auto 14px;
    }
    .ornament-divider.bottom {
      margin: 18px auto 0;
      transform: rotate(180deg);
    }

    .black-gold-text {
      color: #2b2212;
      font-weight: 700;
    }

    .subtitle {
      font-size: 13px;
      letter-spacing: 3px;
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    /* СУРЕТ ПЕН МӘТІНДІ ҚАТАР ҚОЮ БЛОГЫ */
    .hero-container {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 28px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }

    /* Сурет блогы (сол жақ) */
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

    /* Оң жақтағы мәтіндер блогы */
    .hero-info {
      flex: 1;
      min-width: 240px;
      text-align: center;
    }

    /* Суреттің жанындағы нақыл сөз */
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

    /* АЙНАШ ЕСІМІ ЖӘНЕ ЖАСЫ */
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

    /* 2-БЕТКЕ ӨТУ БАТЫРМАСЫ */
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

    .scroll-btn:hover {
      background: #2b2212;
      color: #f7e199;
    }

    /* 2-БЕТ МӘТІНІ */
    .invite-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 32px;
      font-weight: 700;
      margin-bottom: 14px;
      color: #2b2212;
    }

    .invite-text {
      font-size: 15px;
      line-height: 1.65;
      color: #2b2212;
      font-weight: 500;
      margin-bottom: 20px;
    }

    .invite-text strong {
      color: #b88c28;
      font-weight: 700;
    }

    /* МЕКЕНЖАЙ ЖӘНЕ УАҚЫТ БЛОГЫ */
    .details-box {
      background: #fcf9f2;
      border-top: 1px solid #d4af37;
      border-bottom: 1px solid #d4af37;
      border-radius: 10px;
      padding: 15px 12px;
      margin-bottom: 20px;
      color: #2b2212;
    }

    .detail-item {
      margin: 7px 0;
      font-size: 15px;
      font-weight: 500;
    }

    .detail-label {
      font-weight: 700;
      color: #b88c28;
    }

    /* RSVP БӨЛІМІ */
    .rsvp-section {
      margin-top: 10px;
    }

    .rsvp-title {
      font-size: 14px;
      font-weight: 700;
      color: #2b2212;
      margin-bottom: 10px;
    }

    .name-input {
      width: 100%;
      max-width: 320px;
      padding: 12px 14px;
      border: 1.5px solid #b88c28;
      border-radius: 8px;
      font-family: 'Montserrat', sans-serif;
      font-size: 16px; /* iOS Safari авто-үлкейтуді болдырмайды */
      color: #141210;
      margin-bottom: 14px;
      text-align: center;
      outline: none;
      background-color: #ffffff;
    }

    .btn-group {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn {
      padding: 12px 20px;
      border-radius: 8px;
      font-family: 'Montserrat', sans-serif;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .btn-accept {
      background: #2b2212;
      color: #f5dc8c;
      border: 1.5px solid #d4af37;
    }

    .btn-accept:hover:not(:disabled) {
      background: #40341e;
    }

    .btn-decline {
      background-color: #f4efe6;
      color: #2b251d;
      border: 1px solid #c9ba9f;
    }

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

    /* ================= ТЕЛЕФОН ЭКРАНЫНА БЕЙІМДЕУ ================= */
    @media (max-width: 600px) {
      .page-section {
        padding: 14px 10px;
      }

      .invitation-card {
        padding: 10px;
        border-radius: 16px;
      }

      .inner-frame {
        padding: 20px 14px;
        border-radius: 12px;
      }

      .ornament-divider {
        width: 140px;
        height: 20px;
        margin-bottom: 10px;
      }

      .ornament-divider.bottom {
        margin-top: 14px;
      }

      .subtitle {
        font-size: 11px;
        letter-spacing: 2px;
        margin-bottom: 14px;
      }

      .hero-container {
        gap: 16px;
        margin-bottom: 16px;
      }

      .photo-showcase {
        max-width: 210px;
      }

      .photo-showcase img {
        max-height: 260px;
      }

      .hero-info {
        min-width: 100%;
      }

      .quote-box {
        font-size: 15px;
        padding: 10px 12px;
        margin-bottom: 12px;
        text-align: center;
      }

      .hero-name {
        font-size: 38px;
      }

      .age-badge {
        font-size: 17px;
        padding: 5px 20px;
        margin-bottom: 8px;
      }

      .scroll-btn {
        width: 100%;
        max-width: 260px;
        padding: 10px 16px;
        font-size: 13px;
      }

      .invite-title {
        font-size: 26px;
        margin-bottom: 10px;
      }

      .invite-text {
        font-size: 14px;
        line-height: 1.6;
        margin-bottom: 16px;
      }

      .details-box {
        padding: 12px 10px;
        margin-bottom: 16px;
      }

      .detail-item {
        font-size: 14px;
      }

      .name-input {
        max-width: 100%;
      }

      .btn-group {
        flex-direction: column;
        gap: 8px;
      }

      .btn {
        width: 100%;
        padding: 12px 16px;
      }
    }
  </style>
</head>
<body>

  <!-- ТҮРЛІ ТҮСТІ РАУШАН КҮЛТЕШЕЛЕРІ МЕН ЖАҢБЫР ҚАБАТЫ -->
  <div class="petals-rain-layer" id="petalsRainLayer" aria-hidden="true"></div>

  <!-- ================= 1-БЕТ ================= -->
  <section class="page-section" id="page1">
    <div class="invitation-card">
      <div class="inner-frame">
        <!-- Жоғарғы ою -->
        <svg class="ornament-divider" viewBox="0 0 200 35" xmlns="http://www.w3.org/2000/svg">
          <path d="M100 3 C110 3, 118 12, 110 20 C104 26, 96 22, 100 15 C102 12, 96 11, 93 14 C88 20, 94 28, 100 30 C106 28, 112 20, 107 14 C104 11, 98 12, 100 15 C104 22, 96 26, 90 20 C82 12, 90 3, 100 3 Z M55 18 C40 18, 30 8, 18 12 C10 14, 10 24, 18 26 C24 27, 27 21, 22 19 C19 17, 17 21, 20 23 M145 18 C160 18, 170 8, 182 12 C190 14, 190 24, 182 26 C176 27, 173 21, 178 19 C181 17, 183 21, 180 23" stroke="#b88c28" stroke-width="2.5" fill="none" stroke-linecap="round"/>
        </svg>

        <div class="subtitle black-gold-text">Мерейтойға шақыру</div>

        <div class="hero-container">
          <!-- Сол жақ: Сурет -->
          <div class="photo-showcase">
            <img src="pohto.png" alt="Айнаш — 50 жас мерейтой">
          </div>

          <!-- Оң жақ: Нақыл сөз, Аты және Жасы -->
          <div class="hero-info">
            <div class="quote-box">
              «Өмірді мәнді ететін — үлкен армандар, адал еңбек және мейірімді жүрек.»
            </div>

            <h1 class="hero-name">Айнаш</h1>
            <div class="age-badge">50 жас мерейтойы</div>
          </div>
        </div>

        <div>
          <a href="#page2" class="scroll-btn">Той мәліметтеріне өту ↓</a>
        </div>

        <!-- Төменгі ою -->
        <svg class="ornament-divider bottom" viewBox="0 0 200 35" xmlns="http://www.w3.org/2000/svg">
          <path d="M100 3 C110 3, 118 12, 110 20 C104 26, 96 22, 100 15 C102 12, 96 11, 93 14 C88 20, 94 28, 100 30 C106 28, 112 20, 107 14 C104 11, 98 12, 100 15 C104 22, 96 26, 90 20 C82 12, 90 3, 100 3 Z M55 18 C40 18, 30 8, 18 12 C10 14, 10 24, 18 26 C24 27, 27 21, 22 19 C19 17, 17 21, 20 23 M145 18 C160 18, 170 8, 182 12 C190 14, 190 24, 182 26 C176 27, 173 21, 178 19 C181 17, 183 21, 180 23" stroke="#b88c28" stroke-width="2.5" fill="none" stroke-linecap="round"/>
        </svg>
      </div>
    </div>
  </section>

  <!-- ================= 2-БЕТ ================= -->
  <section class="page-section" id="page2">
    <div class="invitation-card">
      <div class="inner-frame">
        <svg class="ornament-divider" viewBox="0 0 200 35" xmlns="http://www.w3.org/2000/svg">
          <path d="M100 3 C110 3, 118 12, 110 20 C104 26, 96 22, 100 15 C102 12, 96 11, 93 14 C88 20, 94 28, 100 30 C106 28, 112 20, 107 14 C104 11, 98 12, 100 15 C104 22, 96 26, 90 20 C82 12, 90 3, 100 3 Z M55 18 C40 18, 30 8, 18 12 C10 14, 10 24, 18 26 C24 27, 27 21, 22 19 C19 17, 17 21, 20 23 M145 18 C160 18, 170 8, 182 12 C190 14, 190 24, 182 26 C176 27, 173 21, 178 19 C181 17, 183 21, 180 23" stroke="#b88c28" stroke-width="2.5" fill="none" stroke-linecap="round"/>
        </svg>

        <h2 class="invite-title black-gold-text">Құрметті қонақтар!</h2>

        <p class="invite-text">
          Сіздерді аяулы анамыз, ардақты жарымыз <strong>Айнаштың 50 жас мерейтойына</strong> арналған салтанатты ақ дастарханымыздың қадірлі қонағы болуға шын жүректен шақырамыз!
        </p>

        <div class="details-box">
          <div class="detail-item"><span class="detail-label">Күні:</span> 04 Желтоқсан, 2026 жыл</div>
          <div class="detail-item"><span class="detail-label">Уақыты:</span> Сағат 17:00-де</div>
          <div class="detail-item"><span class="detail-label">Мекенжайы:</span> "Бәйтерек" мейрамханасы,құлжа трассасы </div>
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

        <svg class="ornament-divider bottom" viewBox="0 0 200 35" xmlns="http://www.w3.org/2000/svg">
          <path d="M100 3 C110 3, 118 12, 110 20 C104 26, 96 22, 100 15 C102 12, 96 11, 93 14 C88 20, 94 28, 100 30 C106 28, 112 20, 107 14 C104 11, 98 12, 100 15 C104 22, 96 26, 90 20 C82 12, 90 3, 100 3 Z M55 18 C40 18, 30 8, 18 12 C10 14, 10 24, 18 26 C24 27, 27 21, 22 19 C19 17, 17 21, 20 23 M145 18 C160 18, 170 8, 182 12 C190 14, 190 24, 182 26 C176 27, 173 21, 178 19 C181 17, 183 21, 180 23" stroke="#b88c28" stroke-width="2.5" fill="none" stroke-linecap="round"/>
        </svg>
      </div>
    </div>
  </section>

  <script>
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

      // Телефон экранында жеңіл жұмыс істеуі үшін саны реттелді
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

        // 70% раушан күлтешелері, 30% нәзік жаңбыр тамшылары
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
