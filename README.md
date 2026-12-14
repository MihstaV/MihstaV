### Привет! Я Михста 👋

Организатор и инструктор лазертаг-клуба «Горный Кот» в Батуми. Делаю приложения под реальные задачи:
сначала сам упираюсь в проблему на игре, потом пишу инструмент, который её решает, и проверяю его на живых играх.
Разрабатываю вместе с ИИ-ассистентом (Claude): от архитектуры и протоколов до тестов и выкладки.

*Laser-tag club organiser in Batumi building the tools the games need: native Android apps talking to hardware over Bluetooth and IR, offline-first PWAs with cloud sync, and commercial web apps.*

## Проекты

**Лазертаг**

| Проект | Что это | Стек |
|---|---|---|
| [lasertag-stats-admin](https://github.com/MihstaV/lasertag-stats-admin) | Два Android-приложения для автоматов LaserWar: считывание журналов боя по Bluetooth, деление на раунды, честный подсчёт урона, отчёты PDF и Excel; настройка автоматов, пресетов и звуков | Java, Android SDK, Bluetooth SPP |
| [lasertag-cards](https://github.com/MihstaV/lasertag-cards) | PWA клуба: карточки игроков, итоги игры, награды, разбор раундов, публичная статистика; работает на арене без интернета | JavaScript, Canvas, IndexedDB, Firebase |
| [lasertag-pult](https://github.com/MihstaV/lasertag-pult) | ИК-пульт ведущего в телефоне: команды тагерам и управление RGB-подсветкой арены | Java, Android, ИК-протоколы MilesTag 2 и NEC |

**Игры**

| Проект | Что это | Стек |
|---|---|---|
| [mafia-host](https://github.com/MihstaV/mafia-host) | Приложение ведущего «Мафии»: ночь и голосование, статистика, награды, рейтинги за месяц и сезон, игра без ведущего по QR-коду, общая база для нескольких ведущих | JavaScript, PWA, Firebase, Playwright |

**Коммерческие**

| Проект | Что это | Стек |
|---|---|---|
| [starfix-wheel-of-balance](https://github.com/MihstaV/starfix-wheel-of-balance) | PWA и Telegram Mini App для онлайн-школы: квиз, «колесо баланса», персональный маршрут, оплата, админка. Код закрыт, в репозитории описание проекта | JavaScript, Firebase, Cloudflare, Node.js, Docker |

## Чем занимаюсь

- Android-приложения без лишних зависимостей, работа с железом по Bluetooth и ИК
- PWA, которые работают без сети и синхронизируются с облаком
- Авторизация через Telegram, Google и Яндекс ID, приём оплаты, правила доступа к данным
- Автотесты: модульные, браузерные (Playwright), проверка правил Firestore
