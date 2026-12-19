# Функциональные требования
    - Сортировка: последние добавленные товары идут первыми (по дате); 
    - Сортировка: самые дешёвые товары идут первыми (по цене);
    - Сортировка по рейтингу продавца, продавцы с высоким рейтингом первые. Рейтинг от 0 до 5 звёзд 
    - Фильтр по названию продавца 
    - Фильтр по категории товара 
    - Фильтр по названию товара 

``` plantuml
@startuml
entity sellers {
    * id: uuid
    ---
    * rating : int
    * name : text 

}

entity products {
    * id: uuid
    * seller_id: uuid
    ---
    * created_at : timestamp
    * price : int
    * category_id : text 
    * name : text
}

sellers ||--o{ products

@enduml
```