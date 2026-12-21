Docker-образ (Docker image) — это неизменяемый шаблон для создания контейнеров, в котором упаковано всё нужное для запуска приложения: код, среда выполнения, библиотеки, переменные окружения и конфиги. Исходная программа! 

Контейнер Docker — это изолированный, запускаемый экземпляр приложения, упакованный вместе с его кодом, библиотеками, средой выполнения и системными настройками. Это запущенная копия! 

Образ (Image) vs Контейнер. Образ — это неизменяемый шаблон (собирается по инструкциям из Dockerfile), а контейнер — живой запуск этого образа с добавленным слоем для чтения и записи. Из одного образа можно поднять сколько угодно одинаковых контейнеров.

# sql запрос для создания таблиц 

``` sql
create table sellers (
	id uuid primary key,
	name text not null, 
	rating int not null
); 

create table products (
	id uuid primary key,
	seller_id uuid references sellers(id),
	created_at timestamp not null, 
	price int not null,
	category_id text not null,
	name text not null
);
```

## Запрос на заполнение таблицы sellers

``` sql
insert into sellers (
	id, 
	name,
	rating
) values (
	gen_random_uuid(), 
	'Золотое яблоко', 
	0
),
(
	gen_random_uuid(), 
	'Подружка', 
	0
) 
```


## Запрос на заполнение таблицы products

``` sql
insert into products (
	id,
	seller_id, 
	name,
	category_id,
	created_at,
	price
) values (
	gen_random_uuid(),
	'945434b6-9ea0-4524-bcd6-314dd6e4a4b1',
	'спрей для волос',
	'hair_care',
	now(),
	500
),
(
	gen_random_uuid(),
	'945434b6-9ea0-4524-bcd6-314dd6e4a4b1',
	'спрей от выпадения волос',
	'hair_care',
	now(),
	80000
),
(
	gen_random_uuid(),
	'945434b6-9ea0-4524-bcd6-314dd6e4a4b1',
	'крем от морщин',
	'facial_care',
	now(),
	8000
),
(
	gen_random_uuid(),
	'945434b6-9ea0-4524-bcd6-314dd6e4a4b1',
	'крем от прыщей',
	'facial_care',
	now(),
	2000
),
(
	gen_random_uuid(),
	'fe6e8a33-465c-46ba-af79-3dab6e94b8e0',
	'солнцезащитный крем',
	'facial_care',
	now(),
	2000
),
(
	gen_random_uuid(),
	'945434b6-9ea0-4524-bcd6-314dd6e4a4b1',
	'солнцезащитный крем для тела',
	'body_care',
	now(),
	2000
),
(
	gen_random_uuid(),
	'fe6e8a33-465c-46ba-af79-3dab6e94b8e0',
	'крем для ног',
	'body_care',
	now(),
	2000
),
(
	gen_random_uuid(),
	'fe6e8a33-465c-46ba-af79-3dab6e94b8e0',
	'мужские духи',
	'perfumery',
	now(),
	2000
),
(
	gen_random_uuid(),
	'fe6e8a33-465c-46ba-af79-3dab6e94b8e0',
	'женские духи',
	'perfumery',
	now(),
	2000
)
```

