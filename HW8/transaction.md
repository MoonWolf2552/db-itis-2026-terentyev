# HW8: Транзакции

## База данных: автосервис

Схема БД:

- **client** (client_id, full_name, phone_number, email)
- **car** (car_id, client_id, make, model, number_plate)
- **master** (master_id, full_name, specialization, phone_number)
- **order** (order_id, car_id, master_id, date_of_receipt, date_of_issue, status, price)
- **service** (service_id, title, description, price, standart_hour)
- **order_service** (order_id, servie_id, amount, actual_cots)

> Таблица `"order"` используется в кавычках, так как `order` — зарезервированное слово.

---

## a. BEGIN, COMMIT, ROLLBACK, SAVEPOINT

### Пример 1. COMMIT — успешная транзакция

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (6, 5, DATE '2025-10-10', 'в работе', 5000) RETURNING order_id;

-- order_id = 6
INSERT INTO order_service (order_id, servie_id, amount, actual_cots)
VALUES (6, 1, 1, 1500);

COMMIT;
```

**Результат `RETURNING`:**

| order_id |
|---------:|
|        6 |

**Итоговое состояние заказа:**

| order_id | car_id | master_id | date_of_receipt | status   | price |
|---------:|-------:|----------:|-----------------|----------|------:|
|        6 |      6 |         5 | 2025-10-10      | в работе |  5000 |

**Итоговое состояние `order_service`:**

| order_id | servie_id | amount | actual_cots |
|---------:|----------:|-------:|------------:|
|        6 |         1 |      1 |        1500 |

**Пояснение:** обе операции — добавление заказа и связанной услуги — фиксируются одной транзакцией через `COMMIT`.

---

### Пример 2. ROLLBACK — откат транзакции

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (1, 1, DATE '2025-10-10', 'в работе', 9999);

ROLLBACK;
```

Проверка:

```sql
SELECT COUNT(*) AS cnt
FROM "order"
WHERE price = 9999;
```

**Результат:**

| cnt |
|----:|
|   0 |

**Пояснение:** после `ROLLBACK` заказ не сохранён, количество строк с ценой `9999` равно `0`.

---

### Пример 3. SAVEPOINT — частичный откат

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (4, 3, DATE '2025-10-11', 'в работе', 7000) RETURNING order_id;

-- order_id = 8
SAVEPOINT after_order;

INSERT INTO order_service (order_id, servie_id, amount, actual_cots)
VALUES (8, 999, 1, 100);
-- ОШИБКА: servie_id = 999 не существует

ROLLBACK TO SAVEPOINT after_order;

COMMIT;
```

**Результат `RETURNING`:**

| order_id |
|---------:|
|        8 |

Проверка заказа:

```sql
SELECT *
FROM "order"
WHERE order_id = 8;
```

| order_id | car_id | master_id | date_of_receipt | date_of_issue | status   | price |
|---------:|-------:|----------:|-----------------|---------------|----------|------:|
|        8 |      4 |         3 | 2025-10-11      | NULL          | в работе |  7000 |

Проверка услуги:

```sql
SELECT *
FROM order_service
WHERE order_id = 8
  AND servie_id = 999;
```

**Результат:**

| order_id | servie_id | amount | actual_cots |
|---------:|----------:|-------:|------------:|
|        — |         — |      — |           — |

**0 строк.**

**Пояснение:** `SAVEPOINT` позволяет откатить только неудачную вставку услуги, сохранив ранее добавленный заказ.

---

## b. ACID на практике

### 1. Atomicity — атомарность

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (2, 2, DATE '2025-10-12', 'в работе', 3000) RETURNING order_id;

-- order_id = 9
INSERT INTO order_service (order_id, servie_id, amount, actual_cots)
VALUES (9, 999, 1, 100);
-- ОШИБКА: servie_id = 999 не существует

ROLLBACK;
```

Проверка:

```sql
SELECT COUNT(*) AS cnt
FROM "order"
WHERE order_id = 9;
```

**Результат:**

| cnt |
|----:|
|   0 |

**Пояснение:** несмотря на успешную первую `INSERT`, после ошибки во второй операции откатилась вся транзакция. Заказ
`9` не сохранён.

---

### 2. Consistency — согласованность

```sql
BEGIN;

INSERT INTO order_service (order_id, servie_id, amount, actual_cots)
VALUES (1, 999, 1, 100);

ROLLBACK;
```

Ожидаемая ошибка:

```text
ERROR: insert or update on table "order_service" violates foreign key constraint
DETAIL: Key (servie_id)=(999) is not present in table "service".
```

Проверка:

```sql
SELECT COUNT(*) AS cnt
FROM order_service
WHERE servie_id = 999;
```

**Результат:**

| cnt |
|----:|
|   0 |

**Пояснение:** СУБД не допустила нарушение внешнего ключа. Транзакция отменена, база осталась в согласованном состоянии.

---

### 3. Isolation — изолированность

Потерянное обновление при уровне `READ COMMITTED`.

**T1:**

```sql
BEGIN;

UPDATE "order"
SET price = 8000
WHERE order_id = 3;

-- не COMMIT
```

