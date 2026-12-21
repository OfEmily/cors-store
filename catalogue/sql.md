# sql запрос для создания таблицы

```sql
create table products (
	id uuid primary key, 
	created_at timestamp not null,
	category_id text not null,
	name text not null,
	seller_rating int not null, 
	seller_name text not null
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