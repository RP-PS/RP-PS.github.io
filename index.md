---
layout: default
title: Главная страница
hide_toc: true
---

<style>
  .rpps-hero {
    background-color: #161616;
    margin: -40px -40px 0 -40px;
    padding: 45px 40px;
    border-radius: 8px 8px 0 0;
    border-bottom: 1.5px solid rgb(93, 92, 92);
  }

  .rpps-badge {
    display: inline-block;
    background: rgba(38, 150, 38, 0.2);
    border: 1px solid #269626;
    color: #f9e105;
    font-size: 13px;
    font-weight: 700;
    padding: 4px 12px;
    border-radius: 20px;
    margin-bottom: 14px;
    margin-right: 6px;
    letter-spacing: 1px;
  }

  .rpps-hero-title {
    color: #f9e105;
    font-size: 32px;
    font-weight: 700;
    margin: 0 0 10px 0;
    text-shadow: 1px 1px 2px #000;
  }

  .rpps-hero-desc {
    color: rgb(220, 220, 220);
    font-size: 16px;
    max-width: 650px;
    margin: 0 0 24px 0;
    line-height: 1.55;
  }

  .rpps-btn-group {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
  }

  .rpps-btn {
    background-color: #269626;
    color: #fff !important;
    border: none;
    padding: 10px 24px;
    border-radius: 6px;
    font-family: "Century-Gothic", sans-serif;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    text-shadow: 0.5px 0.5px 0.5px #000;
    transition: background-color 0.2s;
    display: inline-block;
  }

  .rpps-btn:hover {
    background-color: rgb(28, 114, 28);
  }

  .rpps-btn-outline {
    background-color: rgb(35, 35, 35);
    border: 1px solid rgb(93, 92, 92);
  }

  .rpps-btn-outline:hover {
    border-color: #269626;
  }

  .rpps-section {
    margin-top: 45px;
  }

  .rpps-section-title {
    color: #f9e105;
    font-size: 22px;
    margin: 0 0 18px 0;
  }

  /* Галерея / Слайдер */
  .rpps-gallery {
    position: relative;
    height: 400px;
    border-radius: 8px;
    overflow: hidden;
    background-color: #161616;
    border: 1px solid rgb(93, 92, 92);
    margin: 0 0 14px 0;
  }

  .rpps-slide {
    position: absolute;
    inset: 0;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s ease-in-out;
  }

  .rpps-slide.active {
    opacity: 1;
    pointer-events: auto;
  }

  .rpps-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    cursor: zoom-in;
  }

  .rpps-caption {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 12px 20px;
    background: rgba(16, 16, 16, 0.85);
    color: #eee;
    font-size: 14px;
    border-top: 1px solid rgba(93, 92, 92, 0.5);
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
  }

  .rpps-date {
    color: #999;
    font-size: 13px;
    white-space: nowrap;
  }

  .rpps-album-note {
    text-align: center;
    font-size: 14px;
    color: #bbb;
    margin: 0;
  }

  .rpps-arrow {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 3;
    background: rgba(22, 22, 22, 0.8);
    color: #fff;
    border: 1px solid rgb(93, 92, 92);
    width: 38px;
    height: 38px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 16px;
    transition: border-color 0.2s, background 0.2s;
  }

  .rpps-arrow:hover {
    border-color: #269626;
    background: #161616;
  }

  .rpps-prev { left: 15px; }
  .rpps-next { right: 15px; }

  /* Сетки карточек */
  .rpps-features,
  .rpps-steps {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 18px;
  }

  .rpps-card,
  .rpps-step-card {
    background-color: #161616;
    border: 1px solid rgb(93, 92, 92);
    border-radius: 8px;
    padding: 22px;
  }

  .rpps-card-title {
    color: #269626;
    font-size: 18px;
    font-weight: 700;
    margin: 0 0 8px 0;
  }

  .rpps-card-text {
    color: #bbb;
    font-size: 14px;
    line-height: 1.55;
    margin: 0;
  }

  .rpps-step-num {
    display: inline-block;
    background-color: #269626;
    color: #fff;
    font-weight: 700;
    font-size: 13px;
    padding: 2px 10px;
    border-radius: 12px;
    margin-bottom: 10px;
  }

  .rpps-lightbox {
    position: fixed;
    inset: 0;
    background: rgba(10, 10, 10, 0.9);
    z-index: 2000;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
    cursor: zoom-out;
  }

  .rpps-lightbox.open {
    opacity: 1;
    pointer-events: auto;
  }

  .rpps-lightbox img {
    max-width: 92vw;
    max-height: 82vh;
    border-radius: 8px;
    border: 1.5px solid rgb(93, 92, 92);
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.8);
  }

  .rpps-lightbox-caption {
    color: #eee;
    font-size: 15px;
    margin-top: 12px;
    text-align: center;
  }

  .rpps-cta-box {
    background-color: #161616;
    border: 1.5px solid #269626;
    border-radius: 8px;
    padding: 28px 32px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    flex-wrap: wrap;
  }

  .rpps-cta-title {
    color: #f9e105;
    font-size: 20px;
    font-weight: 700;
    margin: 0 0 6px 0;
  }

  .rpps-cta-text {
    color: rgb(220, 220, 220);
    font-size: 15px;
    margin: 0;
    max-width: 540px;
    line-height: 1.5;
  }

  @media (max-width: 1024px) {
    .rpps-hero {
      margin: -20px -20px 0 -20px;
      padding: 30px 20px;
    }
    .rpps-hero-title { font-size: 24px; }
    .rpps-gallery { height: 260px; }
    .rpps-section { margin-top: 36px; }
  }