**T2:**

```sql
BEGIN;

UPDATE "order"
SET price = 9000
WHERE order_id = 3;

-- T2 блокируется, пока T1 не завершится
```

**T1:**

```sql
COMMIT;
```

**T2:** после `COMMIT` T1 разблокируется и выполнит:

```sql
COMMIT;
```

Проверка:

```sql
SELECT price
FROM "order"
WHERE order_id = 3;
```

**Результат:**

| order_id | price |
|---------:|------:|
|        3 |  9000 |

**Пояснение:** изменение T1 (`8000`) потеряно, T2 перезаписала его значением `9000`. Это классическое потерянное
обновление.

Предотвращение через `SELECT FOR UPDATE`:

**T1:**

```sql
BEGIN;

SELECT price
FROM "order"
WHERE order_id = 3
    FOR UPDATE;

UPDATE "order"
SET price = price + 1000
WHERE order_id = 3;

COMMIT;
```

**T2:**

```sql
BEGIN;

SELECT price
FROM "order"
WHERE order_id = 3
    FOR UPDATE;
-- ждёт COMMIT T1

UPDATE "order"
SET price = price + 2000
WHERE order_id = 3;

COMMIT;
```

Проверка:

```sql
SELECT price
FROM "order"
WHERE order_id = 3;
```

**Результат:**

| order_id | price |
|---------:|------:|
|        3 |  6200 |

**Пояснение:** `FOR UPDATE` блокирует строку и не даёт потерять обновление. Если исходная цена была `3200`, после
`+1000` и `+2000` итоговая цена — `6200`.

---

### 4. Durability — надёжность

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (6, 5, DATE '2025-10-14', 'в работе', 5500) RETURNING order_id;

COMMIT;
```

Проверка после перезапуска PostgreSQL:

```sql
SELECT *
FROM "order"
WHERE price = 5500;
```

**Результат:**

| order_id | car_id | master_id | date_of_receipt | date_of_issue | status   | price |
|---------:|-------:|----------:|-----------------|---------------|----------|------:|
|       10 |      6 |         5 | 2025-10-14      | NULL          | в работе |  5500 |

**Пояснение:** после успешного `COMMIT` данные сохраняются благодаря WAL и остаются в БД даже после перезапуска сервера.

---

## c. Уровни изоляции и феномены параллельного выполнения

### 1. Грязное чтение (Dirty Read)

PostgreSQL не допускает грязное чтение ни на одном уровне изоляции.

**T1:**

```sql
BEGIN;

UPDATE "order"
SET price = 9999
WHERE order_id = 1;

-- не COMMIT
```

**T2:**

```sql
BEGIN;

SELECT price
FROM "order"
WHERE order_id = 1;

COMMIT;
```

**T1:**

```sql
ROLLBACK;
```

**Результат T2:**

| order_id | price |
|---------:|------:|
|        1 |  7500 |

**Пояснение:** T2 не увидела незафиксированное значение `9999`; она видит старое значение `7500`. Грязное чтение
предотвращено.

---

### 2. Неповторяющееся чтение (Non-repeatable Read)

При `READ COMMITTED` возможно.

**T1:**

```sql
BEGIN;

SELECT price
FROM "order"
WHERE order_id = 3;
-- 3200
```

**T2:**

```sql
BEGIN;

UPDATE "order"
SET price = 4000
WHERE order_id = 3;

COMMIT;
```

**T1:**

```sql
SELECT price
FROM "order"
WHERE order_id = 3;
-- уже 4000

COMMIT;
```

**Результат T1:**

| чтение | order_id | price |
|-------:|---------:|------:|
|      1 |        3 |  3200 |
|      2 |        3 |  4000 |

**Пояснение:** первое и второе чтения T1 возвращают разные значения — это неповторяющееся чтение.

Предотвращение на уровне `REPEATABLE READ`:

**T1:**

```sql
BEGIN
TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT price
FROM "order"
WHERE order_id = 3;
-- 3200
```

**T2:**

```sql
BEGIN;

UPDATE "order"
SET price = 5000
WHERE order_id = 3;

COMMIT;
```

**T1:**

```sql
SELECT price
FROM "order"
WHERE order_id = 3;
-- снова 3200

COMMIT;
```

**Результат T1:**

| чтение | order_id | price |
|-------:|---------:|------:|
|      1 |        3 |  3200 |
|      2 |        3 |  3200 |

**Пояснение:** на `REPEATABLE READ` T1 видит снимок данных, поэтому повторное чтение возвращает те же `3200`.

---

### 3. Фантомное чтение (Phantom Read)

**T1:**

```sql
BEGIN;

SELECT COUNT(*) AS cnt
FROM "order"
WHERE price > 5000;
-- 4
```

**T2:**

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (6, 5, DATE '2025-10-13', 'в работе', 6000);

COMMIT;
```

**T1:**

```sql
SELECT COUNT(*) AS cnt
FROM "order"
WHERE price > 5000;
-- 5

COMMIT;
```

**Результат T1:**

| чтение | cnt |
|-------:|----:|
|      1 |   4 |
|      2 |   5 |

