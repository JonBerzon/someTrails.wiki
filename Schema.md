## `users`
|   column name   | data type |          details          |
|:---------------|:---------|:-------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | nut null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `parks`
|       column name      | data type |        details        |
|:----------------------|:---------|:---------------------|
| `id`                   | integer   | not null, primary key |
| `park_name`            | string    | not null              |
| `latitude` | integer    | not null                       |
| `longitude` | integer    | not null                       |
| `description`          | text      | not null              |
| `acreage`              | integer   | not null              |
| `contact`              | string    | not null              |
| `park_type`            | string    | not null              |
| `country`              | string    | not null              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `hikes`
| column name          | date type | details                        |
|------------------------|-----------|--------------------------------|
| `id`                   | integer   | not null, primary key          |
| `park_id`              | integer   | not null, indexed, foreign key |
| `latitude` | integer    | not null                       |
| `longitude` | integer    | not null                       |
| `description`          | text      | not null                       |
| `length`               | integer   | not null                       |
| `elevation_gain`       | integer   | not null                       |
| `route_type`           | string    | not null                       |
| `country`              | string    | not null                       |
| `state`                | string    | not null                       |
| `created_at`           | datetime  | not null                       |
| `updated_at`           | datetime  | not null                       |

+ index on `park_id`

## `photos`
| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `park_id`   | integer   | not null, indexed, foreign key |
| `hike_id`   | integer   | not null, indexed, foreign key |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `park_id`
+ index on `hike_id`
+ index on `user_id`


## `reviews`
|  column name | data type |             details            |
|:------------|:---------|:------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `hike_id`    | integer   | not null, indexed, foreign key |
| `rating`     | integer   | not null                       |
| `review`     | text      | not null                       |
| `hike_date`  | date      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `user_id`
+ index on `hike_id`

## `descriptors`
| column name | date type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `hike_descriptors`
| column name   | date type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `hike_id`       | integer   | not null, foreign key |
| `descriptor_id` | integer   | not null, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `hike_id`
+ index on `descriptor_id`
 






