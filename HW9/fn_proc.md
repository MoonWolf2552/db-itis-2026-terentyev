# HW9: Хранимые процедуры и функции

## База данных: автосервис

Схема БД:
- **client** (client_id, full_name, phone_number, email)
- **car** (car_id, client_id, make, model, number_plate)
- **master** (master_id, full_name, specialization, phone_number)
- **order** (order_id, car_id, master_id, date_of_receipt, date_of_issue, status, price)
- **service** (service_id, title, description, price, standart_hour)
- **order_service** (order_id, servie_id, amount, actual_cots)

---

## a. Анонимный блок DO

### Запрос 1. Добавление услуги, если её ещё нет

```sql
DO $$
BEGIN
    IF NOT EXISTS (
        SELECT 1
        FROM service
        WHERE title = 'Балансировка'
    ) THEN
        INSERT INTO service (title, description, price, standart_hour)
        VALUES ('Балансировка', 'Балансировка колёс', 1200, 1);
    END IF;
END;
$$;
```

Проверка:

```sql
SELECT service_id, title, price, standart_hour
FROM service
WHERE title = 'Балансировка';
```

**Результат:**

| service_id | title | price | standart_hour |
|---:|---|---:|---:|
| 7 | Балансировка | 1200 | 1 |

**Пояснение:** блок `DO` выполняется один раз и не сохраняется в БД как объект. Если услуга уже есть, повторный запуск не создаст дубликат.

---

## b. Хранимые процедуры

### 1. Процедура закрытия заказа

```sql
CREATE OR REPLACE PROCEDURE close_order(
    p_order_id INT,
    p_issue_date DATE
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE "order"
    SET status = 'завершён',
        date_of_issue = p_issue_date
    WHERE order_id = p_order_id;
END;
$$;
```

Вызов:

```sql
CALL close_order(3, DATE '2025-10-15');
```

Проверка:

```sql
SELECT order_id, status, date_of_issue, price
FROM "order"
WHERE order_id = 3;
```

**Результат:**

| order_id | status | date_of_issue | price |
|---:|---|---|---:|
| 3 | завершён | 2025-10-15 | 3200 |

**Пояснение:** процедура изменяет данные в таблице `"order"` и не возвращает значение. Вызывается через `CALL`.

---

### 2. Процедура оформления заказа с услугой

```sql
CREATE OR REPLACE PROCEDURE create_order_with_service(
    p_car_id INT,
    p_master_id INT,
    p_receipt_date DATE,
    p_service_id INT,
    p_amount INT,
    p_actual_cost INT
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_order_id INT;
BEGIN
    INSERT INTO "order" (car_id, master_id, date_of_receipt, status, price)
    VALUES (p_car_id, p_master_id, p_receipt_date, 'в работе', p_actual_cost)
    RETURNING order_id INTO v_order_id;

    INSERT INTO order_service (order_id, servie_id, amount, actual_cots)
    VALUES (v_order_id, p_service_id, p_amount, p_actual_cost);
END;
$$;
```

Вызов:

```sql
CALL create_order_with_service(
    6, 5, DATE '2025-10-20', 1, 1, 1500
);
```

Проверка заказа:

```sql
SELECT order_id, car_id, master_id, date_of_receipt, date_of_issue, status, price
FROM "order"
WHERE car_id = 6 AND date_of_receipt = DATE '2025-10-20';
```

**Результат:**

| order_id | car_id | master_id | date_of_receipt | date_of_issue | status | price |
|---:|---:|---:|---|---|---|---:|
| 6 | 6 | 5 | 2025-10-20 | NULL | в работе | 1500 |

Проверка услуги:

```sql
SELECT order_id, servie_id, amount, actual_cots
FROM order_service
WHERE order_id = 6;
```

**Результат:**

| order_id | servie_id | amount | actual_cots |
|---:|---:|---:|---:|
| 6 | 1 | 1 | 1500 |

**Пояснение:** процедура выполняет несколько операций: создаёт заказ и связанную запись в `order_service`. `RETURNING ... INTO` сохраняет `order_id` нового заказа в переменную.

