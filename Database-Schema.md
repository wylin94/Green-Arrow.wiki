## `Users`
| column name     | data type     | details              |
| --------------- | ------------- | -------------        |
| id              | int           | pk, not null, unique |
| user_name       | varchar(50)   | not null, unique     |
| email           | varchar(255)  | not null, unique     |
| hashed_password | varchar(255)  | not null             |
| buying_power    | int           | not null             |
| created_at      | timestamp     | not null             |
| updated_at      | timestamp     | not null             |

## `Stock`
| column name | data type    | details              |
| ----------- | ------------ | -------------------- |
| id          | int          | pk, not null, unique |
| ticker      | varchar(50)  | not null, unique     |
| company     | varchar(255) | not null             |
| created_at  | timestamp    | not null             |
| updated_at  | timestamp    | not null             |

## `Transactions`
| column name    | data type     | details              |
| -------------- | ------------- | -------------------- |
| id             | int           | pk, not null, unique |
| user_id        | int           | not null             |
| stock_id       | int           | not null             |
| share          | int           | not null             | 
| purchase_price | int           | not null             |
| created_at     | timestamp     | not null             |
| updated_at     | timestamp     | not null             |
* user- is foreign key, references user table(id), relation is one to many 
  * One transaction belongs to one user
  * One user has many transaction
* stockId is foreign key, references user asset(id), relation is one to many 
  * One transaction belongs to one stock
  * One stock has many transaction

## `WatchList`
| column name | data type     | details              |
| ----------- | ------------- | -------------------- |
| id          | int           | not null, unique     |
| user_id     | int           | not null             |
| name        | varchar(50)   | not null             |
| stock_id    | int           | not null             |  
| created_at  | timestamp     | not null             |
| updated_at  | timestamp     | not null             |
* user_id is foreign key, references user table(id), relation is one to many 
  * One watchlist item belongs to one user
  * One user has many watchlist item
* stock_id is foreign key, references stock table(id), relation is one to many 
  * One watchlist has many stock
  * One stock has many watchlist

