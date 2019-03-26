# Schema

## `Users`
| Column Name       | Data Type | Details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `session_token, unique: true`

## `Products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `rating`             | float     | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `price`              | float     | not null                       |
| `description`        | string    | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`

## `Shopping Cart`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |

+ `user_id` references `users`
+ `product_id` references `products`
+ index on `user_id`
+ index on `product_id`

## `Reviews`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| body        | text      | not null                       |

+ `author_id` references `users`
+ `product_id` references `products`

## `Bonus`

## `Shops`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| owner_id    | integer   | not null, indexed, foreign key |
| name        | string    | not null, indexed              |
| description | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`
+ index on `name`

## `Categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, unique               |
| `product_id`      | string    | not null, indexed              |

+ `product_id` references `products`
+ index on `product_id`