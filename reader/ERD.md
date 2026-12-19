``` plantuml
@startuml
entity products {
    * id: uuid
    ---
    * created_at : timestamp
    * price : int
    * category_id : text 
    * name : text
    * seller_rating : int
    * seller_name : text 
}
@enduml
```