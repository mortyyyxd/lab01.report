# Лабораторна робота 01. Робота з СУБД PostgreSQL та основи SQL

**Студент:** Пахольчук Максим
**Рівень складності:** 3 (високий)
**СУБД:** PostgreSQL (Supabase)
**База даних:** technomart

> Назви стовпців взято з методички:
> `customers(contact_name, company_name, city, phone, email, customer_type)`,
> `products(product_name, unit_price, units_in_stock, discontinued, category_id, description)`,
> `employees(first_name, last_name, phone, email, reports_to, position)`,
> `orders(order_id, customer_id, order_date, shipped_date, status)`.
> Перед запуском перевірте точні назви в Table Editor, зокрема стовпець посади співробітника (`position` або `title`), і за потреби замініть їх.

---

## 1. Підготовка середовища

1. Зареєстровано акаунт на supabase.com, створено проєкт PostgreSQL, збережено пароль БД.
2. Імпортовано файл `technomart.sql` через SQL Editor.
3. Перевірено створення таблиць у Table Editor.


### Дослідження структури БД

```sql
-- Перелік таблиць схеми public
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;

-- Стовпці та типи даних усіх таблиць
SELECT table_name, column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```


---

## 2. Рівень 1

### 2.1 Основні SELECT

```sql
-- 1.1 Усі записи таблиці customers
SELECT * FROM customers;

-- 1.2 Назви товарів і ціни
SELECT product_name, unit_price FROM products;

-- 1.3 Контактні дані співробітників
SELECT first_name, last_name, phone, email FROM employees;
```

### 2.2 Прості умови WHERE

```sql
-- 1.4 Клієнти з Києва
SELECT * FROM customers WHERE city = 'Київ';

-- 1.5 Товари дорожчі за 25000 грн
SELECT product_name, unit_price FROM products WHERE unit_price > 25000;

-- 1.6 Доставлені замовлення
SELECT * FROM orders WHERE status = 'delivered';

-- 1.7 Співробітники відділу продажів (посада містить "продаж")
SELECT first_name, last_name, position
FROM employees
WHERE position ILIKE '%продаж%';  -- ILIKE: незалежно від регістру
```

### 2.3 Сортування ORDER BY

```sql
-- 1.8 Товари за зростанням ціни
SELECT product_name, unit_price FROM products ORDER BY unit_price ASC;

-- 1.9 Клієнти за алфавітом (контактна особа)
SELECT contact_name, city FROM customers ORDER BY contact_name;

-- 1.10 Замовлення від найновіших до найстаріших
SELECT * FROM orders ORDER BY order_date DESC;
```

### 2.4 LIMIT

```sql
-- 1.11 Топ-10 найдорожчих товарів
SELECT product_name, unit_price FROM products ORDER BY unit_price DESC LIMIT 10;

-- 1.12 5 останніх замовлень
SELECT * FROM orders ORDER BY order_date DESC LIMIT 5;

-- 1.13 Перші 8 клієнтів за алфавітом
SELECT contact_name, city FROM customers ORDER BY contact_name LIMIT 8;
```


---

## 3. Рівень 2

### 3.1 LIKE

```sql
-- 2.1 Клієнти, імена яких починаються на "Іван"
SELECT contact_name, city FROM customers WHERE contact_name LIKE 'Іван%';

-- 2.2 Товари зі словом "phone" або "телефон" (без урахування регістру)
SELECT product_name, unit_price
FROM products
WHERE product_name ILIKE '%phone%' OR product_name ILIKE '%телефон%';
```

**Власні запити з LIKE**

```sql
-- 2.3 (початок) Товари бренду Samsung.
-- Бізнес-логіка: менеджер аналізує асортимент одного бренду, бренд зазвичай стоїть на початку назви.
SELECT product_name, unit_price FROM products WHERE product_name ILIKE 'samsung%';

-- 2.4 (кінець) Клієнти з прізвищами на "-енко".
-- Бізнес-логіка: сегментація за типовими українськими прізвищами для персоналізованої розсилки.
SELECT contact_name, city FROM customers WHERE contact_name LIKE '%енко';

-- 2.5 (містить) Клієнти з поштою на gmail.
-- Бізнес-логіка: оцінка частки клієнтів, яких можна охопити email-маркетингом через Gmail.
SELECT contact_name, email FROM customers WHERE email ILIKE '%@gmail.com';
```

