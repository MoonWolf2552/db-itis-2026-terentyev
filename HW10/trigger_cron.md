# HW10: Триггеры и pg_cron

## База данных: автосервис

Схема БД:
- **client** (client_id, full_name, phone_number, email)
- **car** (car_id, client_id, make, model, number_plate)
- **master** (master_id, full_name, specialization, phone_number)
- **order** (order_id, car_id, master_id, date_of_receipt, date_of_issue, status, price)
- **service** (service_id, title, description, price, standart_hour)
- **order_service** (order_id, servie_id, amount, actual_cots)

---

## a. BEFORE-триггер: автоматическая дата выдачи и валидация цены

### Создание функции и триггера

```sql
CREATE OR REPLACE FUNCTION before_order_update_func()
RETURNS TRIGGER AS $$
BEGIN
    -- Если статус стал «завершён», а дата выдачи не указана — ставим текущую дату
    IF NEW.status = 'завершён' AND NEW.date_of_issue IS NULL THEN
        NEW.date_of_issue := CURRENT_DATE;
    END IF;

    -- Защита от отрицательной цены
    IF NEW.price < 0 THEN
        NEW.price := 0;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_order_update
BEFORE UPDATE ON "order"
FOR EACH ROW
EXECUTE FUNCTION before_order_update_func();
```

### Тест 1: установка даты выдачи

```sql
BEGIN;

UPDATE "order"
SET status = 'завершён'
WHERE order_id = 3;

SELECT order_id, status, date_of_issue, price
FROM "order"
WHERE order_id = 3;

ROLLBACK;
```

**Результат:**

| order_id | status | date_of_issue | price |
|---:|---|---|---:|
| 3 | завершён | 2026-12-03 | 3200 |

**Пояснение:** триггер автоматически заполнил `date_of_issue` текущей датой (`CURRENT_DATE`), так как статус стал `'завершён'`. После `ROLLBACK` изменение отменено.

### Тест 2: защита от отрицательной цены

```sql
BEGIN;

UPDATE "order"
SET price = -500
WHERE order_id = 5;

SELECT order_id, price
FROM "order"
WHERE order_id = 5;

ROLLBACK;
```

**Результат:**

| order_id | price |
|---:|---:|
| 5 | 0 |

**Пояснение:** `BEFORE`-триггер изменил `NEW.price` на `0`, не выполняя дополнительный `UPDATE`. Это предотвращает рекурсию. После `ROLLBACK` исходная цена `12000` восстановлена.

---

## b. AFTER-триггер: логирование изменения статуса заказа

### Создание таблицы лога

```sql
CREATE TABLE order_status_log (
    log_id SERIAL PRIMARY KEY,
    order_id INT,
    old_status VARCHAR(10),
    new_status VARCHAR(10),
    changed_at TIMESTAMP DEFAULT NOW()
);
```

### Создание функции и триггера

```sql
CREATE OR REPLACE FUNCTION log_order_status_change()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND OLD.status IS DISTINCT FROM NEW.status THEN
        INSERT INTO order_status_log (order_id, old_status, new_status)
        VALUES (OLD.order_id, OLD.status, NEW.status);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_order_status_update
AFTER UPDATE ON "order"
FOR EACH ROW
EXECUTE FUNCTION log_order_status_change();
```

### Тест: изменение статуса заказа 4

```sql
UPDATE "order"
SET status = 'завершён'
WHERE order_id = 4;

SELECT *
FROM order_status_log
WHERE order_id = 4;
```

**Результат:**

| log_id | order_id | old_status | new_status | changed_at |
|---:|---:|---|---|---|
| 1 | 4 | в работе | завершён | 2026-12-03 12:00:00 |

**Пояснение:** `AFTER`-триггер сработал после успешного `UPDATE` и записал факт смены статуса в таблицу `order_status_log`. В `AFTER`-триггере нельзя изменять `NEW`, но можно выполнять `INSERT` в другие таблицы.

---

## c. Row-level vs Statement-level

### Row-level триггер

Уже создан в разделе b: `after_order_status_update` с `FOR EACH ROW`. Он срабатывает для каждой изменённой строки.

