
# **Database Schema**

![Express (1)](https://user-images.githubusercontent.com/76798385/126577601-87a1eeb9-b97d-47cf-a477-688d0df7e51b.png)

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | Not Null, Primary Key |
| first_name  | String(30)| Not Null              |
| last_name   | String(30)| Not Null              |
| email       | String    | Not Null, unique      |
| hashedPW    | String    | Not Null              |
| created_at  | dateTime  | Not Null              |
| update_at   | dataTime  | Not Null              |

* unique: true`

## `products`

| Column Name | Data Type  | Details               |
|-------------|------------|-----------------------|
| id          | Integer    | Not Null, Primary Key |
| title       | String(100)| Not Null              |
| price       | Integer    | Not Null              |
| small       | Integer    | Not Null              |
| medium      | Integer    | Not Null              |
| large       | Integer    | Not Null              |
| category    | varchar    | Not Null              |
| description | text       | Not Null              |
| image_url   | varchar    | Not Null              |
| order_id    | Integer    | FK                    |

## `orders`

| Column Name      | Data Type  | Details               |
|------------------|------------|-----------------------|
| id               | Integer    | Not Null, Primary Key |
| user_id          | Integer    | FK                    |
| total_amount     | Integer    | Not Null              |
| date_order_placed| Timestamp  | Not Null              |

## `orders_products`

| Column Name      | Data Type  | Details               |
|------------------|------------|-----------------------|
| order_id         | Integer    | FK                    |
| product_id       | Integer    | FK                    |
| quantity         | Integer    | Not Null              |


## `reviews`

| Column Name   | Data Type  | Details               |
|---------------|------------|-----------------------|
| id            | Integer    | Not Null, Primary Key |
| title         | String(20) | Not Null              |
| is_recommended| Boolean    | Not Null              |
| overall_rating| Integer    | Not Null              |
| comfort_rating| Integer    | Not Null              |
| quality_rating| Integer    | Not Null              |
| fit_rating    | Integer    | Not Null              |
| description   | Text       | Not Null              |
| user_id       | Integer    | FK                    |
| product_id    | Integer    | FK                    |
| created_at    | Timestammp | Not Null              |
