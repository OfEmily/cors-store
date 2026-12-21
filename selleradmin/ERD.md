# Функциональные требования
    - Создать товар 
    - Создать продавца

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