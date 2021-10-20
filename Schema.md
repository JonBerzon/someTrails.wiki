## `users`
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | nut null, indexed, unique |
| bio             | text      |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `parks`
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | nut null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