</style>

<!-- 1. Hero -->
<div class="rpps-hero">
  <div class="rpps-badge">ЖИВЕТ С 2016 ГОДА</div>
  <div class="rpps-badge">ACE</div>
  <div class="rpps-badge">JMod</div>
  <div class="rpps-badge">Wire</div>
  <h1 class="rpps-hero-title">Добро пожаловать на RP-PS</h1>
  <p class="rpps-hero-desc">
    Здесь мы всегда рады тем, кто решил заинтересоваться нашим сервером.
  </p>
  <div class="rpps-btn-group">
    <a href="steam://connect/play.gmrpps.ru:27015" class="rpps-btn">Подключиться</a>
    <button class="rpps-btn rpps-btn-outline" id="copyIpBtn" onclick="copyIP()">Скопировать IP</button>
  </div>
</div>

<!-- 2. О сервере -->
<section class="rpps-section">
  <h2 class="rpps-section-title" style="text-align: center;">О сервере</h2>
  <p>
    <strong>RP-PS</strong> — сервер, который существует аж с 2016 года. За это время вокруг проекта собралось немало лора: десятки крупных событий, сменившиеся эпохи, конфликты и громкие истории, которые до сих пор вспоминают олды.
  </p>
  <p>
    Возможно, и ты сможешь повлиять на жизнь сервера — даже косвенно, просто играя в своё удовольствие: строить, воевать с другими игроками, общаться и предлагать свои идеи.
  </p>
  <p>
    Перед началом игры обязательно загляни в раздел <a href="/rules" style="color: #269626; text-decoration: underline;">Правила</a>. 
    Например, тебя не поймут, если ты будешь крашить сервер или мешать игрокам строить.
  </p>
</section>

<!-- 3. Скриншоты -->
<section class="rpps-section">
  <h2 class="rpps-section-title" style="text-align: center;">Скриншоты с сервера</h2>
  <div class="rpps-gallery">
    {% for item in site.data.gallery %}
    <div class="rpps-slide{% if forloop.first %} active{% endif %}">
      <img src="{{ item.image }}"{% unless forloop.first %} loading="lazy"{% endunless %} alt="{{ item.caption }}">
      <div class="rpps-caption">
        <span>{{ item.caption }}</span>
        <span class="rpps-date">{{ item.date }}</span>
      </div>
    </div>
    {% endfor %}
    <button class="rpps-arrow rpps-prev" onclick="moveSlide(-1)" aria-label="Назад">&#10094;</button>
    <button class="rpps-arrow rpps-next" onclick="moveSlide(1)" aria-label="Вперёд">&#10095;</button>
  </div>
  <p class="rpps-album-note">
    Больше скриншотов и памятных кадров с сервера можно посмотреть <a href="https://photos.google.com/share/AF1QipPDYYMogl71OQfZueCPeBd2NHvbCbmiM2NUQ80f2jeJfoYZPsHdS85bw5Gewp5mvg?key=a0M0WkNZT3ZvWlBrWGZBQXo4NmptLW9yMDd0ZTdn" target="_blank" rel="noopener noreferrer" style="color: #269626; text-decoration: underline;">в общем альбоме</a>.
  </p>
</section>

<!-- 4. Наши фишки -->
<section class="rpps-section">
  <h2 class="rpps-section-title" style="text-align: center;">Наши фишки</h2>
  <div class="rpps-features">
    <div class="rpps-card">
      <div class="rpps-card-title">Проверено временем</div>
      <p class="rpps-card-text">
        За десять лет бывало всякое — от заморозок до нулевого онлайна. Но RP-PS не сдался, и в декабре 2026 года сервер снова собрал свой прайм-онлайн.
      </p>
    </div>
    <div class="rpps-card">
      <div class="rpps-card-title">Wiremod и ACE</div>
      <p class="rpps-card-text">
        Широкие возможности для строительства: автоматизация баз, системы защиты и кастомная боевая техника по честным правилам.
      </p>
    </div>
    <div class="rpps-card">
      <div class="rpps-card-title">Самописные обновления</div>
      <p class="rpps-card-text">
        Сергей и Тимофей регулярно выкатывают самописные обновления и стараются делать сервер лучше с каждым патчем.
      </p>
    </div>
    <div class="rpps-card">
      <div class="rpps-card-title">Своя атмосфера</div>
      <p class="rpps-card-text">
        Дружелюбное комьюнити, где можно спокойно поковыряться в схемах, пообщаться с олдами и предложить свои идеи.
      </p>
    </div>
    <div class="rpps-card">
      <div class="rpps-card-title">Discord</div>
      <p class="rpps-card-text">
        Основное общение проходит на нашем <a href="https://discord.gg/8jp9FdFkhW" target="_blank" rel="noopener noreferrer" style="color: #269626; text-decoration: underline;">Discord-сервере</a>. Там же работает бот, который синхронизирует игровой чат и события с каналами.
      </p>
    </div>
    <div class="rpps-card">
      <div class="rpps-card-title">Свой JMod</div>
      <p class="rpps-card-text">
        Мы доработали JMod — так, например, можно продавать ресурсы за внутриигровую валюту, а нужное снаряжение и предметы — покупать через ZetCoin Shop.
      </p>
    </div>
  </div>