### 3.2 AND, OR, NOT

```sql
-- 2.6 Товари дорожчі за 15000 і дешевші за 50000
SELECT product_name, unit_price
FROM products
WHERE unit_price > 15000 AND unit_price < 50000;

-- 2.7 Юридичні особи з Києва або Львова
SELECT contact_name, company_name, city
FROM customers
WHERE (city = 'Київ' OR city = 'Львів')
  AND customer_type = 'company';
```

**Власні запити**

```sql
-- 2.8 Товари в наявності та не зняті з виробництва.
-- Бізнес-логіка: каталог для сайту, де показуємо лише те, що можна купити.
SELECT product_name, unit_price, units_in_stock
FROM products
WHERE units_in_stock > 0 AND NOT discontinued;

-- 2.9 Клієнти НЕ з Києва, які мають email.
-- Бізнес-логіка: регіональна email-кампанія без столиці.
SELECT contact_name, city, email
FROM customers
WHERE city <> 'Київ' AND email IS NOT NULL;

-- 2.10 Дешеві (до 3000) або дуже дорогі (понад 80000) товари, що є на складі.
-- Бізнес-логіка: масовий та преміальний сегменти без середнього; склад перевіряємо для обох.
SELECT product_name, unit_price, units_in_stock
FROM products
WHERE (unit_price < 3000 OR unit_price > 80000)
  AND units_in_stock > 0;

-- 2.11 Доставлені замовлення за останній рік.
-- Бізнес-логіка: успішні продажі за поточний період для звіту керівництву.
SELECT order_id, customer_id, order_date
FROM orders
WHERE status = 'delivered'
  AND order_date >= CURRENT_DATE - INTERVAL '1 year';
```

### 3.3 IN, BETWEEN, IS NULL

```sql
-- 2.12 Клієнти з великих міст
SELECT contact_name, city
FROM customers
WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро');

-- 2.13 Товари від 10000 до 30000 грн (межі включено)
SELECT product_name, unit_price
FROM products
WHERE unit_price BETWEEN 10000 AND 30000;
```

**Власні запити**

```sql
-- IN №1: замовлення у статусах, що потребують уваги логіста.
SELECT order_id, status, order_date
FROM orders
WHERE status IN ('pending', 'processing', 'shipped');

-- IN №2: товари трьох перших категорій.
-- Бізнес-логіка: звіт по ключових категоріях.
SELECT product_name, category_id, unit_price
FROM products
WHERE category_id IN (1, 2, 3);

-- BETWEEN №1: замовлення за IV квартал 2024.
-- Бізнес-логіка: квартальна звітність.
SELECT order_id, order_date, status
FROM orders
WHERE order_date BETWEEN '2024-10-01' AND '2024-12-31';

-- BETWEEN №2: товари із залишком від 1 до 5 шт.
-- Бізнес-логіка: позиції, що закінчуються, потрібне поповнення.
SELECT product_name, units_in_stock
FROM products
WHERE units_in_stock BETWEEN 1 AND 5
ORDER BY units_in_stock;

-- IS NULL №1: замовлення, які ще не відправлені.
SELECT order_id, order_date
FROM orders
WHERE shipped_date IS NULL;

-- IS NOT NULL №2: клієнти-компанії (заповнена назва компанії).
SELECT contact_name, company_name
FROM customers
WHERE company_name IS NOT NULL;
```

### 3.4 Комбінування умов (5 запитів)

