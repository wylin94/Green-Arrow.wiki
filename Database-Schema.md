![](https://github.com/wylin94/Green-Arrow/blob/main/react-app/public/images/Green%20Arrow%20Database%20Schema.png)


## `Users`
| column name     | data type     | details              |
| --------------- | ------------- | -------------        |
| id              | int           | pk, not null, unique |`
| first_name      | varchar(50)   | not null             |
| last_name       | varchar(50)   | not null             |
| email           | varchar(255)  | not null, unique     |
| hashed_password | varchar(255)  | not null             |
| buying_power    | float         | not null             |
| created_at      | timestamp     | not null             |
| updated_at      | timestamp     | not null             |

## `Portfolios`
| column name    | data type     | details              |
| -------------- | ------------- | -------------------- |
| id             | int           | pk, not null, unique |
| user_id        | int           | not null             |
| ticker         | varchar(5)   | not null             |
| share          | int           | not null             | 
| purchase_price | float         | not null             |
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
| ticker         | varchar(5)   | not null             |
| type           | varchar(10)   | not null             |
| share          | int           | not null             | 
| price          | float         | not null             |
| created_at     | timestamp     | not null             |
| updated_at     | timestamp     | not null             |
* user_id foreign key, references user table(id), relation is one to many 
  * One transaction belongs to one user
  * One user has many transaction

## `WatchLists`
| column name | data type     | details              |
| ----------- | ------------- | -------------------- |
| id          | int           | not null, unique     |
| user_id     | int           | not null             |
| name        | varchar(50)   | not null             |
| ticker      | varchar(5)   | not null             |
| created_at  | timestamp     | not null             |
| updated_at  | timestamp     | not null             |
* user_id is foreign key, references user table(id), relation is one to many 
  * One watchlist item belongs to one user
  * One user has many watchlist item


