# API catalogue

По умолчанию сортировка по created_at DESC

## API для просмотра товара с фильтрацией и сортировкой 

POST /api/v1/catalog

## Все фильтры заданы 

```json
"name": "спрей для волос",
"seller_name": "Золотое яблоко",
"category_id": "hair care",
"limit": 10,
"ofset": 4,
```

## Задан фильтр только по seller_name 

```json
"seller_name": "Золотое яблоко",
"limit": 10,
"ofset": 4,
```

## Задана сортировка по цене 

```json
"name": "спрей для волос",
"seller_name": "Золотое яблоко",
"category_id": "hair care",
"sort": "price",
"sort_directiion": "desc",
"limit": 10,
"ofset": 4,
```
"sort": "price"  - в "sort" подставляем любую сортировку из существующих (price, rating, created_at). Если сортировка не указана, по умолчанию выбиратеся created_at.

"sort_directiion": "desc" - это поле позволяет сортировать "sort" по убыванию . По умолчанию сортировка установлена по возрастанию (ask).