```sql
-- К1 (LIKE + AND/OR): Apple або Samsung у наявності.
-- Бізнес-логіка: популярні бренди, які можна продати прямо зараз.
SELECT product_name, unit_price
FROM products
WHERE (product_name ILIKE '%apple%' OR product_name ILIKE '%samsung%')
  AND units_in_stock > 0;

-- К2 (BETWEEN + IN): середній ціновий сегмент у ключових категоріях.
SELECT product_name, category_id, unit_price
FROM products
WHERE unit_price BETWEEN 10000 AND 40000
  AND category_id IN (1, 2, 3);

-- К3 (IN + IS NOT NULL + LIKE): клієнти великих міст з Gmail.
SELECT contact_name, city, email
FROM customers
WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро')
  AND email ILIKE '%@gmail.com';

-- К4 (IS NULL + AND): активні товари без опису.
-- Бізнес-логіка: контент-менеджеру потрібно додати описи для товарів, що продаються.
SELECT product_name, unit_price
FROM products
WHERE description IS NULL
  AND NOT discontinued;

-- К5 (BETWEEN + NOT IN + IS NOT NULL): замовлення 2024 року, що не скасовані, але вже відправлені.
SELECT order_id, order_date, shipped_date, status
FROM orders
WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31'
  AND status NOT IN ('cancelled')
  AND shipped_date IS NOT NULL;
```

### 3.5 Складне сортування та пагінація

```sql
-- С1: категорія за зростанням, у межах категорії ціна за спаданням.
SELECT category_id, product_name, unit_price
FROM products
ORDER BY category_id ASC, unit_price DESC;

-- С2: клієнти за типом, містом, потім за іменем.
SELECT customer_type, city, contact_name
FROM customers
ORDER BY customer_type, city, contact_name;

-- С3: замовлення: спочатку за статусом, потім від новіших до старіших.
SELECT order_id, status, order_date
FROM orders
ORDER BY status, order_date DESC;

-- Пагінація, сторінка 2 (розмір 10): OFFSET = (2-1)*10 = 10
SELECT product_name, unit_price
FROM products
ORDER BY product_name
LIMIT 10 OFFSET 10;

-- Пагінація, сторінка 3 списку клієнтів (розмір 8): OFFSET = (3-1)*8 = 16
SELECT contact_name, city
FROM customers
ORDER BY contact_name
LIMIT 8 OFFSET 16;
```


---

## 4. Рівень 3

### 4.1 Складні комбінації LIKE з логічними операторами

```sql
-- 3.1 Samsung або Apple, але не чохли
SELECT product_name, unit_price
FROM products
WHERE (product_name ILIKE '%samsung%' OR product_name ILIKE '%apple%')
  AND product_name NOT ILIKE '%чохол%';
```

**Власні запити**

```sql
-- L1: смартфони й планшети, крім аксесуарів.
-- Бізнес-логіка: основні продукти без дрібних аксесуарів для аналізу виручки.
SELECT product_name, unit_price
FROM products
WHERE (product_name ILIKE '%phone%' OR product_name ILIKE '%телефон%' OR product_name ILIKE '%планшет%')
  AND product_name NOT ILIKE '%чохол%'
  AND product_name NOT ILIKE '%скло%'
  AND product_name NOT ILIKE '%кабель%';

-- L2: клієнти з прізвищами на "-енко" або "-чук" не з Києва.
-- Бізнес-логіка: регіональна кампанія для носіїв типових прізвищ.
SELECT contact_name, city
FROM customers
WHERE (contact_name ILIKE '%енко' OR contact_name ILIKE '%чук')
  AND city <> 'Київ';

-- L3: клієнти з корпоративною поштою (не безкоштовні сервіси).
-- Бізнес-логіка: B2B-контакти, які найімовірніше є діловими.
SELECT contact_name, company_name, email
FROM customers
WHERE email IS NOT NULL
  AND email NOT ILIKE '%@gmail.com'
  AND email NOT ILIKE '%@ukr.net'
  AND email NOT ILIKE '%@yahoo.com';

-- L4: ноутбуки та монітори, які мають "pro" в назві, у наявності.
-- Бізнес-логіка: професійна лінійка для робочих місць.
SELECT product_name, unit_price, units_in_stock
FROM products
WHERE (product_name ILIKE '%ноутбук%' OR product_name ILIKE '%монітор%')
  AND product_name ILIKE '%pro%'
  AND units_in_stock > 0;
```

### 4.2 Вкладені логічні умови

```sql
-- 3.2 Дорожчі за 20000 (категорії 1 або 2) АБО дешевші за 5000 (будь-яка категорія)
SELECT product_name, category_id, unit_price
FROM products
WHERE (unit_price > 20000 AND category_id IN (1, 2))
   OR unit_price < 5000;
```

