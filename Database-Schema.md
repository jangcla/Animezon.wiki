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
+ index on ```[:item_id,  :user_id]```
+ ```author_id``` references ```users``` 
+ ```item_id``` references ```items``` 

### ``` items ```
| column name  | data type | details             |
|--------------|-----------|---------------------|
| id           | integer   | not null            |
| name         | string    | not null, indexed   |
| type_tag     | string    | not null, indexed   |
| description  | string    | not null            |
| review_id    | integer   | foreign key, indexed|
| price        | integer   | not null            |
| availability | boolean   | not null            |
| imgUrl       | string    | not null            |
+ index on ``` name, presence: true```
+ index on ``` type_tage, presence: true ```
+ index on ``` review_id ```
+ ```review_id``` references ```reviews```

### ``` cart-items ```
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| item_id     | integer   | not null, indexed, foreign key |
| cart items  | integer   | not null                       |
| current_user| integer   | not null, indexed, foreign key |
+ index on ``` [:item_id, :user_id] pressence: true ```
+ ``` item_id ``` references ``` items ```
+ ``` user_id ``` references ``` users ```
