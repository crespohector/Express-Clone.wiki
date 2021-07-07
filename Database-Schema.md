
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | Not Null, Primary Key |
| displayName | String    | Not Null              |
| email       | String    | Not Null, unique      |
| hashedPW    | String    | Not Null              |
| created_at  | dateTime  | Not Null              |
| update_at   | dataTime  | Not Null              |

* unique: true`