**Власні запити**

```sql
-- N1: клієнти, які є або київськими компаніями, або приватними особами з Львова чи Одеси.
-- Бізнес-логіка: два різні сценарії обслуговування в одній вибірці.
SELECT contact_name, city, customer_type
FROM customers
WHERE (city = 'Київ' AND customer_type = 'company')
   OR (city IN ('Львів', 'Одеса') AND customer_type <> 'company');

-- N2: товари, які треба прибрати з вітрини:
-- або зняті з виробництва, або (закінчились і дешеві).
SELECT product_name, unit_price, units_in_stock, discontinued
FROM products
WHERE discontinued
   OR (units_in_stock = 0 AND unit_price < 5000);

-- N3: проблемні замовлення: або давно не відправлені,
-- або скасовані після того, як були відправлені.
SELECT order_id, order_date, shipped_date, status
FROM orders
WHERE (shipped_date IS NULL AND order_date < CURRENT_DATE - INTERVAL '14 days'
       AND status <> 'cancelled')
   OR (status = 'cancelled' AND shipped_date IS NOT NULL);
```

### 4.3 Комплексні аналітичні запити

```sql
-- A1: звіт товарів із 6 умовами фільтрації.
-- Бізнес-логіка: перелік товарів для акції «Топ середнього сегмента»:
-- активні, у наявності, середня ціна, без аксесуарів, з описом, із ключових категорій.
SELECT
    product_name   AS "Назва",
    unit_price     AS "Ціна, грн",
    units_in_stock AS "На складі",
    category_id    AS "Категорія"
FROM products
WHERE unit_price BETWEEN 15000 AND 45000        -- 1) середній сегмент
  AND NOT discontinued                           -- 2) товар активний
  AND units_in_stock > 0                         -- 3) є в наявності
  AND product_name NOT ILIKE '%чохол%'           -- 4) без аксесуарів
  AND description IS NOT NULL                    -- 5) заповнений опис
  AND category_id IN (1, 2, 3)                   -- 6) ключові категорії
ORDER BY unit_price DESC
LIMIT 10;

-- A2: аналіз клієнтської бази з сегментацією.
-- Бізнес-логіка: відділ маркетингу розподіляє клієнтів за цінністю для різних кампаній.
SELECT
    contact_name,
    city,
    customer_type,
    CASE
        WHEN customer_type = 'company' AND city = 'Київ' THEN 'VIP корпоративний клієнт'
        WHEN customer_type = 'company'                   THEN 'Корпоративний клієнт'
        WHEN city IN ('Київ', 'Харків', 'Львів')         THEN 'Клієнт великого міста'
        ELSE 'Регіональний клієнт'
    END AS сегмент
FROM customers
WHERE email IS NOT NULL                 -- можна зв'язатися
  AND phone IS NOT NULL                 -- є телефон
  AND contact_name NOT ILIKE '%тест%'   -- виключаємо тестові записи
ORDER BY customer_type DESC, city, contact_name;
```

### 4.4 Дослідження даних та пошук закономірностей

#### Аналіз товарів за ціновими сегментами

```sql
-- P1: присвоєння цінового сегмента кожному товару.
-- Бізнес-логіка: прозора градація каталогу для маркетингу.
SELECT
    product_name,
    unit_price,
    CASE
        WHEN unit_price < 5000  THEN 'Бюджетний'
        WHEN unit_price < 20000 THEN 'Середній'
        WHEN unit_price < 50000 THEN 'Преміум'
        ELSE 'Люкс'
    END AS price_segment
FROM products
ORDER BY unit_price;

-- P2: скільки товарів у кожному сегменті.
-- Бізнес-логіка: збалансованість асортименту; чи не забагато товарів в одному сегменті.
SELECT
    CASE
        WHEN unit_price < 5000  THEN 'Бюджетний'
        WHEN unit_price < 20000 THEN 'Середній'
        WHEN unit_price < 50000 THEN 'Преміум'
        ELSE 'Люкс'
    END AS price_segment,
    COUNT(*) AS products_count
FROM products
GROUP BY price_segment
ORDER BY MIN(unit_price);

-- P3: вартість складських запасів по сегментах (ціна × залишок).
-- Бізнес-логіка: у якому сегменті заморожено найбільше коштів.
SELECT
    CASE
        WHEN unit_price < 5000  THEN 'Бюджетний'
        WHEN unit_price < 20000 THEN 'Середній'
        WHEN unit_price < 50000 THEN 'Преміум'
        ELSE 'Люкс'
    END AS price_segment,
    SUM(unit_price * units_in_stock) AS inventory_value
FROM products
WHERE NOT discontinued
GROUP BY price_segment
ORDER BY inventory_value DESC;

-- P4: люксові товари, що не продаються (залишок понад 10 шт).
-- Бізнес-логіка: кандидати на знижку, бо дорогий товар довго лежить на складі.
SELECT product_name, unit_price, units_in_stock
FROM products
WHERE unit_price >= 50000 AND units_in_stock > 10
ORDER BY units_in_stock DESC;
```

