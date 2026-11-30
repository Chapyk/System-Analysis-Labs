# Activity diagram

## Початковий код

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер і процес оплати"]

    subgraph Timer["Таймер оплати"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Оплата"]
        confirm["Користувач підтверджує оплату"]
        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        result{"Відповідь платіжного шлюзу"}
        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервіс квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]
        paymentDone([Оплату та підтвердження завершено])
        cancelled{"Замовлення має статус Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        support["Створити звернення до служби підтримки"]
        conflictDone([Обробку пізнього підтвердження завершено])
        unchanged["Не змінювати статус і не створювати квитки"]
        unchangedDone([Обробку відповіді завершено])
        pending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}
        noRetry([Гілка оплати завершена])
        noResponse["Відповіді ще немає; таймер продовжує працювати"]
        waitResponse["Очікувати відповідь платіжного шлюзу"]

        confirm --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest
        sendRequest --> result
        result -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentDone
        paid -- "Ні" --> cancelled
        cancelled -- "Так" --> conflict --> support --> conflictDone
        cancelled -- "Ні" --> unchanged --> unchangedDone
        result -- "Платіж відхилено" --> pending
        pending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> noRetry
        pending -- "Ні" --> unchanged
        result -- "Відповіді поки немає" --> noResponse --> waitResponse --> result
    end

    parallel --> timerStart
    parallel --> confirm
```

## Виправлений код - розбіжність 1

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер і процес оплати"]

    subgraph Timer["Таймер оплати"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Оплата"]
        confirm["Користувач підтверджує оплату"]
        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        result{"Відповідь платіжного шлюзу"}
        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервіс квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]
        paymentDone([Оплату та підтвердження завершено])
        cancelled{"Замовлення має статус Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        support["Створити звернення до служби підтримки"]
        conflictDone([Обробку пізнього підтвердження завершено])
        unchanged["Не змінювати статус і не створювати квитки"]
        unchangedDone([Обробку відповіді завершено])
        pending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}
        noRetry([Гілка оплати завершена])
        noResponse["Відповіді ще немає; таймер продовжує працювати"]
        waitResponse["Очікувати відповідь платіжного шлюзу"]

        confirm --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest
        sendRequest --> result
        result -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentDone
        paid -- "Ні" --> cancelled
        cancelled -- "Так" --> conflict --> support --> conflictDone
        cancelled -- "Ні" --> unchanged --> unchangedDone
        result -- "Платіж відхилено" --> pending
        pending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> noRetry
        pending -- "Ні" --> unchanged
        result -- "Відповіді поки немає" --> noResponse --> waitResponse --> result
    end

    parallel --> timerStart
    parallel --> confirm

    timerDone --> join["JOIN: дочекатися завершення обох гілок"]
    paymentDone --> join
    conflictDone --> join
    unchangedDone --> join
    noRetry --> join
```

## Виправлений код - розбіжність 2

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер і процес оплати"]

    subgraph Timer["Таймер оплати"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Оплата"]
        confirm["Користувач підтверджує оплату"]
        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        waitResponse["Очікувати відповідь платіжного шлюзу"]
        deadlineReached{"Чи минув дедлайн у 10 хвилин від створення замовлення?"}
        response{"Відповідь платіжного шлюзу"}
        noResponseDone([Очікування відповіді припинено])

        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервіс квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]
        paymentDone([Оплату та підтвердження завершено])

        cancelled{"Замовлення має статус Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        support["Створити звернення до служби підтримки"]
        conflictDone([Обробку пізнього підтвердження завершено])
        unchanged["Не змінювати статус і не створювати квитки"]
        unchangedDone([Обробку відповіді завершено])

        pending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}
        noRetry([Гілка оплати завершена])

        confirm --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest
        sendRequest --> waitResponse --> deadlineReached
        deadlineReached -- "Так" --> noResponseDone
        deadlineReached -- "Ні" --> response

        response -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentDone
        paid -- "Ні" --> cancelled
        cancelled -- "Так" --> conflict --> support --> conflictDone
        cancelled -- "Ні" --> unchanged --> unchangedDone

        response -- "Платіж відхилено" --> pending
        pending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> noRetry
        pending -- "Ні" --> unchanged
    end

    parallel --> timerStart
    parallel --> confirm

    timerDone --> join["JOIN: дочекатися завершення обох гілок"]
    paymentDone --> join
    conflictDone --> join
    unchangedDone --> join
    noRetry --> join
    noResponseDone --> join
    join --> processEnd([Кінець процесу])
