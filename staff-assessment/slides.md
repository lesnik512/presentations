---
marp: true
title: "От Expert к Staff Engineer | Артур Шириев"
author: "Артур Шириев"
lang: ru
size: 16:9
paginate: true
footer: "Декабрь 2026"
style: |
  section {
    background: #f7f6f2;
    color: #172a32;
    font-family: "Helvetica Neue", Arial, sans-serif;
    font-size: 30px;
    line-height: 1.24;
    padding: 48px 72px 64px;
    align-content: start;
  }
  section h1 { font-size: 48px; letter-spacing: -.035em; line-height: 1.08; margin: 0 0 27px; color: #172a32; }
  section h2 { font-size: 26px; font-weight: 600; margin: 0 0 14px; color: #176f65; }
  section p { margin: 0 0 16px; }
  section strong { color: #176f65; }
  section footer, section::after { font-size: 15px; color: #66737a; }
  section footer { left: 72px; bottom: 23px; }
  section::after { right: 72px; bottom: 23px; }
  section.cover { background: #172a32; color: #f7f6f2; justify-content: center; align-content: center; }
  section.cover h1 { font-size: 72px; color: #f7f6f2; max-width: 900px; }
  section.cover strong { color: #97d8c6; }
  section.cover h2 { color: #97d8c6; font-size: 32px; }
  section.cover footer { color: #bac6c8; }
  section .eyebrow { color: #176f65; font-size: 17px; font-weight: 700; letter-spacing: .12em; text-transform: uppercase; margin-bottom: 14px; }
  section .grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 30px; }
  section .three { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 26px; }
  section .panel { border-top: 3px solid #176f65; padding-top: 16px; }
  section .panel p { font-size: 26px; }
  section .metric { font-size: 69px; font-weight: 700; line-height: 1; letter-spacing: -.05em; color: #176f65; margin: 0 0 10px; }
  section .label { font-size: 23px; color: #4a5b62; }
  section .muted { color: #53646a; }
  section .small { font-size: 20px; color: #53646a; }
  section .source { position: absolute; bottom: 50px; left: 72px; right: 72px; font-size: 16px; color: #53646a; }
  section .flow { display: flex; align-items: stretch; gap: 13px; margin: 24px 0; }
  section .node { flex: 1; border: 1.5px solid #9cacaa; background: #fff; padding: 17px; font-size: 24px; }
  section .node b { display:block; font-size: 26px; margin-bottom: 10px; color: #176f65; }
  section .arrow { flex: 0 0 auto; align-self:center; font-size: 35px; color: #176f65; }
  section .barrow { display: grid; grid-template-columns: 140px 1fr 50px; align-items: center; gap: 12px; margin: 18px 0; font-size: 23px; }
  section .bar { background: #d7ddda; height: 28px; }
  section .bar i { display:block; height:100%; background:#879b9b; }
  section .barrow.mine .bar i { background:#176f65; }
  section .barrow.mine { font-weight: 700; }
  section table { width:100%; border-collapse:collapse; font-size:24px; margin: 14px 0; }
  section table tr,section table tr:nth-child(even) { background:transparent; }
  section table th, section table td { padding: 11px 12px; border:0; border-bottom:1px solid #cbd4d1; text-align:left; }
  section table th { font-size:18px; color:#53646a; }
  section.compact table th, section.compact table td { padding: 7px 10px; }
  section.compact .flow { margin-top: 15px; margin-bottom: 12px; }
  section.compact .node { padding: 12px; }
  section.sticker-slide .sticker-layout { display: grid; grid-template-columns: minmax(0, 1fr) 260px; gap: 30px; align-items: center; }
  section.sticker-slide .sticker-content { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px; }
  section.sticker-slide .sticker-content .wide { grid-column: 1 / -1; }
  section.sticker-slide .sticker-content .panel p { font-size: 24px; margin-bottom: 12px; }
  section.sticker-slide .sticker-content .metric { font-size: 52px; }
  section.sticker-slide .sticker-content .label { font-size: 21px; }
  section.sticker-slide .sticker { display: block; width: 100%; height: auto; }
  section .callout { margin-top: 24px; padding: 16px 21px; border-left: 5px solid #176f65; background:#e4eeea; font-size: 26px; }
---
<!-- _class: cover -->
<!-- _paginate: false -->

# От Expert к Staff Engineer

## Чем я горжусь в своей работе

**Артур Шириев**




---

<div class="eyebrow">В команде</div>

# Общие решения для надёжной работы Chat

<div style="display:flex;align-items:baseline;gap:24px;margin-bottom:12px"><div class="metric" style="font-size:54px">37</div><div class="label">Python-сервисов в Chat. Повторяющиеся задачи решаем один раз на уровне общих библиотек.</div></div>

| Библиотека | Паттерн | Что даёт сервисам |
|---|---|---|
| faststream-outbox | Transactional Outbox | Надёжная отправка событий |
| sqlalchemy-inbox | Transactional Inbox | Защита от повторной обработки |
| httpware | HTTP resilience | Устойчивость к сбоям внешних сервисов |
| faststream-redis-timers | Distributed timers | Отложенные задачи и повторные попытки |
| faststream-concurrent-aiokafka | Concurrent processing | Параллельная обработка Kafka с безопасным подтверждением |




---

<div class="eyebrow">В команде</div>

<!-- _class: sticker-slide -->
# Повысил надёжность работы с Artemis

<div class="sticker-layout"><div class="sticker-content"><div class="panel"><h2>Проблема в Chat</h2><p>Обработка сообщений могла остановиться, хотя сервис продолжал считать соединение рабочим.</p><p><strong>Channels и Chats Delivery:</strong> сбои Artemis изолированы от Kafka.</p></div><div class="panel"><h2>Общая библиотека</h2><div class="metric">12</div><div class="label">принятых PR в Stompman</div><p>Обнаружение зависаний, подтверждение приёма сообщений, восстановление соединения.</p></div><div class="panel wide"><h2>За пределами Chat</h2><p>В исходной выборке 5 банковских репозиториев вне Chat с faststream-stomp.</p><p>Доработки вошли в публичные релизы Stompman и faststream-stomp.</p></div></div><img class="sticker" src="assets/slide-03-connected-pulse.png" alt="Connected. Show me a pulse."></div>

<div class="source">Stompman 3.20.0 / faststream-stomp 2.10.0 · 19.12.2026</div>



---

<div class="eyebrow">В команде</div>

# Чем я горжусь в нашей командной культуре

<div class="three"><div class="panel"><h2>Zero-bug policy</h2><p>Фиксируем даже небольшие дефекты и стараемся устранять их, пока помним контекст.</p></div><div class="panel"><h2>Асинхронная работа</h2><p>Обсуждаем задачи в открытых тредах. Коллеги могут подключаться к обсуждению, а решения сохраняются.</p></div><div class="panel"><h2>Фокус на стабильности</h2><p>Разбираем причины сбоев, устраняем повторяющиеся проблемы и добавляем регрессионные проверки.</p></div></div>



---

<div class="eyebrow">За пределами команды</div>

# Мой вклад отмечен Python Community

<div class="grid"><div><div class="metric">№1</div><div class="label">по вкладу в Python Community в 2026 году</div></div><div class="panel"><h2>Признание сообщества</h2><p>Получил от Python Community билеты на конференции PyCon Russia и HighLoad++ за вклад в развитие сообщества.</p></div></div>



---

<!-- _class: compact -->
<div class="eyebrow">За пределами команды</div>

<!-- _class: compact -->
# Modern Python используют в разных направлениях банка

<div style="display:flex;gap:40px;align-items:baseline;margin-bottom:12px"><div class="metric" style="font-size:54px">75</div><div class="label">репозиториев вне Chat и Python Community в 18 группах GitLab</div></div>

<div class="grid"><div>

| Направление банка | Репозитории |
|---|---:|
| CRM AI | 12 |
| DevOps Practices | 11 |
| Trading Infrastructure | 10 |
| Retail AI Platform | 7 |
| Retail | 6 |
| RSA | 5 |

</div><div>

| Библиотека | Репозитории |
|---|---:|
| that-depends | 53 |
| modern-di | 18 |
| eof-fixer | 14 |
| httpware | 3 |
| lite-bootstrap | 3 |

</div></div><div class="source">Декларации зависимостей GitLab, декабрь 2026 года. Один репозиторий может подключать несколько библиотек.</div>



---

<div class="eyebrow">За пределами команды</div>

# Улучшил публикацию документации Python-сервисов

<div class="three"><div class="panel"><h2>Spec-exporter 2.0</h2><p>Доработал общий инструмент генерации и проверки описаний API.</p><p>Добавил проверки, которые помогают выявлять ошибки в документации до публикации.</p></div><div class="panel"><h2>API Portal</h2><p>Согласовал с владельцами платформы, как публиковать документацию одноимённых сервисов без конфликтов.</p><p>Обновил общие сценарии публикации и обработку ошибок.</p></div><div class="panel"><h2>Результат</h2><p>Spec-exporter 2.0 стал версией по умолчанию в общих CI-шаблонах Python Community для публикации API.</p></div></div>





---

<div class="eyebrow">За пределами команды</div>

# Развиваю общую CI/CD-инфраструктуру Python Community

<div class="grid"><div class="panel"><h2>Переход на новые раннеры</h2><p>При переходе на rootless GitLab runners прежний запуск Docker Compose в CI перестал подходить.</p><p>Разработал compose2pod, который позволил перейти на новые раннеры без изменения локального окружения разработки. Решение вошло в общие шаблоны CI и применяется в других проектах, включая Retail CRM и Retail AI Platform.</p></div><div class="panel"><h2>Автоматизация релизов</h2><p><strong>Развертывание:</strong> релизы из веток и тегов теперь используют общую блокировку для одного окружения, чтобы два пайплайна не могли одновременно менять его.</p><p><strong>AutoSemVer:</strong> автоматическое версионирование с привязкой к нужному коммиту.</p><p><strong>Отложенные релизы:</strong> сохранил данные, необходимые для развертывания после длительного согласования.</p></div></div>


---

<div class="eyebrow">За пределами команды</div>

<!-- _class: sticker-slide -->
# Доработал процесс согласования релизов через AutoCRQ

<div class="sticker-layout"><div class="sticker-content"><div class="panel"><h2>В Chat</h2><p>Включил AutoCRQ по умолчанию в Chat Platform и Chat AI, перевёл сервисы на общую конфигурацию.</p><p>Подготовил инструкции по работе с согласованиями.</p></div><div class="panel"><h2>В Python Community</h2><p>Сделал прохождение AutoCRQ обязательным условием успешного релиза.</p><p>Выявил преждевременное закрытие заявок до завершения PROD и сообщил владельцам AutoCRQ. Проблема исправлена.</p></div></div><img class="sticker" src="assets/slide-09-prod-done.png" alt="Done means PROD is done."></div>



---

<div class="eyebrow">За пределами команды</div>

# Review roulette: кросс-командное code review

<div class="three"><div class="panel"><h2>Инициатива</h2><p>Организовал пул добровольных ревьюеров, чтобы инженеры могли получать обратную связь от коллег из других команд.</p></div><div class="panel"><h2>Автоматизация</h2><p>Разработал механизм назначения ревьюеров в Team CLI и помогал подключать команды.</p></div><div class="panel"><h2>Применение</h2><div class="metric">4</div><div class="label">группы вне Chat с подтверждёнными запусками Team CLI</div></div></div>


---

<div class="eyebrow">За пределами команды</div>

# Делюсь инженерным опытом в Python Community

<div class="grid"><div class="panel"><div class="metric">8</div><div class="label">докладов на внутренних митапах</div><p>Делюсь практическим опытом: миграции, архитектурные решения и повышение надёжности сервисов.</p></div><div class="panel"><div class="metric">89</div><div class="label">принятых MR других авторов с моим approval</div><p>Участвую в ревью общих инструментов Python Community в 15 проектах.</p></div></div>



---

<div class="eyebrow">За пределами команды</div>

# Доработал общую дизайн-систему для React 19

<div class="grid"><div class="panel"><h2>Atlant: общая дизайн-система</h2><p>Доработал компоненты для поддержки React 19.</p><p><strong>Команда-владелец отметила мой вклад в объявлении о совместимости.</strong></p></div><div class="panel"><h2>Подтверждённое использование</h2><p>Другой проект банка уже подключил версию Atlant с моими изменениями.</p></div></div>



---

<div class="eyebrow">Open Source</div>

# Создал и развиваю Modern Python

<div class="grid"><div><div class="metric">31</div><div class="label">публичный репозиторий Modern Python</div><p style="margin-top:24px">Начал с шаблона Python-сервиса и постепенно развил набор инструментов для разработки и эксплуатации приложений.</p></div><div>

| Направление | Проекты |
|---|---|
| Архитектура | that-depends, modern-di и интеграции |
| Разработка сервисов | Шаблоны FastAPI и Litestar, lite-bootstrap |
| Надёжность | HTTPware, Outbox, Inbox, Redis Timers |
| Автоматизация | compose2pod, semvertag |

</div></div>


---

<div class="eyebrow">Open Source</div>

# Интерес к Modern Python на GitHub

<div class="grid"><div><div class="metric">615</div><div class="label">звёзд суммарно по репозиториям Modern Python</div><p style="margin-top:24px"><strong>54</strong> форка</p><p class="small">Данные GitHub, 19.12.2026.</p></div><div>

| Проект | Stars |
|---|---:|
| that-depends | 252 |
| fastapi-sqlalchemy-template | 220 |
| modern-di | 65 |
| litestar-sqlalchemy-template | 35 |
| lite-bootstrap | 13 |

</div></div>



---

<div class="eyebrow">Open Source</div>

# Участвую в развитии Python за пределами своих проектов

<div class="grid"><div class="panel"><h2>Вклад в сторонние библиотеки</h2><p><strong>FastStream, Advanced Alchemy, pytest-alembic</strong> — принятые исправления.</p><p><strong>Litestar</strong> — выявил утечки памяти и предложил исправления. Проблемы устранены в проекте.</p><p>Мои библиотеки добавлены в списки awesome-litestar и awesome-fastapi.</p></div><div class="panel"><h2>Публичные выступления</h2><p><strong>PythoNN 11</strong></p><p>Рассказал о Modern Python</p></div></div>



---


# Почему я готов к Staff Engineer

<div class="three"><div class="panel"><h2>В Chat</h2><p>Развиваю архитектуру и надёжность сервисов.</p></div><div class="panel"><h2>В банке</h2><p>Решаю общие задачи вместе с другими командами.</p></div><div class="panel"><h2>В сообществе</h2><p>Развиваю собственные и сторонние библиотеки.</p></div></div>

<div class="callout">Прошу поддержать переход на следующий грейд</div>

