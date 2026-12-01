# Матриця трасування

| Вимога | Use case | Сценарій | Сутності er моделі |
|---|---|---|---|
| FR-01 | UC-2, UC-3 | Бронювання місць на 10 хвилин | ORDER, SEAT, ORDER_SEAT |
| FR-02 | UC-2 | Застосування vip знижки 10% | USER, ORDER |
| FR-03 | UC-2 | Успішна оплата | ORDER, PAYMENT |
| FR-04 | UC-2 | Створення та надсилання квитків | USER, ORDER, ORDER_SEAT, TICKET |
| FR-05 | UC-2 | Відхилення оплати та повторна спроба | ORDER, PAYMENT |
| FR-06 | UC-2 | Скасування замовлення після таймауту | ORDER, PAYMENT, ORDER_SEAT |
| FR-07 | UC-4 | Запізніле підтвердження оплати | ORDER, PAYMENT, SUPPORT_CASE |
