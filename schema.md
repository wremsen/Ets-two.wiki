# Database Schema for Ets-two

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index `email, unique: true`
* index `session_token, unique: true`
* `has_many comments`
* `has one shop`

## `shops`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* belongs to `user`
* has many `listings`


## `listings`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `name`          | string        | not null                       |
| `description`   | text          | not null                       |
| `price`   | integer | not null                       |
| `shop_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `shop_id` references `shops`
* index `shop_id`
* `belongs to :shop`
* has many `comments`

## `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `body`          | text          | not null                       |
| `listing_id`    | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `listing_id` references `listings`
* `user_id` references `users`
* index on `user_id`
* index on `listing_id`
* `belongs to :user`
* `belongs to :listing`

## `cart_items`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `listing_id`    | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `user_id` references `users`
* index on `user_id`
* joins `users` and `listings`