#### Географічний розподіл клієнтів

```sql
-- G1: кількість клієнтів по містах.
-- Бізнес-логіка: де зосереджена клієнтська база.
SELECT city, COUNT(*) AS customers_count
FROM customers
GROUP BY city
ORDER BY customers_count DESC;

-- G2: міста, де лише один клієнт.
-- Бізнес-логіка: «білі плями» з потенціалом росту.
SELECT city, COUNT(*) AS customers_count
FROM customers
GROUP BY city
HAVING COUNT(*) = 1
ORDER BY city;

-- G3: співвідношення компаній і приватних осіб у великих містах.
SELECT city, customer_type, COUNT(*) AS cnt
FROM customers
WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро', 'Львів')
GROUP BY city, customer_type
ORDER BY city, customer_type;

-- G4: клієнти західних областей (вибірка міст) для відкриття складу.
-- Бізнес-логіка: оцінка доцільності регіонального складу.
SELECT contact_name, city, customer_type
FROM customers
WHERE city IN ('Львів', 'Івано-Франківськ', 'Ужгород', 'Тернопіль', 'Луцьк', 'Рівне')
ORDER BY city, contact_name;

-- G5: клієнти поза Києвом з повними контактами.
SELECT contact_name, city, phone, email
FROM customers
WHERE city <> 'Київ' AND phone IS NOT NULL AND email IS NOT NULL
ORDER BY city;
```

#### Часові патерни в замовленнях

```sql
-- T1: кількість замовлень по місяцях.
-- Бізнес-логіка: сезонність продажів.
SELECT DATE_TRUNC('month', order_date) AS month, COUNT(*) AS orders_count
FROM orders
GROUP BY month
ORDER BY month;

-- T2: розподіл замовлень за днями тижня (1 = пн ... 7 = нд).
-- Бізнес-логіка: коли найбільше навантаження на менеджерів.
SELECT EXTRACT(ISODOW FROM order_date) AS weekday, COUNT(*) AS orders_count
FROM orders
GROUP BY weekday
ORDER BY weekday;

-- T3: середній час від замовлення до відправлення (у днях) по статусах.
-- Бізнес-логіка: ефективність логістики.
SELECT status, ROUND(AVG(shipped_date - order_date), 1) AS avg_days_to_ship
FROM orders
WHERE shipped_date IS NOT NULL
GROUP BY status;

-- T4: замовлення, оформлені на вихідних.
SELECT order_id, order_date
FROM orders
WHERE EXTRACT(ISODOW FROM order_date) IN (6, 7)
ORDER BY order_date DESC;
```

### 4.5 Креативні завдання (5 запитів)

