# Аудит

## Розбіжність 1 - інтерфейс вебхука

- Проблема: платіжний шлюз надає інтерфейс вебхука замість Webhook Handler
- Порушений критерій: правильність provided та required інтерфейсів, узгодженість з четвертою sequence diagram
- Як виправити: уточнити у специфікації, що Webhook Handler надає інтерфейс, а платіжний шлюз його використовує

Результат: вебхук хендлер надає інтерфейс IIncomingPaymentWebhook, а платіжний шлюз використовує його для надсилання підтвердження оплати

- [Уточнення специфікації](https://github.com/Chapyk/System-Analysis-Labs/commit/9abd9a3)
- [Виправлення діаграми](https://github.com/Chapyk/System-Analysis-Labs/commit/7753795)
- Слід AI: ai_prompts.md, діалог 2

## Розбіжність 2 - запуск таймера

- Проблема: відсутня залежність сервісу замовлень від таймера, натомість таймер використовується напряму через API
- Порушений критерій: узгодженість з другою sequence diagram та activity diagram
- Як виправити: уточнити у специфікації, що таймер запускається сервісом замовлень

Результат: прибрано залежність API від таймера та додано залежність сервісу замовлень від інтерфейсу ITimer. Збережено залежність таймера від сервісу замовлень для обробки завершення часу

- [Уточнення специфікації](https://github.com/Chapyk/System-Analysis-Labs/commit/32ff6fb)
- [Виправлення діаграми](https://github.com/Chapyk/System-Analysis-Labs/commit/03cd5ca)
- Слід AI: ai_prompts.md, діалог 3

## Розбіжність 3 - відповідальність компонентів

- Проблема: API та Webhook Handler напряму використовують сервіси, роботу яких повинен контролювати Order Service
- Порушений критерій: узгодженість з першою та четвертою sequence diagram
- Як виправити: уточнити у специфікації відповідальність сервісу замовлень

Результат: прибрано зайві залежності API та Webhook Handler. Order Service контролює оплату, створення квитків, надсилання повідомлень та створення звернень до підтримки

- [Уточнення специфікації](https://github.com/Chapyk/System-Analysis-Labs/commit/36e74b0)
- [Виправлення діаграми](https://github.com/Chapyk/System-Analysis-Labs/commit/3fc1dd7)
- Слід AI: ai_prompts.md, діалог 4

## Трасування компонентів до попередніх моделей

| Компонент | Попередня модель | Призначення |
|---|---|---|
| UI | ЛР 2, ЛР 3 | Взаємодія з користувачем |
| API / Backend | ЛР 2, NFR-02 | Обробка запитів та віртуальна черга |
| Auth Service | ЛР 1, USER; ЛР 2, NFR-04 | Авторизація користувачів |
| Catalog Service | ЛР 1, MOVIE, GENRE, SCREENING, HALL; ЛР 2, UC-1 | Перегляд фільмів та сеансів |
| Order Service | ЛР 1, ORDER; ЛР 2, FR-01–FR-07; ЛР 3, ЛР 4 | Управління замовленнями |
| Reservation Service | ЛР 1, SEAT, ORDER_SEAT; ЛР 2, FR-01, FR-06 | Бронювання та звільнення місць |
| Payment Service | ЛР 1, PAYMENT; ЛР 2, FR-03, FR-05 | Обробка платежів |
| Timer | ЛР 2, FR-06, NFR-06; ЛР 3, ЛР 4 | Контроль часу оплати |
| Webhook Handler | ЛР 2, FR-07; ЛР 3, діаграма 4 | Обробка вебхуків |
| Ticket Service | ЛР 1, TICKET; ЛР 2, FR-04 | Створення квитків |
| Notification Service | ЛР 2, FR-04; ЛР 3, діаграма 1 | Надсилання квитків |
| Support Service | ЛР 1, SUPPORT_CASE; ЛР 2, FR-07 | Створення звернень до підтримки |
| Data Access | ЛР 1, spec ЛР 5 | Спільний доступ до даних |
| Database | ЛР 1 | Збереження даних |
| Payment Gateway | ЛР 2, ЛР 3, ЛР 4 | Зовнішня обробка платежів |
| Email Service | ЛР 2, FR-04; ЛР 3, ЛР 4 | Зовнішнє надсилання повідомлень |

## Трасування залежностей

| Залежність | Джерело |
|---|---|
| UI → API | Взаємодія з користувачем, ЛР 2 та ЛР 3 |
| API → Auth, Catalog, Orders, Reservations | Вимоги та use case ЛР 2 |
| Orders → Payments | Сценарії оплати, ЛР 3 |
| Orders → Timer | Sequence diagram 2 |
| Timer → Orders | Sequence diagram 3 |
| Orders → Reservations | FR-01, FR-06; sequence diagram 3 |
| Orders → Tickets, Notifications | FR-04; sequence diagram 1 |
| Orders → Support | FR-07; sequence diagram 4 |
| Webhook → Orders | Sequence diagram 4 |
| Payments → Payment Gateway | Сценарії оплати ЛР 3 |
| Payment Gateway → Webhook | Sequence diagram 4 |
| Notifications → Email Service | FR-04 |
| Сервіси → Data Access → Database | ER модель та spec ЛР 5 |