</section>

<!-- 5. Как начать играть -->
<section class="rpps-section">
  <h2 class="rpps-section-title" style="text-align: center;">Как начать играть</h2>
  <div class="rpps-steps">
    <div class="rpps-step-card">
      <div class="rpps-step-num">Шаг 1</div>
      <div class="rpps-card-title">Скачай контент</div>
      <p class="rpps-card-text">
        Подпишись на нашу <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3257049572" target="_blank" rel="noopener noreferrer" style="color: #269626; text-decoration: underline;">коллекцию в Steam Workshop</a>, чтобы не бегать среди розовых текстур и надписей ERROR.
      </p>
    </div>

    <div class="rpps-step-card">
      <div class="rpps-step-num">Шаг 2</div>
      <div class="rpps-card-title">Изучи правила</div>
      <p class="rpps-card-text">
        Загляни в раздел <a href="/rules" style="color: #269626; text-decoration: underline;">Правила</a> — это займёт пару минут и спасёт от случайных банов в первый же вечер.
      </p>
    </div>

    <div class="rpps-step-card">
      <div class="rpps-step-num">Шаг 3</div>
      <div class="rpps-card-title">Залетай на сервер</div>
      <p class="rpps-card-text">
        <a href="#top" onclick="window.scrollTo({top: 0, behavior: 'smooth'}); return false;" style="color: #269626; text-decoration: underline;">Вернись наверх</a> и нажми «Подключиться» или вставь IP в консоль Garry's Mod через клавишу <code>~</code>.
      </p>
    </div>

  </div>
</section>

<!-- 6. Финальный блок Discord -->
<section class="rpps-section">
  <div class="rpps-cta-box">
    <div>
      <div class="rpps-cta-title">Остались вопросы или ищешь команду?</div>
      <p class="rpps-cta-text">
        Заходи в наш Discord — там можно найти напарников для постройки базы, следить за новостями проекта и пообщаться с Сергеем, Тимофеем, Костей и другими игроками.
      </p>
	  <p class="rpps-cta-text" style="margin-top: 8px; font-size: 13px; color: #999;">
		Для полного доступа необходимо синхронизироваться — инструкция есть в канале <span style="color: #269626; font-weight: 700;">#синхронизация</span>.
	  </p>
    </div>
    <a href="https://discord.gg/8jp9FdFkhW" target="_blank" rel="noopener noreferrer" class="rpps-btn">Перейти в Discord</a>
  </div>
</section>

<!-- Лайтбокс для увеличения фото -->
<div class="rpps-lightbox" id="rppsLightbox" onclick="closeLightbox()">
  <img id="rppsLightboxImg" src="" alt="">
  <div class="rpps-lightbox-caption" id="rppsLightboxCaption"></div>
</div>

<script>
  const slides = document.querySelectorAll('.rpps-slide');
  let currentSlide = 0;

  function showSlide(index) {
    slides[currentSlide].classList.remove('active');
    currentSlide = (index + slides.length) % slides.length;
    slides[currentSlide].classList.add('active');
  }

  let slideTimer = setInterval(() => showSlide(currentSlide + 1), 5000);

  function moveSlide(step) {
    showSlide(currentSlide + step);
    clearInterval(slideTimer);
    slideTimer = setInterval(() => showSlide(currentSlide + 1), 5000);
  }

  function copyIP() {
    navigator.clipboard.writeText('connect play.gmrpps.ru:27015');
    const btn = document.getElementById('copyIpBtn');
    btn.textContent = 'IP скопирован!';
    setTimeout(() => {
      btn.textContent = 'Скопировать IP';
    }, 2000);
  }

  const lightbox = document.getElementById('rppsLightbox');
  const lightboxImg = document.getElementById('rppsLightboxImg');
  const lightboxCaption = document.getElementById('rppsLightboxCaption');

  document.querySelectorAll('.rpps-slide img').forEach(img => {
    img.addEventListener('click', () => {
      const slide = img.closest('.rpps-slide');
      const title = slide.querySelector('.rpps-caption span:first-child').textContent;
      const date = slide.querySelector('.rpps-date').textContent;

      lightboxImg.src = img.src;
      lightboxCaption.textContent = `${title} (${date})`;
      lightbox.classList.add('open');
      clearInterval(slideTimer);
    });
  });

  function closeLightbox() {
    lightbox.classList.remove('open');
    slideTimer = setInterval(() => showSlide(currentSlide + 1), 5000);
  }

  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && lightbox.classList.contains('open')) {
      closeLightbox();
    }
  });
</script>
