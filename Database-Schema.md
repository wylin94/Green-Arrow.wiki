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

## `Asset`
| column name | data type | details              |
| ----------- | --------- | -------------------- |
| id          | int       | pk, not null, unique |
| ticker      | int       | pk, not null, unique |
| company     | int       | pk, not null         |
| createdAt   | timestamp | not null             |
| updatedAt   | timestamp | not null             |

## `Transactions`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | pk, not null, unique |
| userId        | int           | pk, not null, unique |
| assetId       | int           | pk, not null         |
| share         | int           | pk, not null         |  
| purchasePrice | int           | pk, not null         |
| createdAt     | timestamp     | not null             |
| updatedAt     | timestamp     | not null             |
* userId is foreign key, references user table(id), relation is one to many 
  * One transaction belongs to one user
  * One user has many transaction
* assetId is foreign key, references user asset(id), relation is one to many 
  * One transaction belongs to one asset
  * One asset has many transaction

## `Transactions`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | pk, not null, unique |

## `WatchList`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | pk, not null, unique |
| userId        | int           | pk, not null, unique |
| assetId       | int           | pk, not null, unique |
| createdAt     | timestamp     | not null             |
| updatedAt     | timestamp     | not null             |
* userId is foreign key, references user table(id), relation is one to many 
  * One watchlist item belongs to one user
  * One user has many watchlist item
* assetId is foreign key, references user asset(id), relation is one to many 
  * One watchlist item belongs to one asset
  * One asset has many watchlist item