**Пояснение:** появилась «фантомная» строка, удовлетворяющая условию `price > 5000`. На `READ COMMITTED` второй запрос
T1 увидит новую строку.

Предотвращение на `SERIALIZABLE`:

**T1:**

```sql
BEGIN
TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*) AS cnt
FROM "order"
WHERE price > 5000;
-- 4
```

**T2:**

```sql
BEGIN;

INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
VALUES (6, 5, DATE '2025-10-13', 'в работе', 6000);

COMMIT;
```

**T1:**

```sql
SELECT COUNT(*) AS cnt
FROM "order"
WHERE price > 5000;
-- снова 4

COMMIT;
```

**Результат T1:**

| чтение | cnt |
|-------:|----:|
|      1 |   4 |
|      2 |   4 |

**Пояснение:** на `SERIALIZABLE` фантомное чтение не проявляется: T1 продолжает видеть свой снимок данных.

---

### 4. Аномалия сериализации / Write Skew

Исходно считаем, что заказы `1` и `2` завершены, их сумма `26000`.

**T1:**

```sql
BEGIN;

SELECT SUM(price) AS total
FROM "order"
WHERE status = 'завершён';
-- 26000

UPDATE "order"
SET price = price + 5000
WHERE order_id = 1;

-- не COMMIT
```

**T2:**

```sql
BEGIN;

SELECT SUM(price) AS total
FROM "order"
WHERE status = 'завершён';
-- 26000, T1 ещё не зафиксирована

UPDATE "order"
SET price = price + 5000
WHERE order_id = 2;

-- не COMMIT
```

**T1:**

```sql
COMMIT;
```

**T2:**

```sql
COMMIT;
```

Проверка:

```sql
SELECT SUM(price) AS total
FROM "order"
WHERE status = 'завершён';
```

**Результат:**

| total |
|------:|
| 36000 |

**Итоговые цены завершённых заказов:**

| order_id | price |
|---------:|------:|
|        1 | 12500 |
|        2 | 23500 |

**Пояснение:** обе транзакции видели сумму `26000` и считали, что после их изменения сумма будет `31000`, но итоговая
сумма стала `36000`. Это аномалия сериализации / write skew.

На уровне `SERIALIZABLE` одна из транзакций завершится ошибкой:

```text
ERROR: could not serialize access due to read/write dependencies among transactions
```

---

## d. Практическое задание: клиент + автомобиль + заказ одной транзакцией

### 1. Успешное выполнение

```sql
BEGIN;

WITH new_client AS (
INSERT
INTO client (full_name, phone_number, email)
VALUES ('Новиков Николай Николаевич', '9998887766', 'new@mail.ru')
    RETURNING client_id
    ), new_car AS (
INSERT
INTO car (client_id, make, model, number_plate)
SELECT client_id, 'Toyota', 'Corolla', 'Т111ТТ16'
FROM new_client
    RETURNING car_id
    ), new_order AS (
INSERT
INTO "order" (car_id, master_id, date_of_receipt, status, price)
SELECT car_id, 1, DATE '2025-10-12', 'в работе', 5000
FROM new_car
    RETURNING order_id
    )
SELECT order_id
FROM new_order;

COMMIT;
```

Проверка:

```sql
SELECT cl.full_name, c.number_plate, o.order_id, o.price
FROM client cl
         JOIN car c ON c.client_id = cl.client_id
         JOIN "order" o ON o.car_id = c.car_id
WHERE cl.email = 'new@mail.ru';
```

**Результат:**

| full_name                  | number_plate | order_id | price |
|----------------------------|--------------|----------|------:|
| Новиков Николай Николаевич | Т111ТТ16     | 6        |  5000 |

**Пояснение:** клиент, автомобиль и заказ добавляются одной транзакцией и фиксируются через `COMMIT`. Значение
`order_id` зависит от предыдущих вставок; в таблице показан вариант при запуске на исходной БД.

---

### 2. Откат при ошибке

```sql
BEGIN;

WITH new_client AS (
INSERT
INTO client (full_name, phone_number, email)
VALUES ('Ошибочный Клиент', '0000000000', 'error@mail.ru')
    RETURNING client_id
    ), new_car AS (
INSERT
INTO car (client_id, make, model, number_plate)
SELECT client_id, 'Lada', 'Granta', 'О000ОО16'
FROM new_client
    RETURNING car_id
    ), new_order AS (
INSERT
INTO "order" (car_id, master_id, date_of_receipt, status, price)
SELECT car_id, 1, DATE '2025-10-12', 'в работе', 5000
FROM new_car
    RETURNING order_id
    )
INSERT
INTO order_service (order_id, servie_id, amount, actual_cots)
SELECT order_id, 999, 1, 100
FROM new_order;
-- ОШИБКА: servie_id = 999 не существует

ROLLBACK;
```

Проверка:

```sql
SELECT COUNT(*) AS cnt
FROM client
WHERE email = 'error@mail.ru';
```

**Результат:**

| cnt |
|----:|
|   0 |

**Пояснение:** из-за ошибки внешнего ключа вся транзакция откатилась: клиент, автомобиль и заказ не сохранены.
Транзакция атомарна.
