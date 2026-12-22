# sql запрос для создания таблицы

```sql
create table products (
	id uuid primary key, 
	created_at timestamp not null,
	category_id text not null,
	name text not null,
	seller_rating int not null, 
	seller_name text not null,
    price int not null
)
```

## Запрос на заполнение таблицы products

``` sql
insert into products (
	id,
    created_at,
    category_id,
    name,
	seller_rating,
    seller_name
) values (
	gen_random_uuid(), 
	now(), 
	'hair_care',
    'спрей от выпадения волос',
    1,
    'Подружка'

),
(
	gen_random_uuid(), 
	now(), 
	'facial_care',
    'крем от морщин',
    5,
    'Золотое яблоко'
) 
```

## Исследование индексов

Основной скрипт, который вставит в таблицу данные. Названия товаров будут часто повторяться, поэтому селективность sql-запроса c фильтром по имени товара будет низкой.

``` sql
DO $$
DECLARE
    -- Количество строк для генерации
    rows_count INTEGER := 1000000;

    -- 20 продавцов
    sellers TEXT[] := ARRAY[
        'Золотое яблоко',
        'Подружка',
        'Лэтуаль',
        'Рив Гош',
        'Иль де Ботэ',
        'Магнит Косметик',
        'Улыбка радуги',
        'Лента',
        'Ашан',
        'Перекрёсток',
        'Wildberries',
        'Ozon',
        'Яндекс Маркет',
        'Ламода',
        'Beauty Store',
        'Cosmo Shop',
        'Beauty Market',
        'Косметичка',
        'Мир косметики',
        'Эстель'
    ];

    -- 10 категорий
    categories TEXT[] := ARRAY[
        'hair_care',
        'facial_care',
        'body_care',
        'perfumery',
        'makeup',
        'nail_care',
        'oral_care',
        'sun_care',
        'men_care',
        'accessories'
    ];

    -- Названия товаров
    product_names TEXT[] := ARRAY[
        'спрей для волос',
        'спрей от выпадения волос',
        'крем от морщин',
        'крем от прыщей',
        'солнцезащитный крем',
        'солнцезащитный крем для тела',
        'крем для ног',
        'мужские духи',
        'женские духи',
        'шампунь',
        'бальзам для волос',
        'маска для лица',
        'лосьон для тела',
        'тональный крем',
        'лак для ногтей',
        'зубная паста',
        'средство для умывания',
        'крем для рук',
        'дезодорант',
        'набор косметики'
    ];

BEGIN
    INSERT INTO products (
        id,
        created_at,
        category_id,
        name,
        seller_rating,
        seller_name,
        price
    )
    SELECT
        gen_random_uuid(),

        -- Случайная дата за последние 365 дней
        NOW() - (RANDOM() * INTERVAL '365 days'),

        -- Случайная категория
        categories[1 + FLOOR(RANDOM() * ARRAY_LENGTH(categories, 1))::INTEGER],

        -- Случайное название товара
        product_names[1 + FLOOR(RANDOM() * ARRAY_LENGTH(product_names, 1))::INTEGER],

        -- Случайный рейтинг от 1 до 5
        1 + FLOOR(RANDOM() * 5)::INTEGER,

        -- Случайный продавец
        sellers[1 + FLOOR(RANDOM() * ARRAY_LENGTH(sellers, 1))::INTEGER],

        -- Случайная цена от 200 до 90 000 рублей
        200 + FLOOR(RANDOM() * 89801)::INTEGER

    FROM GENERATE_SERIES(1, rows_count);

END $$;
```

Дополнительный скрипт, который добавит в таблицу несколько товаров с уникальными названиями. Запрос с фильтрацией по таким товарам будет иметь высокую селективность.

``` sql
INSERT INTO products (
    id,
    created_at,
    category_id,
    name,
    seller_rating,
    seller_name,
    price
)
VALUES
(
    gen_random_uuid(),
    NOW(),
    'hair_care',
    'Уникальный восстанавливающий эликсир Keratin X900',
    5,
    'Золотое яблоко',
    500
),
(
    gen_random_uuid(),
    NOW(),
    'facial_care',
    'Эксклюзивная сыворотка против пигментации Lumiere Z731',
    4,
    'Подружка',
    800
),
(
    gen_random_uuid(),
    NOW(),
    'body_care',
    'Редкий увлажняющий бальзам Arctic Bloom Q582',
    5,
    'Лэтуаль',
    900
),
(
    gen_random_uuid(),
    NOW(),
    'perfumery',
    'Авторский парфюм Midnight Velvet P419',
    3,
    'Рив Гош',
    1000
),
(
    gen_random_uuid(),
    NOW(),
    'sun_care',
    'Защитный крем Solar Shield Ultra M267',
    5,
    'Иль де Ботэ',
    600
);
```

Запросить план выполнения и фактическое время выполнения запроса.

``` sql
explain analyze
select * from products
where name = 'спрей для волос'
```

Запросить только план запроса, основанный на статистике postgres.

``` sql
explain
select * from products
where name = 'спрей для волос'
```

Создадим индекс на колонку name

