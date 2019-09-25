# users

| column names    | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


# events

| column names | data types | details                        |
|--------------|------------|--------------------------------|
| id           | integer    | not null, primary key          |
| creator_id   | integer    | not null, indexed, foreign key |
| title        | string     | not null                       |
| location     | string     | not null                       |
| description  | string     | not null                       |
| category     | string     | not null                       |
| type         | string     | not null                       |
| date         | string     | not null                       |
| paid         | boolean    | not null                       |
| refund       | boolean    | not null                       |
| price        | integer    |                       |
| created_at   | datetime   | not null                       |
| updated_at   | datetime   | not null                       |

# event likes

| column names | data types | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| user_id      | integer    | not null, indexed     |
| event_id     | integer    | not null, indexed     |

# event registrations

| column names | data types | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| user_id      | integer    | not null, indexed     |
| event_id     | integer    | not null, indexed     |
