Use https://www.tablesgenerator.com/markdown_tables


## users
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

## Listings
| Column Name   | Data Type |             Details            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `location`    | string    | not null, indexed              |
| `price`       | float     | not null                       |
| `num_beds`    | integer   | not null                       |
| `num_baths`   | integer   | not null                       |
* belongs to user (the owner is a user)

## Reservations
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `reserver_id`    | integer   | not null, indexed, foreign key |
| `listing_id`     | integer   | not null, indexed, foreign key |
| `check_in_date`  | datetime  | not null                       |
| `check_out_date` | datetime  | not null                       |
| `num_guests`     | integer   | not null                       |

* belongs to user (the reserver is a user)
* belongs to listing (a reservation is for a particular listing)