```

## Виправлений код - розбіжність 3

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер, процес оплати та окрему обробку вебхуків"]

    subgraph Timer["Таймер оплати"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Основна оплата"]
        confirm["Користувач підтверджує оплату"]
        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        waitResponse["Очікувати відповідь платіжного шлюзу"]
        deadlineReached{"Дедлайн у 10 хвилин від створення замовлення минув?"}
        response{"Відповідь платіжного шлюзу надійшла?"}
        noResponse["Відповіді поки немає; таймер продовжує працювати"]
        noResponseDone([Очікування відповіді припинено])
        result{"Результат відповіді"}

        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервіс квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]
        paymentDone([Оплату та підтвердження завершено])

        pending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}
        noRetry([Гілка оплати завершена])

        confirm --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest
        sendRequest --> waitResponse --> deadlineReached

        deadlineReached -- "Так" --> noResponseDone
        deadlineReached -- "Ні" --> response
        response -- "Так" --> result
        response -- "Ні" --> noResponse --> waitResponse

        result -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentDone
        paid -- "Ні" --> noRetry

        result -- "Платіж відхилено" --> pending
        pending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> noRetry
        pending -- "Ні" --> noRetry
    end

    subgraph LateWebhook["Окрема обробка запізнілого вебхука"]
        gatewayWebhook["Платіжний шлюз: надіслати paymentSucceeded(orderId)"]
        webhookHandler["Обробник вебхуків: handlePaymentWebhook(orderId, Success)"]
        getStatus["Сервіс замовлень: отримати поточний статус замовлення"]
        cancelledStatus{"Поточний статус — Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        noTickets["Квитки не створювати"]
        support["Створити звернення до служби підтримки"]
        lateDone([Обробку запізнілого вебхука завершено])

        gatewayWebhook --> webhookHandler --> getStatus --> cancelledStatus
        cancelledStatus -- "Так" --> conflict --> noTickets --> support --> lateDone
        cancelledStatus -- "Ні" --> lateDone
    end

    parallel --> timerStart
    parallel --> confirm
    parallel --> gatewayWebhook

    timerDone --> join["JOIN: дочекатися завершення гілки таймера та основної гілки оплати"]
    paymentDone --> join
    noRetry --> join
    noResponseDone --> join
    join --> processEnd([Кінець основного процесу])
```

