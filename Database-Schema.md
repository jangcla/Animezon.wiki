## Database Schema

### ``` users ```
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created-at      | datetime  | not null                  |
| updated-at      | datetime  | not null                  |
+ index on ``` username, unique: true```
+ index on ``` email, unique: true```
+ index on ``` session_token, unique: true```

### ``` reviews ```
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| user_id     | integer   | not null, indexed, foreign key|
| title       | string    | not null                      |
| body        | string    | not null                      |
| stars       | integer   | not null                      |
| id          | integer   | not null, primary key         |
| item.id     | integer   | not null, indexed, foreign key|
+ index on ```item_id```, ``` user_ide```
+ ```author_id``` references ```users``` 
+ ```item_id``` references ```items``` 

### ``` items ```
| column name  | data type | details           |
|--------------|-----------|-------------------|
| id           | integer   | not null          |
| name         | string    | not null, indexed |
| type_tag     | string    | not null, indexed |
| description  | string    | not null          |
| review_id    | integer   | not null          |
| price        | integer   | not null          |
| availability | boolean   | not null          |


### ``` cart-items ```
| column name | data type | details  |
|-------------|-----------|----------|
| item_id     | integer   | not null |
| cart items  | integer   | not null |
| user_id     | integer   | not null |
