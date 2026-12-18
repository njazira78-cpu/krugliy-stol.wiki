Welcome to the krugliy-stol wiki!
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IT CONNECT — Диалог между обучением и IT-рынком</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    :root {
      --navy-dark: #06283d;
      --navy-main: #0c3b59;
      --gold: #e5a918;
      --gold-soft: rgba(229, 169, 24, 0.16);
      --bg-page: #f3f6f9;
      --surface: #ffffff;
      --text-main: #0f293a;
      --text-muted: #5c7285;
      --border-soft: #e2e8f0;
      --shadow-card: 0 10px 28px rgba(12, 59, 89, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.55;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Hero */
    .hero {
      background: linear-gradient(135deg, var(--navy-dark) 0%, var(--navy-main) 100%);
      color: #ffffff;
      padding: 64px 20px 104px;
      text-align: center;
    }

    .hero-eyebrow {
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 14px;
    }

    .hero h1 {
      font-size: clamp(28px, 4.5vw, 46px);
      font-weight: 800;
      line-height: 1.18;
      max-width: 820px;
      margin: 0 auto 18px;
    }

    .hero p {
      font-size: clamp(15px, 2vw, 18px);
      color: #d8e5ee;
      max-width: 720px;
      margin: 0 auto;
    }

    /* Info Cards */
    .info-cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      margin-top: -56px;
      margin-bottom: 56px;
    }

    .info-card {
      background: var(--surface);
      border-radius: 18px;
      padding: 28px 24px;
      text-align: center;
      box-shadow: var(--shadow-card);
      border-bottom: 3px solid var(--gold);
    }

    .info-card i {
      font-size: 28px;
      color: var(--navy-main);
      margin-bottom: 14px;
    }

    .info-card h2 {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 8px;
      color: var(--text-main);
    }

    .info-card p {
      font-size: 14px;
      color: var(--text-muted);
    }

    /* Section Headings */
    section {
      margin-bottom: 56px;
    }

    .section-title {
      font-size: clamp(22px, 3vw, 28px);
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 24px;
      position: relative;
      display: inline-block;
    }

    .section-title::after {
      content: "";
      display: block;
      width: 54px;
      height: 4px;
      background: var(--gold);
      border-radius: 2px;
      margin-top: 8px;
    }

    /* Program Table */
    .table-wrap {
      background: var(--surface);
      border-radius: 18px;
      overflow-x: auto;
      box-shadow: var(--shadow-card);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 720px;
    }

    thead th {
      background: var(--navy-main);
      color: #ffffff;
      font-weight: 700;
      font-size: 15px;
      text-align: left;
      padding: 18px 22px;
    }

    tbody tr {
      border-bottom: 1px solid var(--border-soft);
    }

    tbody tr:last-child {
      border-bottom: none;
    }

    tbody td {
      padding: 22px;
      vertical-align: top;
      font-size: 14px;
    }

    .time-badge {
      display: inline-block;
      background: #e6eef5;
      color: var(--navy-main);
      font-weight: 700;
      font-size: 13px;
      padding: 8px 12px;
      border-radius: 12px;
      white-space: nowrap;
    }

    .topic-title {
      font-weight: 700;
      font-size: 15px;
      color: var(--text-main);
    }

    .accent-item {
      border-left: 3px solid var(--gold);
      padding-left: 12px;
      margin-bottom: 14px;
    }

    .accent-item:last-child {
      margin-bottom: 0;
    }

    .accent-speaker {
      font-weight: 700;
      color: var(--text-main);
      margin-right: 6px;
    }

    .accent-desc {
      color: #1d6fa5;
    }

    /* Speakers Grid */
    .speakers-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .speaker-card {
      background: var(--surface);
      border-radius: 16px;
      padding: 24px;
      box-shadow: var(--shadow-card);
    }

    .speaker-name {
      font-size: 18px;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 6px;
    }

    .speaker-role {
      font-size: 12px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: #c88a04;
      margin-bottom: 14px;
    }

    .speaker-bio {
      font-size: 14px;
      color: var(--text-muted);
    }

    /* Checklist */
    .checklist-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 24px;
    }

    .checklist-header i {
      font-size: 24px;
      color: var(--navy-main);
    }

    .checklist-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
      margin-bottom: 18px;
    }

    .check-pill {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: 999px;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      gap: 14px;
      box-shadow: 0 4px 14px rgba(12, 59, 89, 0.04);
      font-size: 14px;
      font-weight: 600;
      color: var(--text-main);
    }

    .check-icon {
      width: 24px;
      height: 24px;
      min-width: 24px;
      border-radius: 50%;
      background: var(--gold);
      color: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
    }

    .summary-bar {
      background: #e9eff5;
      border-radius: 14px;
      padding: 14px 20px;
      font-size: 14px;
      color: var(--text-main);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .summary-bar i {
      color: var(--gold);
      font-size: 16px;
    }

    @media (max-width: 900px) {
      .info-cards,
      .speakers-grid {
        grid-template-columns: 1fr;
      }
      .checklist-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <header class="hero">
    <div class="hero-eyebrow">IT CONNECT: КОЛЛЕДЖ И ИНДУСТРИЯ</div>
    <h1>Диалог между обучением и IT-рынком</h1>
    <p>Реальные требования, стажировки, карьерные лифты — встреча студентов 3 курса с лидерами IT-компаний Казахстана</p>
  </header>

  <main class="container">
    <section class="info-cards">
      <div class="info-card">
        <i class="fa-regular fa-calendar"></i>
        <h2>Дата и время</h2>
        <p>15 мая 2026 года<br>14:00 – 15:00</p>
      </div>
      <div class="info-card">
        <i class="fa-solid fa-laptop-code"></i>
        <h2>Формат</h2>
        <p>Живой диалог, аналитика рынка и нетворкинг</p>
      </div>
      <div class="info-card">
        <i class="fa-solid fa-users"></i>
        <h2>Для кого</h2>
        <p>Студенты 3 курса, IT-специалисты, педагоги</p>
      </div>
    </section>

    <section>
      <h2 class="section-title">Программа круглого стола</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width: 14%;">Время</th>
              <th style="width: 28%;">Блок / Тема</th>
              <th style="width: 58%;">Спикеры и ключевые акценты</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><span class="time-badge">14:00-<br>14:10</span></td>
              <td><div class="topic-title">Открытие + аналитика рынка</div></td>
              <td>
                <div class="accent-item">
                  <span class="accent-speaker">Приветствие организаторов</span>
                  <span class="accent-desc">Тренды найма 2026: AI, DevOps, Mobile, Security — кого ищет индустрия прямо сейчас.</span>
                </div>
              </td>
            </tr>
            <tr>
              <td><span class="time-badge">14:10-<br>14:25</span></td>
              <td><div class="topic-title">Блок I: Требования к молодым специалистам</div></td>
              <td>
                <div class="accent-item">
                  <span class="accent-speaker">Рудаков А.В. (DEMETRA-SYSTEMS)</span>
                  <span class="accent-desc">Hard Skills «на входе»: базовый стек vs специализация, AI-инструменты (Copilot) как стандарт</span>
                </div>
                <div class="accent-item">
                  <span class="accent-speaker">Карабалиев Е.Н. (BCCHUB)</span>
                  <span class="accent-desc">Аналитическое мышление: почему код — лишь 30% работы. Soft skills и работа в распределённых командах.</span>
                </div>
                <div class="accent-item">
                  <span class="accent-speaker">Папыкин В.К. (MIRAI)</span>
                  <span class="accent-desc">Ожидания по портфолио: GitHub, Open Source, пет-проекты — что реально проверяют.</span>
                </div>
              </td>
            </tr>
            <tr>
              <td><span class="time-badge">14:25-<br>14:40</span></td>
              <td><div class="topic-title">Блок II: Стажировки и карьерный лифт</div></td>
              <td>
                <div class="accent-item">
                  <span class="accent-speaker">Сагайдак А.Н. (MIRAI DEVELOPMENT)</span>
                  <span class="accent-desc">Тренды будущего на 2-3 года: как строить карьеру и попасть в оплачиваемые стажировки.</span>
                </div>
                <div class="accent-item">
                  <span class="accent-speaker">Кенжалин Қ.Қ. (AKE Group)</span>
                  <span class="accent-desc">Практическая ценность стажера для бизнеса: механика отбора, менторство и рост до Junior+ за год.</span>
                </div>
                <div class="accent-item">
                  <span class="accent-speaker">Кадирова А.А. (PTC Деко)</span>
                  <span class="accent-desc">Корпоративная культура и возможности в крупных холдингах: как встроить студента без потери темпа.</span>
                </div>
              </td>
            </tr>
            <tr>
              <td><span class="time-badge">14:40-<br>14:50</span></td>
              <td><div class="topic-title">Резюме: чек-лист студента IT</div></td>
              <td>
                <div class="accent-item">
                  <span class="accent-speaker">Модерация + все спикеры</span>
                  <span class="accent-desc">Формирование согласованного списка навыков, условий и «дорожной карты» от стажера до Junior+.</span>
                </div>
              </td>
            </tr>
            <tr>
              <td><span class="time-badge">14:50-<br>15:00</span></td>
              <td><div class="topic-title">Заключение и нетворкинг</div></td>
              <td>
                <div class="accent-item">
                  <span class="accent-speaker">Неформальное общение, ответы на вопросы</span>
                  <span class="accent-desc">Живой диалог между студентами и IT-лидерами.</span>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <section>
      <h2 class="section-title">Ключевые спикеры и их экспертиза</h2>
      <div class="speakers-grid">
        <article class="speaker-card">
          <div class="speaker-name">Рудаков Андрей</div>
          <div class="speaker-role">DEMETRA-SYSTEMS, директор</div>
          <p class="speaker-bio">Управление системными процессами, ответственность лидера, стандарты качества в разработке.</p>
        </article>
        <article class="speaker-card">
          <div class="speaker-name">Сагайдак Александр</div>
          <div class="speaker-role">MIRAI DEVELOPMENT, директор</div>
          <p class="speaker-bio">Тренды будущего, видение индустрии на 2-3 года, как не выпасть из рынка.</p>
        </article>
        <article class="speaker-card">
          <div class="speaker-name">Папыкин Виктор</div>
          <div class="speaker-role">MIRAI DEVELOPMENT, технический директор</div>
          <p class="speaker-bio">Технические нюансы: требования к коду, AI-тулзы (Copilot, ChatGPT в девелопменте).</p>
        </article>
        <article class="speaker-card">
          <div class="speaker-name">Кенжалин Қайсар</div>
          <div class="speaker-role">AKE Group, директор</div>
          <p class="speaker-bio">Практическая ценность стажера: как быстро влиться в бизнес-процессы.</p>
        </article>
        <article class="speaker-card">
          <div class="speaker-name">Кадирова Алиям</div>
          <div class="speaker-role">АО «PTC Деко», представитель</div>
          <p class="speaker-bio">Корпоративная культура, крупные холдинги и вертикаль роста.</p>
        </article>
        <article class="speaker-card">
          <div class="speaker-name">Карабалиев Ерлан</div>
          <div class="speaker-role">BCCHUB, ведущий аналитик</div>
          <p class="speaker-bio">Аналитическое мышление, soft skills, данные вместо догадок.</p>
        </article>
      </div>
    </section>

    <section>
      <div class="checklist-header">
        <i class="fa-solid fa-clipboard-check"></i>
        <h2 class="section-title" style="margin-bottom: 0;">Чек-лист студента IT (по итогам диалога)</h2>
      </div>
      <div class="checklist-grid">
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Владение AI-инструментами (Copilot, ChatGPT) — обязательно</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>GitHub с пет-проектами и участием в Open Source</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Базовый стек + узкая специализация (Backend/Mobile/Security/DevOps)</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Навык «уметь учиться»: осваивать фреймворки за недели</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Работа в распределённых командах, коммуникация</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Портфолио с реальными кейсами и ревью кода</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Понимание механики оплачиваемых стажировок</span>
        </div>
        <div class="check-pill">
          <span class="check-icon"><i class="fa-solid fa-check"></i></span>
          <span>Готовность к менторству и быстрому росту до Junior+</span>
        </div>
      </div>
      <div class="summary-bar">
        <i class="fa-regular fa-lightbulb"></i>
        <span><strong>Итог встречи:</strong> единые критерии отбора на стажировку и дорожная карта от колледжа до индустрии.</span>
      </div>
    </section>
  </main>

</body>
</html>
```[cite: 1]

Если нужно добавить переключатель языков `РУС / ҚАЗ`, подвал с контактами или поправить какие-то детали — напишите, доработаю.