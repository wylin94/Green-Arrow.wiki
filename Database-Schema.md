## `Users`
| column name    | data type     | details              |
| -------------- | ------------- | -------------        |
| id             | int           | pk, not null, unique |
| userName       | varchar(50)   | not null, unique     |
| email          | varchar(255)  | not null, unique     |
| hashedPassword | varchar(255)  | not null             |
| createdAt      | timestamp     | not null             |
| updatedAt      | timestamp     | not null             |

## 'Asset'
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

## `WatchList`
| column name   | data type     | details              |
| ------------- | ------------- | -------------------- |
| id            | int           | pk, not null, unique |
| userId        | int           | pk, not null, unique |
| assetId       | int           | pk, not null, unique |
| createdAt     | timestamp     | not null             |
| updatedAt     | timestamp     | not null             |

