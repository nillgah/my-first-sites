# my-first-sites
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Waphammer 40K — У темряві далекого майбутнього</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Exo+2:wght@400;600;800;900&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #07090e;
      --bg-card: #0e131f;
      --bg-card-hover: #141b2d;
      --neon-blue: #00d4ff;
      --neon-blue-glow: rgba(0, 212, 255, 0.45);
      --neon-yellow: #ffd700;
      --neon-yellow-glow: rgba(255, 215, 0, 0.45);
      --text-main: #eef2f7;
      --text-muted: #a3b3c6;
      --border-subtle: rgba(255, 255, 255, 0.09);
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Exo 2', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.6;
      overflow-x: hidden;
      background-image:
        radial-gradient(circle at 15% 20%, rgba(0, 212, 255, 0.08) 0%, transparent 40%),
        radial-gradient(circle at 85% 75%, rgba(255, 215, 0, 0.07) 0%, transparent 45%),
        linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 40px 40px, 40px 40px;
    }

    a:focus-visible,
    button:focus-visible {
      outline: 2px solid var(--neon-blue);
      outline-offset: 3px;
    }

    /* Навігація */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(7, 9, 14, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-container {
      max-width: 1140px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      font-weight: 900;
      font-size: 1.25rem;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      color: var(--text-main);
      text-decoration: none;
    }

    .logo span {
      background: linear-gradient(90deg, var(--neon-blue), var(--neon-yellow));
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    nav {
      display: flex;
      gap: 1.5rem;
    }

    nav a {
      color: var(--text-muted);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      transition: color 0.25s ease;
    }

    nav a:hover {
      color: var(--neon-blue);
    }

    /* Спільні контейнери та заголовки */
    section {
      max-width: 1140px;
      margin: 0 auto;
      padding: 5rem 1.5rem;
    }

    section[id] {
      scroll-margin-top: 84px;
    }

    .section-tag {
      display: inline-block;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: var(--neon-blue);
      border: 1px solid rgba(0, 212, 255, 0.35);
      background: rgba(0, 212, 255, 0.08);
      padding: 0.3rem 0.8rem;
      border-radius: 4px;
      margin-bottom: 0.8rem;
    }

    .section-title {
      font-size: clamp(1.8rem, 4vw, 2.75rem);
      font-weight: 900;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 2.5rem;
    }

    .section-title .accent {
      color: var(--neon-yellow);
      text-shadow: 0 0 20px var(--neon-yellow-glow);
    }

    /* Головний екран (Hero) */
    .hero {
      min-height: calc(100vh - 70px);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      position: relative;
      padding-top: 3rem;
      padding-bottom: 4rem;
    }

    .aquila-badge {
      width: 96px;
      height: 96px;
      margin-bottom: 1.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(255, 215, 0, 0.15) 0%, rgba(0, 212, 255, 0.05) 70%);
      border: 1px solid rgba(255, 215, 0, 0.4);
      box-shadow: 0 0 30px rgba(0, 212, 255, 0.25), inset 0 0 20px rgba(255, 215, 0, 0.2);
      animation: pulseGlow 4s infinite alternate;
    }

    @keyframes pulseGlow {
      from {
        box-shadow: 0 0 20px rgba(0, 212, 255, 0.25), inset 0 0 15px rgba(255, 215, 0, 0.15);
      }
      to {
        box-shadow: 0 0 38px rgba(255, 215, 0, 0.4), inset 0 0 25px rgba(0, 212, 255, 0.3);
      }
    }

    .hero h1 {
      font-size: clamp(2.3rem, 6vw, 4.5rem);
      font-weight: 900;
      line-height: 1.1;
      text-transform: uppercase;
      letter-spacing: 2px;
      margin-bottom: 1.25rem;
      max-width: 900px;
    }

    .hero h1 .gradient-text {
      background: linear-gradient(95deg, var(--neon-blue) 15%, var(--neon-yellow) 85%);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 18px rgba(0, 212, 255, 0.25));
    }

    .hero p {
      font-size: clamp(1.05rem, 2vw, 1.3rem);
      color: var(--text-muted);
      max-width: 680px;
      margin-bottom: 2.5rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      justify-content: center;
    }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.6rem;
      padding: 1rem 2.2rem;
      font-family: 'Exo 2', sans-serif;
      font-size: 1.05rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: #05080f;
      background: linear-gradient(135deg, var(--neon-yellow), #ffae00);
      border: none;
      border-radius: 6px;
      cursor: pointer;
      text-decoration: none;
      box-shadow: 0 0 25px var(--neon-yellow-glow);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 0 38px rgba(255, 215, 0, 0.75);
    }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.6rem;
      padding: 1rem 2rem;
      font-family: 'Exo 2', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--neon-blue);
      background: rgba(0, 212, 255, 0.06);
      border: 1px solid var(--neon-blue);
      border-radius: 6px;
      cursor: pointer;
      text-decoration: none;
      box-shadow: 0 0 15px rgba(0, 212, 255, 0.15);
      transition: all 0.2s ease;
    }

    .btn-secondary:hover {
      background: rgba(0, 212, 255, 0.16);
      box-shadow: 0 0 25px var(--neon-blue-glow);
      transform: translateY(-3px);
    }

    /* Блок «3 причини зіграти» */
    .reasons-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.75rem;
    }

    .reason-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 2rem;
      position: relative;
      overflow: hidden;
      transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .reason-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 3px;
      background: linear-gradient(90deg, var(--neon-blue), var(--neon-yellow));
    }

    .reason-card:hover {
      transform: translateY(-6px);
      background: var(--bg-card-hover);
      border-color: rgba(0, 212, 255, 0.4);
      box-shadow: 0 12px 35px rgba(0, 0, 0, 0.6), 0 0 20px rgba(0, 212, 255, 0.15);
    }

    .reason-icon {
      width: 56px;
      height: 56px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.75rem;
      margin-bottom: 1.25rem;
      background: linear-gradient(135deg, rgba(0, 212, 255, 0.15), rgba(255, 215, 0, 0.15));
      border: 1px solid rgba(255, 215, 0, 0.3);
    }

    .reason-number {
      position: absolute;
      top: 1.2rem;
      right: 1.5rem;
      font-family: 'JetBrains Mono', monospace;
      font-size: 2.2rem;
      font-weight: 700;
      color: rgba(255, 255, 255, 0.06);
      user-select: none;
    }

    .reason-card h3 {
      font-size: 1.35rem;
      font-weight: 800;
      margin-bottom: 0.75rem;
      color: var(--neon-yellow);
    }

    .reason-card p {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* Розділ із головними персонажами */
    .characters-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.75rem;
    }

    .char-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.3s ease, border-color 0.3s ease;
    }

    .char-card:hover {
      transform: translateY(-6px);
      border-color: var(--neon-yellow);
      box-shadow: 0 10px 30px rgba(255, 215, 0, 0.12);
    }

    .char-banner {
      height: 150px;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }

    .char-banner.emperor {
      background: radial-gradient(circle at center, rgba(255, 215, 0, 0.35), #0b101d 80%);
    }

    .char-banner.guilliman {
      background: radial-gradient(circle at center, rgba(0, 212, 255, 0.35), #0b101d 80%);
    }

    .char-banner.abaddon {
      background: radial-gradient(circle at center, rgba(255, 65, 108, 0.3), #0b101d 80%);
    }

    .char-banner.celestine {
      background: linear-gradient(135deg, rgba(0, 212, 255, 0.25), rgba(255, 215, 0, 0.3));
    }

    .char-avatar {
      width: 82px;
      height: 82px;
      border-radius: 50%;
      background: rgba(7, 9, 14, 0.85);
      border: 2px solid var(--neon-blue);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.3rem;
      box-shadow: 0 0 20px rgba(0, 212, 255, 0.35);
    }

    .char-body {
      padding: 1.5rem;
      flex-grow: 1;
      display: flex;
      flex-direction: column;
    }

    .char-faction {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      text-transform: uppercase;
      color: var(--neon-blue);
      margin-bottom: 0.35rem;
    }

    .char-body h3 {
      font-size: 1.3rem;
      font-weight: 800;
      margin-bottom: 0.6rem;
    }

    .char-body p {
      color: var(--text-muted);
      font-size: 0.94rem;
      margin-bottom: 1.2rem;
      flex-grow: 1;
    }

    .char-stats {
      display: flex;
      justify-content: space-between;
      gap: 0.5rem;
      flex-wrap: wrap;
      padding-top: 0.9rem;
      border-top: 1px solid var(--border-subtle);
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.8rem;
      color: var(--neon-yellow);
    }

    /* Інтерактивний блок цитат */
    .quote-section {
      padding-bottom: 6rem;
    }

    .quote-box {
      background: linear-gradient(145deg, #0d1424, #090d16);
      border: 1px solid rgba(0, 212, 255, 0.35);
      border-radius: 16px;
      padding: 3rem 2rem;
      text-align: center;
      position: relative;
      box-shadow: 0 0 40px rgba(0, 212, 255, 0.1), inset 0 0 30px rgba(255, 215, 0, 0.04);
    }

    .quote-mark {
      font-size: 3.5rem;
      line-height: 1;
      color: var(--neon-yellow);
      opacity: 0.65;
      margin-bottom: 0.5rem;
      font-family: Georgia, serif;
    }

    .quote-text {
      font-size: clamp(1.2rem, 2.8vw, 1.75rem);
      font-weight: 700;
      font-style: italic;
      max-width: 780px;
      margin: 0 auto 1.25rem;
      padding: 0.25rem 0;
      transition: opacity 0.22s ease, transform 0.22s ease;
    }

    .quote-text.fade {
      opacity: 0;
      transform: translateY(8px);
    }

    .quote-author {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.95rem;
      color: var(--neon-blue);
      margin-bottom: 2rem;
      letter-spacing: 1px;
      transition: opacity 0.22s ease;
    }

    .quote-author.fade {
      opacity: 0;
    }

    /* Футер */
    footer {
      border-top: 1px solid var(--border-subtle);
      text-align: center;
      padding: 2rem 1.5rem;
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    footer span {
      color: var(--neon-yellow);
    }

    /* Адаптивність під телефон */
    @media (max-width: 640px) {
      .nav-container {
        flex-direction: column;
        gap: 0.75rem;
      }

      nav {
        gap: 1rem;
        font-size: 0.88rem;
      }

      section {
        padding: 3.5rem 1.1rem;
      }

      section[id] {
        scroll-margin-top: 105px;
      }

      .hero {
        min-height: auto;
        padding-top: 2.5rem;
      }

      .btn-primary,
      .btn-secondary {
        width: 100%;
      }

      .quote-box {
        padding: 2rem 1.25rem;
      }
    }
  </style>
</head>
<body>

  <!-- Навігація -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="url(#gradLogo)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <defs>
            <linearGradient id="gradLogo" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#00d4ff" />
              <stop offset="100%" stop-color="#ffd700" />
            </linearGradient>
          </defs>
          <path d="M12 2L2 7l10 5 10-5-10-5z"/>
          <path d="M2 17l10 5 10-5"/>
          <path d="M2 12l10 5 10-5"/>
        </svg>
        <span>WAPHAMMER 40K</span>
      </a>
      <nav aria-label="Основна навігація">
        <a href="#reasons">3 Причини</a>
        <a href="#characters">Персонажі</a>
        <a href="#quotes">Цитати</a>
      </nav>
    </div>
  </header>

  <!-- Головний екран -->
  <section class="hero">
    <div class="aquila-badge" aria-hidden="true">
      <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="#ffd700" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
        <path d="M12 8v8" stroke="#00d4ff"/>
        <path d="M8 12h8" stroke="#00d4ff"/>
      </svg>
    </div>
    <span class="section-tag">41-ше тисячоліття • Гриммдарк</span>
    <h1>У темряві далекого майбутнього є <span class="gradient-text">лише війна</span></h1>
    <p>
      Поринь у легендарний науково-фантастичний всесвіт Waphammer 40K: епічні битви космічного десанту, давні боги Хаосу, величні зоряні імперії та безкомпромісна тактика.
    </p>
    <div class="hero-actions">
      <a href="#reasons" class="btn-primary">⚔️ Вступити в бій</a>
      <a href="#quotes" class="btn-secondary">📜 Кодекс цитат</a>
    </div>
  </section>

  <!-- Блок «3 причини зіграти» -->
  <section id="reasons">
    <span class="section-tag">Брифінг новобранця</span>
    <h2 class="section-title">3 причини <span class="accent">зіграти</span></h2>

    <div class="reasons-grid">
      <article class="reason-card">
        <span class="reason-number" aria-hidden="true">01</span>
        <div class="reason-icon" aria-hidden="true">🌌</div>
        <h3>Безмежний епічний лор</h3>
        <p>
          Понад три десятиліття історій: сотні книг, галактичні хрестові походи, зради примархів і таємниці древніх ксеносів, які затягують із першої хвилини.
        </p>
      </article>

      <article class="reason-card">
        <span class="reason-number" aria-hidden="true">02</span>
        <div class="reason-icon" aria-hidden="true">🧠</div>
        <h3>Глибока тактика і драйв</h3>
        <p>
          Кожен хід вирішує долю сектору. Комбінуй унікальні здібності фракцій, плануй флангові удари та перемагай навіть тоді, коли шанси здаються нульовими.
        </p>
      </article>

      <article class="reason-card">
        <span class="reason-number" aria-hidden="true">03</span>
        <div class="reason-icon" aria-hidden="true">🛡️</div>
        <h3>Харизматичні фракції</h3>
        <p>
          Від незламних Ультрамаринів і техножерців Марса до нестримних Орків та безсмертних Некронів — кожна армія має власний стиль, естетику й філософію.
        </p>
      </article>
    </div>
  </section>

  <!-- Розділ із головними персонажами -->
  <section id="characters">
    <span class="section-tag">Легенди Галактики</span>
    <h2 class="section-title">Головні <span class="accent">персонажі</span></h2>

    <div class="characters-grid">
      <article class="char-card">
        <div class="char-banner emperor">
          <div class="char-avatar" aria-hidden="true">👑</div>
        </div>
        <div class="char-body">
          <span class="char-faction">Імперіум Людства</span>
          <h3>Імператор Людства</h3>
          <p>
            Безсмертний володар людської раси, прикутий до Золотого Трону на Террі. Його психічний маяк Астрономікон освітлює шлях кораблям крізь бурі Варпу.
          </p>
          <div class="char-stats">
            <span>СИЛА: ∞</span>
            <span>КЛАС: ПСАЙКЕР</span>
          </div>
        </div>
      </article>

      <article class="char-card">
        <div class="char-banner guilliman">
          <div class="char-avatar" aria-hidden="true">⚔️</div>
        </div>
        <div class="char-body">
          <span class="char-faction">Ультрамарини</span>
          <h3>Робаут Ґілліман</h3>
          <p>
            Воскреслий примарх XIII легіону, геніальний стратег і автор «Кодексу Астартес». Веде Нездоланний Хрестовий Похід, щоб врятувати розколотий Імперіум.
          </p>
          <div class="char-stats">
            <span>ТАКТИКА: 10/10</span>
            <span>РАНГ: ПРИМАРХ</span>
          </div>
        </div>
      </article>

      <article class="char-card">
        <div class="char-banner abaddon">
          <div class="char-avatar" aria-hidden="true">🔥</div>
        </div>
        <div class="char-body">
          <span class="char-faction">Чорний Легіон</span>
          <h3>Абаддон Руйнівник</h3>
          <p>
            Воїтель Хаосу, володар демонічного меча Драк’нієн та Кігтя Гора. Очолює Чорні Хрестові Походи з єдиною метою — скинути Імператора з трону.
          </p>
          <div class="char-stats">
            <span>ЛЮТЬ: 10/10</span>
            <span>РАНГ: ВОЇТЕЛЬ</span>
          </div>
        </div>
      </article>

      <article class="char-card">
        <div class="char-banner celestine">
          <div class="char-avatar" aria-hidden="true">🪽</div>
        </div>
        <div class="char-body">
          <span class="char-faction">Адепта Сорорітас</span>
          <h3>Свята Целестина</h3>
          <p>
            Жива Свята, що з’являється на найкривавіших полях битв у сяйві золотих крил. Її вогняний клинок спопеляє ворогів віри та дарує надію захисникам.
          </p>
          <div class="char-stats">
            <span>ВІРА: 10/10</span>
            <span>РАНГ: СВЯТА</span>
          </div>
        </div>
      </article>
    </div>
  </section>

  <!-- Інтерактивний блок цитат -->
  <section id="quotes" class="quote-section">
    <span class="section-tag">Вокс-передача</span>
    <h2 class="section-title">Мудрість <span class="accent">41-го тисячоліття</span></h2>

    <div class="quote-box">
      <div class="quote-mark" aria-hidden="true">“</div>
      <p id="quoteText" class="quote-text" aria-live="polite">
        У темряві далекого майбутнього є лише війна.
      </p>
      <div id="quoteAuthor" class="quote-author">
        — Літописи Імперіуму
      </div>
      <button id="newQuoteBtn" class="btn-primary" type="button">
        ⚡ Випадкова цитата з гри
      </button>
    </div>
  </section>

  <!-- Футер -->
  <footer>
    <p>Фан-сторінка всесвіту <span>Waphammer 40K</span> • За Імператора та свободу галактики! 🇺🇦</p>
  </footer>

  <script>
    const quotes = [
      {
        text: "У темряві далекого майбутнього є лише війна.",
        author: "— Літописи Імперіуму"
      },
      {
        text: "Краще померти за Імператора, ніж жити заради самого себе.",
        author: "— Девіз Космодесанту"
      },
      {
        text: "Надія — це перший крок на шляху до розчарування.",
        author: "— Бібліарій Ісадор"
      },
      {
        text: "Ми — янголи смерті Імператора, і ми не знаємо страху!",
        author: "— Бойовий клич Адептус Астартес"
      },
      {
        text: "Кров для Бога Крові! Черепи для Трону Черепів!",
        author: "— Берсерки Кхорна"
      },
      {
        text: "Пізнання — це сила, бережи його.",
        author: "— Криваві Ворони"
      },
      {
        text: "Навіть у смерті я все ще служу.",
        author: "— Дредноут Космодесанту"
      },
      {
        text: "WAAAGH! Якщо танк пофарбувати в червоний — він поїде швидше!",
        author: "— Ороча народна мудрість"
      },
      {
        text: "Плоть слабка, але воля сталі — вічна.",
        author: "— Кредо Адептус Механікус"
      }
    ];

    const quoteTextEl = document.getElementById("quoteText");
    const quoteAuthorEl = document.getElementById("quoteAuthor");
    const newQuoteBtn = document.getElementById("newQuoteBtn");

    let currentIndex = 0;
    let quoteTimeout = null;

    newQuoteBtn.addEventListener("click", () => {
      if (quotes.length === 0) return;

      let nextIndex = currentIndex;
      if (quotes.length > 1) {
        while (nextIndex === currentIndex) {
          nextIndex = Math.floor(Math.random() * quotes.length);
        }
      }

      currentIndex = nextIndex;

      if (quoteTimeout) {
        clearTimeout(quoteTimeout);
      }

      quoteTextEl.classList.add("fade");
      quoteAuthorEl.classList.add("fade");

      quoteTimeout = setTimeout(() => {
        quoteTextEl.textContent = quotes[currentIndex].text;
        quoteAuthorEl.textContent = quotes[currentIndex].author;
        quoteTextEl.classList.remove("fade");
        quoteAuthorEl.classList.remove("fade");
      }, 220);
    });
  </script>
</body>
</html>
