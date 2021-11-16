
[Database Schema Image](https://dbdiagram.io/embed/619338c602cf5d186b57d01e)

<iframe width="560" height="315" src='https://dbdiagram.io/embed/619338c602cf5d186b57d01e'> </iframe>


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

## `Portfolio`
| column name    | data type     | details              |
| -------------- | ------------- | -------------------- |
| id             | int           | pk, not null, unique |
| user_id        | int           | not null             |
| ticker         | varchar(50)   | not null             |
| share          | int           | not null             | 
| purchase_price | int           | not null             |
| created_at     | timestamp     | not null             |
| updated_at     | timestamp     | not null             |
* user_id foreign key, references user table(id), relation is one to many 
  * One portfolio belongs to one user
  * One user has many portfolio

## `Transactions`
| column name    | data type     | details              |
| -------------- | ------------- | -------------------- |
| id             | int           | pk, not null, unique |
| user_id        | int           | not null             |
| ticker         | varchar(50)   | not null             |
| type           | varchar(50)   | not null             |
| share          | int           | not null             | 
| price          | int           | not null             |
| created_at     | timestamp     | not null             |
| updated_at     | timestamp     | not null             |
* user_id foreign key, references user table(id), relation is one to many 
  * One transaction belongs to one user
  * One user has many transaction

## `WatchList`
| column name | data type     | details              |
| ----------- | ------------- | -------------------- |
| id          | int           | not null, unique     |
| user_id     | int           | not null             |
| name        | varchar(50)   | not null             |
| ticker      | varchar(50)   | not null             |
| created_at  | timestamp     | not null             |
| updated_at  | timestamp     | not null             |
* user_id is foreign key, references user table(id), relation is one to many 
  * One watchlist item belongs to one user
  * One user has many watchlist item


