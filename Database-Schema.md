## Database Schema Design for StockY

![StockY-db-schema](https://github.com/jb3k/StockX-CLONE/blob/main/proposal-img/StockY%20Schema.png)


## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name    | string    | not null,                 |
| last_name    | string    | not null,                 |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |
| shoe_size   | integer   |                 |
| apparel_size   | string |                 |


## `apparel`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        | string    | not null              |
| image_ur    | string    | not null              |
| description | string    | not null,  |
| colorway    | string    | not null,  |
| release_date| datetime  | not null              |
| brand       | string    | not null              |
| retail_price| integer   | not null              |
| style       | string    | not null              |
| condition   | string    | not null              |
| price_sold  | integer   | not null              |
| size        | integer   | not null              |
| quantity_sold  | datetime  | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |



## `listings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| price         | integer   | not null              |
| user_id       | integer   | not null, foreign key |
| apparel_id    | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |
| size          | integer   |                       |
| quantity      | integer   |                       |

* `user_id` references `users` table
* `apparel_id` references `apparel` table

## `purchases`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| listings_id  | integer   | not null, foreign key |
| address     | string.   | not null              |
| city        | string    | not null              |
| state       | integer   | not null              |
| country     | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


* `user_id` references `users` table
* `listing_id` references `listings` table



## `images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| image_url     | string    | not null,             |
| apparel_id    | integer   | not null, foreign key |


* `apparel_id` references `apparel` table
