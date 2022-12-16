Use https://www.tablesgenerator.com/markdown_tables


## users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

## Listings
| column name | data type |             details            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `host_id`     | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `location`    | string    | not null, indexed              |
| `price`       | float     | not null                       |
| `num_beds`    | integer   | not null                       |
| `num_baths`   | integer   | not null                       |