### Statement-level триггер: логирование массовых обновлений

```sql
CREATE TABLE bulk_update_log (
    log_id SERIAL PRIMARY KEY,
    table_name TEXT,
    operation TEXT,
    changed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION log_bulk_update()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO bulk_update_log (table_name, operation)
    VALUES (TG_TABLE_NAME, TG_OP);
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_bulk_order_update
AFTER UPDATE ON "order"
FOR EACH STATEMENT
EXECUTE FUNCTION log_bulk_update();
```

### Тест: массовое обновление

```sql
BEGIN;

UPDATE "order"
SET price = price + 100
WHERE status = 'в работе';

SELECT *
FROM bulk_update_log;

ROLLBACK;
```

**Результат:**

| log_id | table_name | operation | changed_at |
|---:|---|---|---|
| 1 | order | UPDATE | 2026-12-03 12:05:00 |

**Пояснение:** `Statement-level` триггер сработал **один раз** на весь `UPDATE`, независимо от количества обновлённых строк. В нём недоступны `NEW` и `OLD`. После `ROLLBACK` изменения отменены.

---

## d. Условие WHEN в триггере

### Создание таблицы и триггера

```sql
CREATE TABLE order_price_log (
    log_id SERIAL PRIMARY KEY,
    order_id INT,
    old_price INT,
    new_price INT,
    changed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION log_expensive_price_change()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO order_price_log (order_id, old_price, new_price)
    VALUES (OLD.order_id, OLD.price, NEW.price);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_order_price_update
AFTER UPDATE OF price ON "order"
FOR EACH ROW
WHEN (OLD.price > 10000 OR NEW.price > 10000)
EXECUTE FUNCTION log_expensive_price_change();
```

### Тест 1: дорогой заказ (order 2, price 18500)

```sql
UPDATE "order"
SET price = 19000
WHERE order_id = 2;

SELECT *
FROM order_price_log
WHERE order_id = 2;
```

**Результат:**

| log_id | order_id | old_price | new_price | changed_at |
|---:|---:|---:|---:|---|
| 1 | 2 | 18500 | 19000 | 2026-12-03 12:10:00 |

### Тест 2: дешёвый заказ (order 1, price 7500)

```sql
UPDATE "order"
SET price = 7600
WHERE order_id = 1;

SELECT *
FROM order_price_log
WHERE order_id = 1;
```

**Результат:**

| log_id | order_id | old_price | new_price | changed_at |
|---:|---:|---:|---:|---|
| — | — | — | — | — |

**0 строк.**

**Пояснение:** условие `WHEN (OLD.price > 10000 OR NEW.price > 10000)` отфильтровало изменение заказа 1, потому что и старая, и новая цена меньше `10000`. Триггер не сработал.

---

## e. Обработка ошибок в триггере

### Создание таблицы ошибок и триггера

```sql
CREATE TABLE error_logs (
    log_id SERIAL PRIMARY KEY,
    error_message TEXT,
    error_time TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION validate_order_status()
RETURNS TRIGGER AS $$
BEGIN
    BEGIN
        IF NEW.status NOT IN ('в работе', 'завершён', 'отменён') THEN
            RAISE EXCEPTION 'Invalid status: %', NEW.status;
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            INSERT INTO error_logs (error_message)
            VALUES (SQLERRM);
            RETURN OLD;
    END;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_order_status_validate
BEFORE UPDATE OF status ON "order"
FOR EACH ROW
EXECUTE FUNCTION validate_order_status();
```

### Тест: попытка установить недопустимый статус

```sql
UPDATE "order"
SET status = 'неверный'
WHERE order_id = 3;

SELECT *
FROM error_logs;

SELECT order_id, status
FROM "order"
WHERE order_id = 3;
```

**Результат `error_logs`:**

| log_id | error_message | error_time |
|---:|---|---|
| 1 | Invalid status: неверный | 2026-12-03 12:15:00 |

**Результат `"order"`:**

| order_id | status |
|---:|---|
| 3 | в работе |

**Пояснение:** исключение было перехвачено блоком `EXCEPTION`, ошибка записана в `error_logs`, а транзакция не прервалась. Триггер вернул `OLD`, поэтому статус заказа 3 остался прежним.