```sql
-- C1: «Подарунковий набір до 20000 грн».
-- Бізнес-логіка: пропонуємо клієнту товари, які можна купити разом у межах бюджету:
-- беремо дешеві активні позиції, що є в наявності, від найдорожчих.
SELECT product_name, unit_price
FROM products
WHERE unit_price <= 20000 AND units_in_stock > 0 AND NOT discontinued
ORDER BY unit_price DESC
LIMIT 5;

-- C2: ціна з ПДВ та вартість запасів, сортування за вартістю запасів.
-- Бізнес-логіка: бухгалтерія оцінює склад з урахуванням податку.
SELECT
    product_name,
    unit_price,
    ROUND(unit_price * 1.2, 2)        AS price_with_vat,
    unit_price * units_in_stock       AS inventory_value
FROM products
WHERE NOT discontinued
ORDER BY inventory_value DESC
LIMIT 10;

-- C3: клієнти без email і без телефону: «втрачені» для комунікації.
-- Бізнес-логіка: служба якості даних має зв'язатися з ними іншим каналом.
SELECT contact_name, city
FROM customers
WHERE email IS NULL AND phone IS NULL;

-- C4: співробітники без керівника та їхні колеги з посадою «директор» або «керівник».
-- Бізнес-логіка: побудова верхівки оргструктури.
SELECT first_name, last_name, position
FROM employees
WHERE reports_to IS NULL
   OR position ILIKE '%директор%'
   OR position ILIKE '%керівник%'
ORDER BY reports_to NULLS FIRST;

-- C5: заміна NULL значеннями за замовчуванням та пагінація каталогу.
-- Бізнес-логіка: сторінка 2 каталогу для сайту, де відсутній опис замінено заглушкою.
SELECT
    product_name,
    unit_price,
    COALESCE(description, 'Опис відсутній') AS product_description
FROM products
WHERE NOT discontinued
ORDER BY product_name
LIMIT 12 OFFSET 12;
```


---

## 5. Відповіді на контрольні запитання

1. **SQL** — стандартна мова для роботи з реляційними БД. Вона декларативна: ми описуємо *що* отримати (`SELECT ... WHERE ...`), а не *як* (цикли, перебір), на відміну від імперативних мов (Python, C).
2. **Порядок виконання:** FROM → WHERE → SELECT → ORDER BY → LIMIT. Через це псевдонім із SELECT не можна використати у WHERE, але можна в ORDER BY.
3. `=` порівнює точно, `LIKE` шукає за шаблоном. Для точного значення (`city = 'Київ'`), для часткового збігу — `LIKE`.
4. `%` — будь-яка кількість символів (зокрема нуль), `_` — рівно один символ. Комбінувати можна: `'+380__________'`, `'І_ан%'`.
5. `NULL` означає «невідомо», тому порівняння `= NULL` дає NULL (трактується як false). Правильно: `IS NULL` / `IS NOT NULL`.
6. `AND` — усі умови істинні, `OR` — хоча б одна. `AND` має вищий пріоритет, тому `A OR B AND C` = `A OR (B AND C)`.
7. `BETWEEN` завжди включає межі. Для виключення: `> a AND < b`.
8. `LIMIT` обмежує кількість рядків, `OFFSET` пропускає їх. `OFFSET = (сторінка − 1) × розмір_сторінки`.
9. Без `ORDER BY` порядок рядків не гарантований, тож `LIMIT` поверне довільні записи, а результат може змінюватися між запусками.
10. `LIKE` чутливий до регістру, `ILIKE` ні (лише PostgreSQL). `ILIKE` зручний для пошуку за введеним користувачем текстом.
11. За замовчуванням у PostgreSQL `NULL` вважається більшим за всі значення (при `ASC` йде в кінці). Змінити можна через `NULLS FIRST` / `NULLS LAST`.
12. Приклад: потрібні товари категорій 1 або 2 дорожчі за 20000. Запит `category_id = 1 OR category_id = 2 AND unit_price > 20000` через пріоритет поверне *усі* товари категорії 1 незалежно від ціни. Правильно: `(category_id = 1 OR category_id = 2) AND unit_price > 20000`.

---

## 6. Висновки

У роботі освоєно підключення до хмарної СУБД Supabase, дослідження структури БД через `information_schema`, а також базові й складні SELECT-запити: фільтрація (`WHERE`, `LIKE/ILIKE`, `IN`, `BETWEEN`, `IS NULL`), логічні оператори з групуванням дужками, сортування за кількома полями, `LIMIT/OFFSET` для пагінації. Для аналітичних запитів додатково застосовано `CASE`, `COALESCE`, `GROUP BY` та функції дат. Усі запити супроводжені коментарями з бізнес-логікою.