## Фінальний код діаграми

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер і процес оплати"]

    subgraph Timer["Гілка таймера"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Гілка оплати"]
        confirm["Користувач підтверджує оплату"]
        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        waitResponse["Очікувати відповідь платіжного шлюзу"]
        deadlineReached{"Дедлайн у 10 хвилин минув?"}
        noResponse["Відповіді ще немає; таймер продовжує працювати"]
        noResponseDone([Очікування припинено])

        response{"Відповідь платіжного шлюзу"}
        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервіс квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]
        paymentDone([Оплату та підтвердження завершено])

        unchanged["Не змінювати статус і не створювати квитки"]
        unchangedDone([Обробку відповіді завершено])

        pending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}
        noRetry([Гілка оплати завершена])

        confirm --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest

        sendRequest --> waitResponse --> deadlineReached
        deadlineReached -- "Так" --> noResponseDone
        deadlineReached -- "Ні" --> noResponse --> waitResponse

        waitResponse --> response
        response -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentDone
        paid -- "Ні" --> unchanged --> unchangedDone

        response -- "Платіж відхилено" --> pending
        pending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> noRetry
        pending -- "Ні" --> unchanged
    end

    subgraph LateWebhook["Зовнішня подія: запізнілий вебхук"]
        gatewayWebhook["Платіжний шлюз: paymentSucceeded(orderId)"]
        webhookHandler["Обробник вебхуків: handlePaymentWebhook(orderId, Success)"]
        getStatus["Сервіс замовлень: отримати поточний статус"]
        cancelledStatus{"Поточний статус — Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        noTickets["Квитки не створювати"]
        support["Створити звернення до служби підтримки"]
        lateDone([Обробку запізнілого вебхука завершено])

        gatewayWebhook --> webhookHandler --> getStatus --> cancelledStatus
        cancelledStatus -- "Так" --> conflict --> noTickets --> support --> lateDone
        cancelledStatus -- "Ні" --> lateDone
    end

    parallel --> timerStart
    parallel --> confirm

    timerDone --> join["JOIN: дочекатися двох паралельних гілок"]
    paymentDone --> join
    unchangedDone --> join
    noRetry --> join
    noResponseDone --> join
    join --> processEnd([Кінець основного процесу])

    processEnd -. "пізніше може надійти зовнішній webhook" .-> gatewayWebhook
```

## Остаточно фінальний код діаграми

```mermaid
flowchart TD
    start([Початок]) --> userCreate["Користувач створює замовлення"]
    userCreate --> createPending["Система замовлень: зберегти замовлення зі статусом Pending"]
    createPending --> parallel["ПАРАЛЕЛЬНО: запустити таймер і процес оплати"]

    subgraph Timer["Гілка таймера"]
        timerStart["Запустити таймер на 10 хвилин від створення замовлення"]
        wait10["Очікувати завершення 10 хвилин"]
        checkTimeout{"Замовлення Pending і підтвердження оплати не отримано?"}
        cancel["Скасувати замовлення лише якщо воно Pending і неоплачене"]
        cancelSuccess{"Перехід у Cancelled успішний?"}
        releaseSeats["Сервіс бронювання місць: звільнити місця"]
        noRelease["Не звільняти місця"]
        timerDone([Гілка таймера завершена])

        timerStart --> wait10 --> checkTimeout
        checkTimeout -- "Так" --> cancel --> cancelSuccess
        cancelSuccess -- "Так" --> releaseSeats --> timerDone
        cancelSuccess -- "Ні" --> noRelease --> timerDone
        checkTimeout -- "Ні" --> timerDone
    end

    subgraph Payment["Гілка оплати"]
        confirm["Користувач підтверджує оплату"]
        userDeadline{"Користувач підтвердив оплату до дедлайну?"}
        noUserAction([Дії користувача припинено після дедлайну])

        calculate["Система замовлень: розрахувати суму"]
        vip{"Користувач має VIP-статус?"}
        discount["Застосувати знижку 10%"]
        regularAmount["Використати суму без VIP-знижки"]
        sendRequest["Надіслати запит на оплату платіжному шлюзу"]
        responseOrDeadline{"Що наступило першим?"}
        noResponseDone([Очікування відповіді припинено після дедлайну])

        response{"Відповідь платіжного шлюзу"}
        transition["Перевести Pending у Paid лише за успішного підтвердження до дедлайну"]
        paid{"Перехід у Paid виконано?"}
        createTickets["Сервік квитків: створити квитки з QR-кодами"]
        emailTickets["Email-сервіс: надіслати квитки користувачу"]

        rejectedPending{"Замовлення Pending і дедлайн ще не настав?"}
        showError["Повідомити користувача про помилку та запропонувати повторити оплату"]
        retry{"Користувач повторює оплату до дедлайну?"}

        unchanged["Не змінювати статус і не створювати квитки"]
        paymentMerge["MERGE: гілка оплати завершена"]
        paymentDone([Гілка оплати завершена])

        confirm --> userDeadline
        userDeadline -- "Ні" --> noUserAction --> paymentMerge
        userDeadline -- "Так" --> calculate --> vip
        vip -- "Так" --> discount --> sendRequest
        vip -- "Ні" --> regularAmount --> sendRequest

        sendRequest --> responseOrDeadline
        responseOrDeadline -- "Дедлайн" --> noResponseDone --> paymentMerge
        responseOrDeadline -- "Відповідь отримано" --> response

        response -- "Успішна оплата" --> transition --> paid
        paid -- "Так" --> createTickets --> emailTickets --> paymentMerge
        paid -- "Ні" --> unchanged --> paymentMerge

        response -- "Платіж відхилено" --> rejectedPending
        rejectedPending -- "Так" --> showError --> retry
        retry -- "Так" --> confirm
        retry -- "Ні" --> paymentMerge
        rejectedPending -- "Ні" --> paymentMerge

        paymentMerge --> paymentDone
    end

    subgraph LateWebhook["Зовнішня подія: запізнілий вебхук"]
        gatewayWebhook["Платіжний шлюз: paymentSucceeded(orderId)"]
        webhookHandler["Обробник вебхуків: handlePaymentWebhook(orderId, Success)"]
        getStatus["Сервіс замовлень: отримати поточний статус"]
        cancelledStatus{"Поточний статус — Cancelled?"}
        conflict["Зафіксувати конфлікт; статус не змінювати"]
        noTickets["Квитки не створювати"]
        support["Створити звернення до служби підтримки"]
        lateDone([Обробку запізнілого вебхука завершено])

        gatewayWebhook --> webhookHandler --> getStatus --> cancelledStatus
        cancelledStatus -- "Так" --> conflict --> noTickets --> support --> lateDone
        cancelledStatus -- "Ні" --> lateDone
    end

    parallel --> timerStart
    parallel --> confirm

    timerDone --> join["JOIN: дочекатися двох паралельних гілок"]
    paymentDone --> join
    join --> processEnd([Кінець основного процесу])

    processEnd -. "пізніше може надійти зовнішній webhook" .-> gatewayWebhook
```
