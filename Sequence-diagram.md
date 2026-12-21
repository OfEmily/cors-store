# Диаграммы последовательности

Документация: https://plantuml.com/ru/

## Диаграмма создания продавца 

``` plantuml
@startuml
actor administrator as a
participant writer as w
database postgres as pg

a-> w:  1. POST /api/v1/sellers
w -> pg: 2. insert into sellers
pg --> w: 3. Ok
w --> a: 4. OK
@enduml
```

## Диаграмма добавления продукта в сервис writer

``` plantuml
@startuml
actor seller as s
participant writer as w
database postgres as pg
queue kafka as k      

s-> w:  1.  POST /api/v1/sellers/{seller_id}/products
w -> pg: 2. insert into product
pg --> w: 3. Ok
w -> k: 4. product_created
k --> w: ACK
w --> s: 5. Ok
@enduml
```

## Диаграмма добавления сервисом reader информацию в БД

``` plantuml
@startuml
participant reader as r
queue kafka as k
database postgres as pg


r -> k: 1. fetch
k --> r:  2. product_created
r -> pg: 3. insert into product
pg --> r: 4. Ok
r -> k: 5. commit
pg --> r: 6. Ok
@enduml
```

## Диаграмма чтения товара с фильтрацией сервисом reader 

``` plantuml
@startuml
actor user as u
participant reader as r
database postgres as pg

u -> r: 1. POST /api/v1/catalog
r -> pg: 2. select
pg --> r: 3. rows
r --> u: 4. response body 
@enduml
```
