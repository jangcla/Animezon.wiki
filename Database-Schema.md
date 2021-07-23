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

### ``` reviews ```





### ``` items ```



### ``` cart-items ```

