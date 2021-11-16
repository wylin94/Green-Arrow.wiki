## `Users`
| column name    | data type     | details              |
| -------------- | ------------- | -------------        |
| id             | int           | pk, not null, unique |
| userName       | varchar(50)   | not null, unique     |
| email          | varchar(255)  | not null, unique     |
| hashedPassword | varchar(255)  | not null             |
| buyingPower    | int           | not null             |
| createdAt      | timestamp     | not null             |
| updatedAt      | timestamp     | not null             |

## `Stock`
| column name | data type | details              |
| ----------- | --------- | -------------------- |
| id          | int       | pk, not null, unique |
| ticker      | int       | not null, unique     |
| company     | int       | not null             |
| createdAt   | timestamp | not null             |
| updatedAt   | timestamp | not null             |

## `Transactions`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | pk, not null, unique |
| userId        | int           | not null             |
| stockId       | int           | not null             |
| share         | int           | not null             | 
| purchasePrice | int           | not null             |
| createdAt     | timestamp     | not null             |
| updatedAt     | timestamp     | not null             |
* userId is foreign key, references user table(id), relation is one to many 
  * One transaction belongs to one user
  * One user has many transaction
* stockId is foreign key, references user asset(id), relation is one to many 
  * One transaction belongs to one stock
  * One stock has many transaction

## `WatchList`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | not null, unique     |
| userId        | int           | not null             |
| name          | varchar(50)   | not null             |
| stockId       | int           | not null             |  
| createdAt     | timestamp     | not null             |
| updatedAt     | timestamp     | not null             |
* userId is foreign key, references user table(id), relation is one to many 
  * One watchlist item belongs to one user
  * One user has many watchlist item
* assetId is foreign key, references user asset(id), relation is one to many 
  * One watchlist item belongs to one stock
  * One stock has many watchlist item

