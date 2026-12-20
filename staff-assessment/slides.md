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
  section .callout { margin-top: 24px; padding: 16px 21px; border-left: 5px solid #176f65; background:#e4eeea; font-size: 26px; }
---
<!-- _class: cover -->
<!-- _paginate: false -->

# От Expert к Staff Engineer

## Чем я горжусь в своей работе

**Артур Шириев**


<!--
Хочу рассказать о том, что мы изменили в Chat, какие из моих решений пригодились другим командам банка и чего удалось добиться в open source. Я считаю, что за последние несколько лет существенно расширил область своей ответственности, и хочу обсудить переход на Staff.
-->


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


<!--
Начну с того, что мы изменили внутри нашей команды. В Chat 37 Python-сервисов. Когда несколько сервисов сталкиваются с одной и той же проблемой, я стараюсь решить её на уровне общей библиотеки, чтобы коллеги могли использовать готовое решение. Я собрал ряд общих решений для задач, которые регулярно возникают в распределённых системах. FastStream Outbox помогает сохранить событие вместе с изменением данных, а SQLAlchemy Inbox обеспечивает защиту от повторной обработки в рамках транзакции. HTTPware объединяет паттерны устойчивого HTTP-взаимодействия: ограничения времени и параллелизма, повторные попытки и circuit breaker. FastStream Redis Timers позволяет планировать отложенные задачи и повторные попытки в Redis; в исходной выборке задекларирован в двух сервисах. FastStream Concurrent AIOKafka даёт возможность обрабатывать сообщения одной партиции параллельно, подтверждая их в безопасном порядке. По ноябрьскому докладу PythoNN 11: Outbox применяется в 9 сервисах, Inbox в 6, HTTPware в 15 и concurrent Kafka в 8. Это данные доклада. Общие библиотеки дают команде готовые механизмы для подобных задач. Например, в одном из сервисов обсуждали атомарность изменения данных и публикации события. Девять репозиториев содержат принятые миграции Outbox 1.x, в одном из AI-сервисов подтверждено успешное развертывание в DEV.

Источники для проверки:
- https://github.com/lesnik512/presentations/tree/main/modern-python
- https://github.com/modern-python/faststream-outbox
- https://github.com/modern-python/sqlalchemy-inbox
- https://github.com/modern-python/httpware
- https://github.com/modern-python/faststream-redis-timers
- https://github.com/modern-python/faststream-concurrent-aiokafka
-->


---

<div class="eyebrow">В команде</div>

# Повысил надёжность работы с Artemis

<div class="three"><div class="panel"><h2>Проблема в Chat</h2><p>Обработка сообщений могла остановиться, хотя сервис продолжал считать соединение рабочим.</p><p><strong>Channels и Chats Delivery:</strong> сбои Artemis изолированы от Kafka.</p></div><div class="panel"><h2>Общая библиотека</h2><div class="metric">12</div><div class="label">принятых PR в Stompman</div><p>Обнаружение зависаний, подтверждение приёма сообщений, восстановление соединения.</p></div><div class="panel"><h2>За пределами Chat</h2><p>В исходной выборке 5 банковских репозиториев вне Chat с faststream-stomp.</p><p>Доработки вошли в публичные релизы Stompman и faststream-stomp.</p></div></div>

<div class="source">Stompman 3.20.0 / faststream-stomp 2.10.0 · 19.12.2026</div>

<!--
В Chat мы столкнулись с проблемой Artemis: соединение могло выглядеть рабочим, хотя сообщения уже не обрабатывались. Очереди росли, и для восстановления требовался перезапуск. Я доработал общий Python-клиент Stompman и его интеграцию с FastStream. Исправил проверки состояния, добавил подтверждение приёма сообщений брокером, возможность запуска приложения при недоступном брокере и восстановление соединения при зависшей отправке. Последний сценарий проверили на реальном Artemis: сообщения дошли, а после замены соединения новая отправка прошла успешно. В PR указаны 528 пройденных тестов, один пропущенный. За год в проект приняли 12 моих PR, изменения вошли в публичные релизы. В двух сервисах Chat внесены связанные изменения, которые изолируют восстановление Artemis от обработки Kafka. Клиент нужен и другим командам: в исходном исследовании 11 репозиториев банка объявляли faststream-stomp, пять вне Chat. Кроме того, в открытом проекте AMGI обнаружили прямое использование Stompman. Это подтверждает распространение библиотеки. Конкретные версии у внешних потребителей и снижение числа production-инцидентов пока не подтверждены.

Источники для проверки:
- https://github.com/community-of-python/stompman/pull/196
- https://github.com/community-of-python/stompman/pull/207
- https://github.com/community-of-python/stompman/pull/220
- https://github.com/community-of-python/stompman/pull/221
- https://github.com/community-of-python/stompman/releases/tag/stompman-3.20.0
- https://github.com/community-of-python/stompman/releases/tag/faststream-stomp-2.10.0
- https://github.com/asyncfast/amgi/blob/506b77d8cece9a00c793d7198388c88d3f0ffddd/packages/amgi-stomp/src/amgi_stomp/__init__.py
-->


---

<div class="eyebrow">В команде</div>

# Чем я горжусь в нашей командной культуре

<div class="three"><div class="panel"><h2>Zero-bug policy</h2><p>Фиксируем даже небольшие дефекты и стараемся устранять их, пока помним контекст.</p></div><div class="panel"><h2>Асинхронная работа</h2><p>Обсуждаем задачи в открытых тредах. Коллеги могут подключаться к обсуждению, а решения сохраняются.</p></div><div class="panel"><h2>Фокус на стабильности</h2><p>Разбираем причины сбоев, устраняем повторяющиеся проблемы и добавляем регрессионные проверки.</p></div></div>

<!--
Отдельно горжусь тем, как мы выстроили работу внутри Chat. Мы стараемся не накапливать дефекты и фиксируем даже небольшие проблемы. Я рассказывал об этой практике в Python Community. Стараемся вести обсуждения письменно, чтобы каждый мог подключиться в удобное время, а принятые решения оставались доступны всей команде. Например, при интеграции с другой командой я предложил продолжить обсуждение необходимого набора полей в треде. Коллега согласился, и при согласованном подходе оставшийся вопрос перестал блокировать работу. При редизайне рейтинга коллеги из дизайна и мобильной разработки сами обсуждали недостающие состояния и состав MVP в треде. Отдельное внимание уделяем стабильности: разбираем причины сбоев, исправляем повторяющиеся проблемы в общих библиотеках и восстанавливаем проверки важных сценариев, например проверку сценариев жизненного цикла диалогов. Мне приятно видеть, как команда использует эти практики. Количественных данных о сокращении времени исправления дефектов и числа встреч пока нет.

-->


---

<div class="eyebrow">За пределами команды</div>

# Мой вклад отмечен Python Community

<div class="grid"><div><div class="metric">№1</div><div class="label">по вкладу в Python Community в 2026 году</div></div><div class="panel"><h2>Признание сообщества</h2><p>Получил от Python Community билеты на конференции PyCon Russia и HighLoad++ за вклад в развитие сообщества.</p></div></div>

<!--
Со временем часть моих решений стала востребована и другими командами. В 2026 году мой вклад в Python Community был отмечен сообществом, которое наградило меня билетами на PyCon Russia и HighLoad++. Хочу рассказать о конкретных результатах этой работы для других команд. По независимо проверенным данным GitLab за 12 месяцев к 19 декабря 2026 года у меня первое место по авторским MR и числу проектов с авторскими MR среди 35 авторов. За всё время первое место по широте вклада среди 58 авторов и второе по авторским MR. Первое место по авторским MR в трёх проектах общей инженерной инфраструктуры. Информация о билетах и признании за 2026 год предоставлена Артуром; ссылка на официальное объявление пока не найдена.

-->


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

<!--
Библиотеки Modern Python используются и за пределами Chat. В исходной проверенной выборке мы нашли 75 репозиториев в 18 верхнеуровневых группах GitLab, исключая Chat и Python Community. Например, два проекта одного направления подключают Modern DI, Lite Bootstrap и HTTPware; проекты из двух других направлений используют интеграции Modern DI. По этой же выборке 53 репозитория объявляют that-depends, 18 — хотя бы один пакет семейства Modern DI (14 modern-di-litestar, 11 modern-di-faststream, 1 modern-di; пересечения устранены), 14 — eof-fixer, по 3 — httpware и lite-bootstrap, 1 — db-retry. Это данные о подключении библиотек в файлах зависимостей. При повторной ограниченной проверке отдельно подтвердили 12 репозиториев с modern-di; она не покрывала все библиотеки и не сопоставима с полной исходной выборкой.

-->


---

<div class="eyebrow">За пределами команды</div>

# Улучшил публикацию документации Python-сервисов

<div class="three"><div class="panel"><h2>Spec-exporter 2.0</h2><p>Доработал общий инструмент генерации и проверки описаний API.</p><p>Добавил проверки, которые помогают выявлять ошибки в документации до публикации.</p></div><div class="panel"><h2>API Portal</h2><p>Согласовал с владельцами платформы, как публиковать документацию одноимённых сервисов без конфликтов.</p><p>Обновил общие сценарии публикации и обработку ошибок.</p></div><div class="panel"><h2>Результат</h2><p>Spec-exporter 2.0 стал версией по умолчанию в общих CI-шаблонах Python Community для публикации API.</p></div></div>



<!--
Это работа над инструментами публикации API для Python-сервисов, от библиотеки генерации описаний API до общих сценариев публикации. В spec-exporter у меня четыре принятых MR из двенадцати, первое место по авторским MR и объёму изменений исходного кода в исходной выборке. Доработал совместимость с версиями фреймворков потребителей, в том числе FastStream 0.6, добавил clean spec builders, проверки конфликтующих идентификаторов операций OpenAPI и AsyncAPI. В shared CI сделал остановку при первой ошибке экспорта, чтобы предотвратить публикацию устаревшей спецификации, и обновил общую версию до 2.0.0. Доработал вывод диагностики. Вместе с командой API Publisher согласовали переход на идентификаторы GitLab-проектов. Команда-владелец реализовала контракт на своей стороне, я изменил потребительский инструмент и CI. В Chat отдельно унифицировал AsyncAPI в рамках общей инициативы: 20 принятых MR в 20 репозиториях, а также 18 MR с генерацией AsyncAPI 3.1 в 18 репозиториях. Эти группы пересекаются и не суммируются. В исходной выборке есть 20 успешных запусков spec-exporter 2.0.0 в 15 репозиториях; повторно проверили один из проектов другой команды: экспорт версии 2.0.0, ответ HTTP 200 и запись в PROD-реестре. Два проекта из разных направлений имеют отдельные записи с одинаковым именем API. Не установлено, что именно эта пара конфликтовала до изменения.

-->


---

<div class="eyebrow">За пределами команды</div>

# Развиваю общую CI/CD-инфраструктуру Python Community

<div class="grid"><div class="panel"><h2>Переход на новые раннеры</h2><p>При переходе на rootless GitLab runners прежний запуск Docker Compose в CI перестал подходить.</p><p>Разработал compose2pod, который позволил перейти на новые раннеры без изменения локального окружения разработки. Решение вошло в общие шаблоны CI и применяется в других проектах, включая Retail CRM и Retail AI Platform.</p></div><div class="panel"><h2>Автоматизация релизов</h2><p><strong>Развертывание:</strong> релизы из веток и тегов теперь используют общую блокировку для одного окружения, чтобы два пайплайна не могли одновременно менять его.</p><p><strong>AutoSemVer:</strong> автоматическое версионирование с привязкой к нужному коммиту.</p><p><strong>Отложенные релизы:</strong> сохранил данные, необходимые для развертывания после длительного согласования.</p></div></div>

<!--
Развиваю общие CI/CD-инструменты Python Community. При переходе на rootless GitLab runners существующий Docker Compose сценарий в CI перестал подходить. Разработал compose2pod для запуска этих же тестов на Podman без изменения локального окружения разработки. Первая попытка внедрения была откачена после обратной связи, затем в общем шаблоне v4 появилась версия 0.4.2. Один из проектов другой команды успешно запустил на ней свой набор интеграционных тестов: 139 прошли, шесть пропущены. Исходная выборка подтверждает 30 успешных запусков этой версии в десяти репозиториях. Также исправил механизм блокировки одновременных развертываний веток и тегов, добавил автоматическое версионирование с привязкой тега к конкретному коммиту и сохранил метаданные релиза при длительном согласовании, после наблюдавшихся проблем с задержками пять и семь дней. Это доработки общего инструментария Python Community, его использование зависит от подключаемых шаблонов.

Источники для проверки:
- https://github.com/modern-python/compose2pod
-->

---

<div class="eyebrow">За пределами команды</div>

# Доработал процесс согласования релизов через AutoCRQ

<div class="grid"><div class="panel"><h2>В Chat</h2><p>Включил AutoCRQ по умолчанию в Chat Platform и Chat AI, перевёл сервисы на общую конфигурацию.</p><p>Подготовил инструкции по работе с согласованиями.</p></div><div class="panel"><h2>В Python Community</h2><p>Сделал прохождение AutoCRQ обязательным условием успешного релиза.</p><p>Выявил преждевременное закрытие заявок до завершения PROD и сообщил владельцам AutoCRQ. Проблема исправлена.</p></div></div>

<!--
В рамках инициативы я перевёл нашу платформу на общие правила развертывания, включил AutoCRQ по умолчанию, перевёл два сервиса на общую конфигурацию и подготовил инструкции. Затем включил AutoCRQ в другом направлении нашей команды и восстановил обязательный этап для одного из сервисов. При разборе AutoCRQ обратил внимание на проблему: заявка на изменение могла закрыться успешно раньше, чем закончился PROD-деплой. В исходном случае разница между двумя событиями в пайплайне составила 76.242 секунды, сообщение о преждевременном закрытии подтвердило наблюдение. Команда AutoCRQ объяснила механизм обработки терминального статуса. В общем CI-шаблоне Python Community изменил существующий этап AutoCRQ: установил allow_failure: false, чтобы пайплайн не мог считаться успешным при пропуске или ошибке этого этапа. Отдельно сообщил владельцам AutoCRQ о преждевременном закрытии заявки до завершения PROD. По подтверждению Артура, эта проблема исправлена. После этого в проекте другой команды наблюдается правильная последовательность: PREV завершился, AutoCRQ завершился, PROD стартовал через 0.432 секунды и затем успешно закончился. Фактическое время терминального статуса заявки в ITSM после исправления пока не подтвердили. Это пример работы над корректностью релизного процесса на уровне общей инфраструктуры Python-сервисов.

-->


---

<div class="eyebrow">За пределами команды</div>

# Review roulette: кросс-командное code review

<div class="three"><div class="panel"><h2>Инициатива</h2><p>Организовал пул добровольных ревьюеров, чтобы инженеры могли получать обратную связь от коллег из других команд.</p></div><div class="panel"><h2>Автоматизация</h2><p>Разработал механизм назначения ревьюеров в Team CLI и помогал подключать команды.</p></div><div class="panel"><h2>Применение</h2><div class="metric">4</div><div class="label">группы вне Chat с подтверждёнными запусками Team CLI</div></div></div>

<!--
В 2025 году я предложил организовать review roulette и собрал пул добровольцев из Python Community. Разработал механизм назначения ревьюеров в Team CLI и предложил помощь в подключении. По исходной проверке четыре группы вне Chat запускали механизм. В отдельной выборке подтверждены 12 запросов на ревью в одном из этих направлений. Это подтверждает работу назначения ревьюеров, а скорость и результативность ревью отдельно не измерены.

-->

---

<div class="eyebrow">За пределами команды</div>

# Делюсь инженерным опытом в Python Community

<div class="grid"><div class="panel"><div class="metric">8</div><div class="label">докладов на внутренних митапах</div><p>Делюсь практическим опытом: миграции, архитектурные решения и повышение надёжности сервисов.</p></div><div class="panel"><div class="metric">89</div><div class="label">принятых MR других авторов с моим approval</div><p>Участвую в ревью общих инструментов Python Community в 15 проектах.</p></div></div>

<!--
С 2023 года выступил восемь раз на внутренних Python-митапах. Рассказывал про структурную типизацию, переход на Pydantic 2, mypy strict, три этапа развития DI, Faster FastStream и устойчивость к retry-штормам. Стараюсь делиться опытом, который уже накопился в реальной работе. Помимо докладов, регулярно участвую в ревью общих проектов. В live GitLab-снимке на 19 декабря 2026 года 89 принятых MR других авторов сохранили мой approval в 15 проектах.

-->


---

<div class="eyebrow">За пределами команды</div>

# Доработал общую дизайн-систему для React 19

<div class="grid"><div class="panel"><h2>Atlant: общая дизайн-система</h2><p>Доработал компоненты для поддержки React 19.</p><p><strong>Команда-владелец отметила мой вклад в объявлении о совместимости.</strong></p></div><div class="panel"><h2>Подтверждённое использование</h2><p>Другой проект банка уже подключил версию Atlant с моими изменениями.</p></div></div>

<!--
Отдельно горжусь вкладом в Atlant. Это общая дизайн-система веб-приложений банка, совсем другой стек. Я исправил проблемы совместимости компонентов с React 19 и добавил проверку регрессий. Команда Atlant упомянула меня в официальном объявлении. Затем мы нашли проект другой команды, где подключена версия Atlant с моими исправлениями. У этой версии приложения успешно прошли тесты и сборка. Сказать, что именно мой фикс разблокировал переход потребителя или что приложение уже вышло в PROD, пока не можем. Для меня это пример участия в развитии платформы другой команды.

-->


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

<!--
Некоторые из этих решений я развиваю как самостоятельные open-source проекты. Modern Python начался с личного шаблона сервиса, постепенно превратился в набор связанных библиотек. У организации 31 публичный репозиторий, во всех зафиксирован мой личный вклад. Дальше развивал собственные DI-фреймворки, интеграции, шаблоны, инструменты надёжности и автоматизации. Поддерживаю их в открытом доступе и применяю опыт реальных сервисов при развитии архитектуры. По снимку GitHub на 19 декабря 2026 года 5438 коммитов моего аккаунта и 3287 принятых PR в организации. Эти цифры отражают зарегистрированную активность, объём работ ими не измеряю.

Источники для проверки:
- https://github.com/modern-python
- https://github.com/modern-python/fastapi-sqlalchemy-template
- https://github.com/modern-python/modern-di
- https://github.com/modern-python/that-depends
- https://github.com/lesnik512/presentations/tree/main/modern-python
-->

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

<!--
По снимку GitHub на 19 декабря 2026 года у 31 репозитория Modern Python суммарно 615 звёзд и 54 форка. Больше всего звёзд у that-depends и FastAPI-шаблона. Это показатель публичного интереса, а не количество уникальных пользователей. Есть также реальные примеры использования библиотек в открытых проектах: LibreSVIP, Plugboard и Events Finder. Авторы Wireup и InjectQ включили that-depends в свои сравнительные бенчмарки. Аффилиация разработчиков и production-развертывание этих проектов не подтверждены.

Источники для проверки:
- https://github.com/modern-python/that-depends
- https://github.com/modern-python/modern-di
- https://github.com/SoulMelody/LibreSVIP/blob/862efacb58ee4aa2fccaeead26bb5e0b107d7d39/libresvip/utils/translation.py
- https://github.com/plugboard-dev/plugboard/blob/79acd193137e60582e6983a19d174bbbb717737c/plugboard/state/dict_state_backend.py
- https://github.com/opeNN-source/events-finder/blob/3cdaead72821346dd667a3450fccbc77433cb050/server/server/server.py
- https://github.com/maldoinc/wireup/blob/d8d8297630311c6b71a7996b9dd381c679f49573/benchmarks/wireup_benchmarks/that_depends_setup.py
- https://github.com/Iamsdt/injectq/blob/b2c56f3e8e5062f925b5dd37b91846e22aba7ae9/benchmarks/http/apps/app_that_depends.py
-->


---

<div class="eyebrow">Open Source</div>

# Участвую в развитии Python за пределами своих проектов

<div class="grid"><div class="panel"><h2>Вклад в сторонние библиотеки</h2><p><strong>FastStream, Advanced Alchemy, pytest-alembic</strong> — принятые исправления.</p><p><strong>Litestar</strong> — выявил утечки памяти и предложил исправления. Проблемы устранены в проекте.</p><p>Мои библиотеки добавлены в списки awesome-litestar и awesome-fastapi.</p></div><div class="panel"><h2>Публичные выступления</h2><p><strong>PythoNN 11</strong></p><p>Рассказал о Modern Python</p></div></div>

<!--
Вношу изменения в сторонние библиотеки, которыми пользуемся в повседневной разработке. В FastStream приняли три моих PR, в Advanced Alchemy два, в pytest-alembic один. В Litestar я сообщил о двух утечках ресурсов в ChannelsPlugin и предложил исправления. Мои PR были закрыты без merge, но обе задачи закрыты сопровождающим проекта со ссылкой на исправление #5281. Также сообщил о проблеме роста памяти из-за кардинальности Prometheus-метрик. Отдельно в awesome-litestar и awesome-fastapi приняли четыре моих PR с добавлением Modern DI и шаблонов сервисов. В awesome-dependency-injection-in-python приняты добавления that-depends и Modern DI. В публичных проектах Community of Python, помимо Stompman, приняты мои изменения в microbootstrap (21 PR), fast-version (20), safe-s3-storage (13), circuit-breaker-box (6), base-client (3), community-workflow (3), health-checks (3), litestar-offline-docs и fastapi-offline-docs (по 1). Исходный поиск GitHub на день подготовки слайдов вернул 12 merged PR в шести проектах за пределами Modern Python, Community of Python, личного аккаунта и Quotidian Labs; шесть из них — дополнения каталогов, шесть — исправления кода. Stompman рассмотрен отдельно. На PythoNN 11 рассказал о Modern Python.

Источники для проверки:
- https://github.com/ag2ai/faststream/pull/3395
- https://github.com/ag2ai/faststream/pull/3326
- https://github.com/ag2ai/faststream/pull/2828
- https://github.com/litestar-org/advanced-alchemy/pull/807
- https://github.com/litestar-org/advanced-alchemy/pull/805
- https://github.com/schireson/pytest-alembic/pull/293
- https://github.com/litestar-org/litestar/issues/4867
- https://github.com/litestar-org/litestar/issues/4871
- https://github.com/litestar-org/litestar/issues/4891
- https://github.com/litestar-org/litestar/pull/4868
- https://github.com/litestar-org/litestar/pull/4872
- https://github.com/litestar-org/litestar/pull/5281
- https://github.com/litestar-org/awesome-litestar/pull/16
- https://github.com/litestar-org/awesome-litestar/pull/17
- https://github.com/mjhea0/awesome-fastapi/pull/308
- https://github.com/mjhea0/awesome-fastapi/pull/309
- https://github.com/sfermigier/awesome-dependency-injection-in-python/pull/16
- https://github.com/sfermigier/awesome-dependency-injection-in-python/pull/28
- https://artspace1977.ru/e/pythonn-11-mitap-pitonistov-v-nizhnem-becb51
- https://github.com/lesnik512/presentations/tree/main/modern-python
-->


---


# Почему я готов к Staff Engineer

<div class="three"><div class="panel"><h2>В Chat</h2><p>Развиваю архитектуру и надёжность сервисов.</p></div><div class="panel"><h2>В банке</h2><p>Решаю общие задачи вместе с другими командами.</p></div><div class="panel"><h2>В сообществе</h2><p>Развиваю собственные и сторонние библиотеки.</p></div></div>

<div class="callout">Прошу поддержать переход на следующий грейд</div>

<!--
Я уже несколько лет беру на себя задачи, которые затрагивают другие сервисы, а иногда и другие команды. Мне интересно продолжать развивать архитектуру Chat и общие инженерные инструменты банка, помогать коллегам и доводить такие изменения до реального применения. Хочу обсудить с тобой, насколько мой текущий вклад соответствует ожиданиям от Staff Engineer, и попросить поддержку в переходе на этот уровень.
-->