---

## c. Хранимые функции

### 1. Скалярная функция расчёта скидки

```sql
CREATE OR REPLACE FUNCTION calculate_discount(
    p_price INT,
    p_client_type TEXT
)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_client_type = 'VIP' THEN
        RETURN ROUND(p_price * 0.10, 2);
    ELSE
        RETURN ROUND(p_price * 0.05, 2);
    END IF;
END;
$$;
```

Использование в запросе:

```sql
SELECT
    order_id,
    price,
    calculate_discount(price, 'VIP') AS discount_amount
FROM "order"
WHERE order_id <= 5
ORDER BY order_id;
```

**Результат:**

| order_id | price | discount_amount |
|---:|---:|---:|
| 1 | 7500 | 750.00 |
| 2 | 18500 | 1850.00 |
| 3 | 3200 | 320.00 |
| 4 | 24000 | 2400.00 |
| 5 | 12000 | 1200.00 |

**Пояснение:** функция возвращает одно значение типа `NUMERIC` и может использоваться прямо в `SELECT`.

---

### 2. Функция, возвращающая таблицу: заказы мастера

```sql
CREATE OR REPLACE FUNCTION get_master_orders(p_master_id INT)
RETURNS TABLE (
    order_id INT,
    number_plate VARCHAR,
    price INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT o.order_id, c.number_plate, o.price
    FROM "order" o
    JOIN car c ON c.car_id = o.car_id
    WHERE o.master_id = p_master_id
    ORDER BY o.order_id;
END;
$$;
```

Вызов:

```sql
SELECT *
FROM get_master_orders(1);
```

**Результат:**

| order_id | number_plate | price |
|---:|---|---:|
| 1 | А123ВС16 | 7500 |
| 3 | В456ЕК16 | 3200 |

**Пояснение:** функция возвращает набор строк `TABLE(...)`, поэтому её можно вызывать в `FROM` как таблицу.

---

## d. Использование функции в SELECT, WHERE и ORDER BY

```sql
SELECT
    order_id,
    price,
    calculate_discount(price, 'VIP') AS discount_amount
FROM "order"
WHERE order_id <= 5
  AND calculate_discount(price, 'VIP') > 1000
ORDER BY discount_amount DESC;
```

**Результат:**

| order_id | price | discount_amount |
|---:|---:|---:|
| 4 | 24000 | 2400.00 |
| 2 | 18500 | 1850.00 |
| 5 | 12000 | 1200.00 |

**Пояснение:** результат функции используется и в `SELECT`, и в `WHERE`, и в `ORDER BY`. Это возможно, потому что функция возвращает скалярное значение.

---

## e. Просмотр существующих процедур и функций

```sql
SELECT routine_name, routine_type
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_name IN (
      'close_order',
      'create_order_with_service',
      'calculate_discount',
      'get_master_orders'
  )
ORDER BY routine_type, routine_name;
```

**Результат:**

| routine_name | routine_type |
|---|---|
| calculate_discount | FUNCTION |
| get_master_orders | FUNCTION |
| close_order | PROCEDURE |
| create_order_with_service | PROCEDURE |

**Пояснение:** `information_schema.routines` показывает сохранённые в БД процедуры и функции.

---

## f. Удаление процедур и функций

```sql
DROP PROCEDURE IF EXISTS close_order(INT, DATE);
DROP PROCEDURE IF EXISTS create_order_with_service(INT, INT, DATE, INT, INT, INT);
DROP FUNCTION IF EXISTS calculate_discount(INT, TEXT);
DROP FUNCTION IF EXISTS get_master_orders(INT);
```

Проверка:

```sql
SELECT COUNT(*) AS cnt
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_name IN (
      'close_order',
      'create_order_with_service',
      'calculate_discount',
      'get_master_orders'
  );
```

**Результат:**

| cnt |
|---:|
| 0 |

**Пояснение:** после удаления объектов в схеме `public` не остаётся ни одной из созданных процедур или функций.
