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
| image_url       | string    |                           |

# events

| column names | data types | details                        |
|--------------|------------|--------------------------------|
| id           | integer    | not null, primary key          |
| creator_id   | integer    | not null, indexed, foreign key |
| organizer    | string     | not null                       |
| title        | string     | not null                       |
| location     | string     | not null                       |
| description  | string     | not null                       |
| event_type   | string     | not null                       |
| category     | string     | not null                       |
| price        | integer    |                                |
| start_date   | integer    |                                | 
| start_time   | integer    |                                | 
| end_date     | integer    |                                |
| end_time     | integer    |                                |
| created_at   | datetime   | not null                       |
| updated_at   | datetime   | not null                       |
| image_url    | string     |                                |


# event registrations

| column names | data types | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| user_id      | integer    | not null, indexed     |
| event_id     | integer    | not null, indexed     |
| timestamps   | timestamp  | not null              |