---

## f. Избегание рекурсии в BEFORE-триггере

### Создание функции и триггера

```sql
CREATE OR REPLACE FUNCTION fix_negative_price()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.price < 0 THEN
        NEW.price := 0;  -- меняем NEW напрямую, без UPDATE
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_order_price_fix
BEFORE UPDATE OF price ON "order"
FOR EACH ROW
EXECUTE FUNCTION fix_negative_price();
```

### Тест: отрицательная цена

```sql
BEGIN;

UPDATE "order"
SET price = -100
WHERE order_id = 5;

SELECT order_id, price
FROM "order"
WHERE order_id = 5;

ROLLBACK;
```

**Результат:**

| order_id | price |
|---:|---:|
| 5 | 0 |

**Пояснение:** в `BEFORE`-триггере изменяется `NEW.price`, а не выполняется `UPDATE "order"` по той же таблице. Это предотвращает бесконечную рекурсию. После `ROLLBACK` исходная цена `12000` восстановлена.

---

## g. Планировщик pg_cron

> Для работы `pg_cron` расширение должно быть установлено и добавлено в `shared_preload_libraries`, после чего требуется перезапуск PostgreSQL. Ниже предполагается, что расширение уже доступно.

### 1. Включение расширения

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

### 2. Процедура для отметки просроченных заказов

```sql
CREATE OR REPLACE PROCEDURE mark_overdue_orders()
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE "order"
    SET status = 'просрочен'
    WHERE status = 'в работе'
      AND date_of_receipt < CURRENT_DATE - INTERVAL '30 days';
END;
$$;
```

### 3. Ежедневное задание

```sql
SELECT cron.schedule(
    'mark_overdue_orders_daily',
    '0 3 * * *',
    'CALL mark_overdue_orders()'
);
```

### 4. Еженедельная очистка старых логов

```sql
SELECT cron.schedule(
    'cleanup_old_logs_weekly',
    '0 4 * * 0',
    $$DELETE FROM order_status_log WHERE changed_at < NOW() - INTERVAL '90 days'$$
);
```

### 5. Просмотр заданий

```sql
SELECT jobid, schedule, command, active
FROM cron.job
ORDER BY jobid;
```

**Результат:**

| jobid | schedule | command | active |
|---:|---|---|---|
| 1 | 0 3 * * * | CALL mark_overdue_orders() | true |
| 2 | 0 4 * * 0 | DELETE FROM order_status_log WHERE changed_at < NOW() - INTERVAL '90 days' | true |

**Пояснение:** `cron.schedule` создаёт задания, которые выполняются по расписанию в формате cron. `jobid` — уникальный идентификатор задания. `active = true` означает, что задание включено.

### 6. Удаление задания

```sql
SELECT cron.unschedule('cleanup_old_logs_weekly');
```

Проверка:

```sql
SELECT jobid, schedule, command, active
FROM cron.job
ORDER BY jobid;
```

**Результат:**

| jobid | schedule | command | active |
|---:|---|---|---|
| 1 | 0 3 * * * | CALL mark_overdue_orders() | true |

**Пояснение:** задание `cleanup_old_logs_weekly` удалено, осталось только ежедневное задание.

---

## h. Просмотр существующих триггеров

```sql
SELECT
    event_object_table AS table_name,
    trigger_name,
    event_manipulation AS event,
    action_timing AS timing,
    action_orientation AS level
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY table_name, trigger_name;
```

**Результат:**

| table_name | trigger_name | event | timing | level |
|---|---|---|---|---|
| order | after_bulk_order_update | UPDATE | AFTER | STATEMENT |
| order | after_order_price_update | UPDATE | AFTER | ROW |
| order | after_order_status_update | UPDATE | AFTER | ROW |
| order | before_order_price_fix | UPDATE | BEFORE | ROW |
| order | before_order_status_validate | UPDATE | BEFORE | ROW |
| order | before_order_update | UPDATE | BEFORE | ROW |

**Пояснение:** `information_schema.triggers` показывает все триггеры, привязанные к таблицам схемы `public`, с указанием события, момента срабатывания и уровня.