``` sql
-- создать индекс
create index products_name_idx on products (name);

-- удалить индекс
drop index products_name_idx;
```

Выполним запросы для тестирования индекса

``` sql
-- запрос с низкой селективностью
explain
select * from products
where name = 'крем для ног'

-- запрос с высокой селективностью
explain
select * from products
where name = 'Защитный крем Solar Shield Ultra M267'
```

## Покрытие индексами запросов API

Фильтр по name

``` json
{
    "name": "Защитный крем Solar Shield Ultra M267",
    "limit": 10,
    "offset": 0,
}
```

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where name = 'Защитный крем Solar Shield Ultra M267'
order by created_at desc 
limit 10 
offset 0 
```

``` sql 
-- Составной индекс (покрывает более, чем одно поле)
create index products_name_created_at_idx on products (name, created_at);

```

Фильтр по name и seller_name

``` json
{
    "name": "Редкий увлажняющий бальзам Arctic Bloom Q582",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "offset": 0,
}
```

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where name = 'Редкий увлажняющий бальзам Arctic Bloom Q582' 
    and seller_name = 'Лэтуаль'
order by created_at desc 
limit 10 
offset 0 
```
Из анализа `explain analyze` установлено, что индекса по имени продукта достаточно для высокой скорости выполнения такого запроса. При условии. что offset равен 0.


Фильтр по category_id и seller_name

``` json
{
    "category_id": "hair_care",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "offset": 0,
}
```

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where category_id = 'hair_care'
    and seller_name = 'Лэтуаль'
order by created_at desc 
limit 10 
offset 0 
```

``` sql 
-- Составной индекс (покрывает более, чем одно поле)
create index products_category_id_created_at_idx on products (category_id, created_at);
```

### Оптимизация пагинации - пагинация по курсору

Тело запроса примет вид

``` sh
# первый запрос
{
    "category_id": "hair_care",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "cursor": "9999-12-12 00:00:00.000@ffffffff-ffff-ffff-ffff-ffffffffffff",
}

# первая страница ответ
{
    "limit": 10,
    "cursor": "2026-12-20 17:00:21.923@5ce8c464-8463-472e-a8a3-a56430c25087", 
    "products": [
        {
            "id": "5ce8c464-8463-472e-a8a3-a56430c25087", 
            "created_at": "2026-12-20 17:00:21.923",
            "category_id": "hair care",
            "name": "спрей для волос",
            "seller_rating": 1, 
            "seller_name": "Золотое яблоко",
        }
    ]
}

# второй запрос (вторая страница)
{
    "category_id": "hair_care",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "cursor": "2026-12-20 17:00:21.923@5ce8c464-8463-472e-a8a3-a56430c25087",
}
```

sql запрос будет иметь вид

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where category_id = 'hair_care'
    and seller_name = 'Лэтуаль'
    and (created_at, id) < ('2026-12-20 17:00:21.923', 'ff80869b-13e8-4918-b7f0-47688db6d677')
order by created_at desc 
limit 10
```

Покроем данный запрос индексом

``` sql
create index products_category_id_created_at_desc_id_desc_idx on products(category_id, created_at desc, id desc);
```

### Оптимизация пагинация - сортировка по рейтингу

Тело запроса примет вид

``` sh
# первый запрос
{
    "name": "женские духи",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "sort": "rating",
    "offset": 0,
}

# первая страница ответ
{
    "limit": 10,
    "offset": 0, 
    "products": [
        {
            "id": "5ce8c464-8463-472e-a8a3-a56430c25087", 
            "created_at": "2026-12-20 17:00:21.923",
            "category_id": "hair care",
            "name": "женские духи",
            "seller_rating": 1, 
            "seller_name": "Лэтуаль",
        }
    ]
}
```
sql запрос будет иметь вид

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where seller_name = 'Лэтуаль'
    and name = 'женские духи'
order by seller_rating desc 
limit 10
```
Покроем данный запрос индексом 

``` sql 
-- Составной индекс (покрывает более, чем одно поле)
create index products_name_seller_name_seller_rating_idx on products (name, seller_name, seller_rating);
```

### Оптимизация пагинация - сортировка по цене

Тело запроса примет вид

``` sh
# первый запрос
{
    "name": "женские духи",
    "seller_name":"Лэтуаль",
    "limit": 10,
    "sort": "price",
    "offset": 0,
}

# первая страница ответ
{
    "limit": 10,
    "offset": 0, 
    "products": [
        {
            "id": "5ce8c464-8463-472e-a8a3-a56430c25087", 
            "created_at": "2026-12-20 17:00:21.923",
            "category_id": "hair care",
            "name": "женские духи",
            "price": 500, 
            "seller_name": "Лэтуаль",
        }
    ]
}
```
sql запрос будет иметь вид

``` sql
select
    id,
    created_at,
    category_id,
    name,
    seller_name,
    seller_rating
from products
where seller_name = 'Лэтуаль'
    and name = 'женские духи'
order by price desc 
limit 10
```
Покроем данный запрос индексом 

``` sql 
-- Составной индекс (покрывает более, чем одно поле)
create index products_name_seller_name_price_idx on products (name, seller_name, price);
```
