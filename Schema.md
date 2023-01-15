Use https://www.tablesgenerator.com/markdown_tables


## users
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
+ index on `username`, unique: true
+ index on `email`, unique: true
+ index on `session token`, unique: true 

## Listings
| Column Name   | Data Type |             Details            |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `address`     | string    | not null                       |
| `city`        | string    | not null, indexed              |
| `state`       | string    | not null                       |
| `zip_code`    | integer   | not null                       |
| `price`       | float     | not null                       |
| `num_beds`    | integer   | not null                       |
| `num_baths`   | float     | not null                       |
| `num_guests`  | float     | not null                       |
| `latitude`    | float     | not null                       |
| `longitude`   | float     | not null                       |

+ index on `owner_id`
+ `owner_id` foreign key referencing `users` table primary key

## Reservations
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| `id`             | bigint    | not null, primary key          |
| `reserver_id`    | integer   | not null, indexed, foreign key |
| `listing_id`     | integer   | not null, indexed, foreign key |
| `check_in_date`  | datetime  | not null                       |
| `check_out_date` | datetime  | not null                       |
| `num_guests`     | integer   | not null                       |
+ `reserver_id` foreign key referencing `users` table primary key 
+ `listing_id` foreign key referencing `listings` table primary key 

## Reviews
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| `id`             | bigint    | not null, primary key          |
| `reviewer_id`    | integer   | not null, indexed, foreign key |
| `listing_id`     | integer   | not null, indexed, foreign key |
| `title`          | string    | not null                       |
| `body`           | string    | not null                       |
| `cleanliness`    | integer   | not null                       |
| `accuracy`       | integer   | not null                       |
| `communication`  | integer   | not null                       |
| `location`       | integer   | not null                       |
| `check_in`       | integer   | not null                       |
| `value`          | integer   | not null                       |

+ `reserver_id` foreign key referencing `users` table primary key 
+ `listing_id` foreign key referencing `listings` table primary key 

