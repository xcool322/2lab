# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** [Павлик Олександр Олександрович]
**Група:** [ІПЗ-33]
**Обраний рівень складності:** [1]

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

**Завдання 1.1:** INNER JOIN - список товарів з категоріями та постачальниками

```sql
SELECT
    p.product_name,
    c.category_name,
    p.unit_price
FROM products p
INNER JOIN categories c
    ON p.category_id = c.category_id;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062557_786.jpg

```

**Пояснення:** Опишіть, що робить цей запит та які таблиці з'єднуються.



**Завдання 1.2:** LEFT JOIN - клієнти з кількістю замовлень

```sql
SELECT
    c.contact_name,
    o.order_id,
    o.order_date,
    o.order_status
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062602_101.jpg

```

**Пояснення:** Поясніть різницю між INNER JOIN та LEFT JOIN на цьому прикладі.



**Завдання 1.3:** Множинне з'єднання - детальна інформація про замовлення

```sql
SELECT
    o.order_id,
    c.contact_name,
    e.first_name,
    e.last_name,
    o.order_date,
    o.order_status
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.customer_id
INNER JOIN employees e
    ON o.employee_id = e.employee_id;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062606_435.jpg

```

**Аналіз складності:** Оцініть складність запиту та поясніть послідовність з'єднань.



#### 2. Агрегатні функції

**Завдання 2.1:** Статистика товарів за категоріями

```sql
SELECT
    COUNT(*) AS total_products,
    SUM(unit_price) AS total_price,
    AVG(unit_price) AS average_price,
    MIN(unit_price) AS min_price,
    MAX(unit_price) AS max_price
FROM products;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062608_824.jpg

```

**Завдання 2.2:** Продажі за регіонами з використанням HAVING

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS product_count
FROM categories c
LEFT JOIN products p
    ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062611_072.jpg
```

**Завдання 2.3:** Постачальники з кількістю товарів більше 2

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS product_count
FROM categories c
INNER JOIN products p
    ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
HAVING COUNT(p.product_id) > 2;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062613_896.jpg

```



#### 3. Базові підзапити

**Завдання 3.1:** Товари з ціною вище середньої по категорії

```sql
SELECT
    product_name,
    unit_price
FROM products
WHERE unit_price > (
    SELECT AVG(unit_price)
    FROM products
);

```

**Результат виконання:**
```
screenshot/IMG_20261228_062616_399.jpg

```

**Завдання 3.2:** Клієнти з замовленнями у 2024 році

```sql
SELECT
    c.contact_name,
    (
        SELECT COUNT(*)
        FROM orders o
        WHERE o.customer_id = c.customer_id
    ) AS order_count
FROM customers c;

```

**Результат виконання:**
```
screenshot/IMG_20261228_062618_236.jpg

```

**Завдання 3.3:** Товари з загальною кількістю продажів

```sql
SELECT
    contact_name,
    city
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);

```

**Результат виконання:**
```
screenshot/IMG_20261228_062621_403.jpg

```



### Рівень 2

#### 4. Складні з'єднання

**Завдання 4.1:** RIGHT JOIN - аналіз категорій та товарів

```sql
-- RIGHT JOIN код

```

**Результат виконання:**
```
-- Результат

```

**Завдання 4.2:** Self-join - співробітники та керівники

```sql
-- Self-join код

```

**Результат виконання:**
```
-- Результат

```



#### 5. Віконні функції

**Завдання 5.1:** Ранжування товарів за ціною в категоріях

```sql
-- RANK(), DENSE_RANK(), ROW_NUMBER() код

```

**Результат виконання:**
```
-- Результат

```

**Завдання 5.2:** Порівняння замовлень з попередніми датами

```sql
-- LAG(), LEAD() код

```

**Результат виконання:**
```
-- Результат

```



### Рівень 3

#### 6. Матеріалізовані представлення та рекурсивні запити

**Завдання 6.1:** Матеріалізоване представлення для аналізу продажів

```sql
-- CREATE MATERIALIZED VIEW код

```

**Пояснення:** Поясніть переваги використання матеріалізованих представлень.

**Завдання 6.2:** Рекурсивний запит для ієрархії співробітників

```sql
-- WITH RECURSIVE код

```

**Результат виконання:**
```
-- Результат

```



## Аналіз продуктивності

### Дослідження планів виконання

**Найповільніший запит:**
```sql
-- Код запиту

```

**План виконання (EXPLAIN ANALYZE):**
```
-- Результат EXPLAIN ANALYZE

```

**Запропоновані оптимізації:**
1. [Опис оптимізації 1]
2. [Опис оптимізації 2]
3. [Опис оптимізації 3]

### Створені індекси

**Індекс 1:**
```sql
-- CREATE INDEX код

```
**Обґрунтування:** [Пояснення чому цей індекс потрібен]

**Індекс 2:**
```sql
-- CREATE INDEX код

```
**Обґрунтування:** [Пояснення]



## Порівняльний аналіз

### Ефективність різних підходів

**Завдання:** Знайти топ-5 найдорожчих товарів у кожній категорії

**Підхід 1: Віконні функції**
```sql
-- Код з віконними функціями

```

**Підхід 2: Корельований підзапит**
```sql
-- Код з підзапитом

```

**Час виконання:**
- Віконні функції: [час]
- Корельований підзапит: [час]

**Висновок:** [Порівняння ефективності]



## Висновки

**Самооцінка**: [ваша оцінка роботи, 3]

**Обгрунтування**: [зроблено тільки завдання 1 рівня]
