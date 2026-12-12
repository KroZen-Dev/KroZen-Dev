<p align="center">
  <img src="./art/krozen.gif" width="100%" alt="KroZen · Full-stack developer · Python, TypeScript, C#">
</p>

<p align="center">
  <a href="https://t.me/KroZen_Dev"><img src="./art/telegram.png" height="36" alt="Telegram · @KroZen_Dev"></a>&nbsp;&nbsp;
  <a href="https://nomadhost.xyz/"><img src="./art/nomadhost.png" height="36" alt="NomadHost"></a>&nbsp;&nbsp;
  <a href="https://gateway.nomadhost.xyz/"><img src="./art/gateway.png" height="36" alt="AI Gateway"></a>
</p>

<p align="right"><a href="./EN.md">English</a></p>

# KroZen · Full-Stack Software Engineer

Я **KroZen (Владислав Головатый)**, фулстек-разработчик из Киева, основатель [NomadHost](https://nomadhost.xyz/) и студент инженерии программного обеспечения КНУ имени Тараса Шевченко. Моя основная специализация — **Python Backend, Full-Stack Development и Infrastructure Engineering**.

Проектирую API, базы данных, веб- и мобильные интерфейсы, автоматизирую инфраструктуру и сопровождаю работающие сервисы. Мне интересен полный цикл разработки: от архитектуры и бизнес-логики до тестирования, развёртывания и эксплуатации.

<img src="./art/stats-ru.png" width="100%" alt="8 лет практики разработки · около 120 Telegram-ботов · 10 000+ созданных серверов · 5 000+ аккаунтов NomadHost">

**1 392+ часов** практики по WakaTime, включая **677+ часов на Python**. **3 года** развития NomadHost по состоянию на декабрь 2026 года. Накопленные показатели по собственным данным.

## Основные продукты

| Проект | Инженерный вклад |
| :--- | :--- |
| **[NomadHost](https://nomadhost.xyz/)** · Hosting & Infrastructure | Основал и развиваю хостинговую платформу. Дорабатываю Pterodactyl Panel и Wings, создаю расширения, автоматизирую развёртывание приложений и управление жизненным циклом серверов. Работаю с Docker, сетями, резервным копированием и безопасностью. Развиваю VPS-направление на Incus API. |
| **Achivo** · Mobile & Full-Stack | Разрабатываю Android-приложение для привычек, целей и достижений. React Native / Expo, Django API, MariaDB, Firebase, Cloudflare R2. Социальные функции, фото-подтверждение, виджеты, напоминания, Google OAuth и геймификация. CI-сборки AAB, R8 и закрытое тестирование Google Play. |
| **[Nomad AI Gateway](https://gateway.nomadhost.xyz/)** · AI Infrastructure | OpenAI-совместимый API, объединяющий семь AI-провайдеров. Интеллектуальная маршрутизация, fallback, circuit breaker, TTL-кеширование, квоты API-ключей, токен-биллинг и личный кабинет. FastAPI, Pydantic, MariaDB. [Документация API](https://gateway.nomadhost.xyz/docs). |
| **CARGO 17: WHITEOUT** · Game Development | Сольная 3D-игра в Unity на стадии разработки. Работаю над физикой транспорта, игровыми механиками, окружением, PBR-материалами, шейдерами и пространственным аудио. |

## Избранные инженерные проекты

| Проект | Инженерный вклад |
| :--- | :--- |
| **SP Vanda** · Team Development | Участие в командной разработке сервисов Студенческого парламента ФИТ КНУ: Telegram-бот поддержки, украиноязычное меню, навигация, Pull Requests и Code Review. Участвовал в восстановлении production-сервисов, включая API, Kafka и мониторинг. |
| **[AI-TQA](https://pypi.org/project/ai-tqa/)** · Python Library / NLP | Собственная Python-библиотека анализа текста, опубликованная на PyPI: обработка русского и украинского языков, нормализация текста и интеграция OCR. Заявленная точность в эксперименте проекта — 87,46% на 500 предложениях. |
| **TwinShade** · Security & Applied ML | Экспериментальная система обнаружения обхода блокировок Minecraft по поведенческим признакам. Java / Paper, FastAPI, MySQL, 35-мерные векторы, онлайн-нормализация, k-NN и косинусная близость. MVP. |
| **KNU Visual STEM** · Computer Vision | Командный проект обработки изображений: реализация HSV, метода Оцу, LBP, адаптивной бинаризации и морфологических операций. Конвейеры обработки, CLI, GUI, сравнение результатов по MSE, PSNR, SSIM, IoU и Dice. |

<details>
<summary><strong>Инженерный кейс · Secure Telemetry — 300/300 восстановленных кадров</strong></summary>

В командном исследовательском проекте КНУ отвечал за бинарную сериализацию кадров, интерфейс кодека Хаффмана и интеграцию конвейера. Система объединяет классификацию телеметрии с помощью MLP, генетическую оптимизацию, сжатие и криптографическую защиту (AES-256-CTR, HMAC-SHA256, PBKDF2).

После исправлений в аварийном сценарии команда восстановила **300 из 300 кадров** на независимом приёмнике. Результат модели команды в эксперименте — Macro-F1 около 0,808. Работа включала интеграционные тесты и проверку воспроизводимости.

</details>

<details>
<summary><strong>Инженерный кейс · Автоматизация и безопасность NomadHost</strong></summary>

Разрабатываю собственные инструменты для хостинговой инфраструктуры: автоматическое обслуживание и очистка серверов, аналитика ресурсов (Dash, Plotly, pandas), расширения Blueprint, проверка рисков сетевых адресов и интеграции API. Отдельный проект **Radar Security** — мониторинг Docker-контейнеров и уведомления о подозрительной активности (Node.js, Bash, systemd, Discord). Работаю с существующими кодовыми базами на PHP и Go, диагностикой сетей и восстановлением сервисов.

</details>

## Технологический стек

| Направление | Технологии |
| :--- | :--- |
| **Backend** | Python · Django · FastAPI · Flask · aiogram · PHP / Laravel · Node.js |
| **Web & Mobile** | TypeScript · JavaScript · HTML · CSS · React Native · Expo · Firebase |
| **Data & Messaging** | PostgreSQL · MariaDB / MySQL · SQLite · Redis · Celery · Kafka |
| **Infrastructure & DevOps** | Linux · Docker · Incus · Pterodactyl / Wings · Cloudflare R2 · GitHub Actions · Codemagic · Grafana · Prometheus |
| **AI & Computer Vision** | NumPy · OpenCV · Pillow · TensorFlow / Keras · pandas · Matplotlib |
| **GameDev & Desktop** | C# · Unity · Java / Paper · .NET |

## Образование и опыт

**КНУ имени Тараса Шевченко** · Факультет информационных технологий · 121 «Инженерия программного обеспечения» · 2-й курс (2026).

Участвую в техническом направлении Студенческого парламента ФИТ и командных STEM-проектах. Имею опыт коммерческой разработки Telegram-ботов, технического сопровождения сообществ и веб-проектов, работы с Git, Code Review, автоматическими тестами и CI/CD.

---

**[Написать мне в Telegram](https://t.me/KroZen_Dev)** · `@KroZen_Dev` · [GitHub](https://github.com/KroZen-Dev)
