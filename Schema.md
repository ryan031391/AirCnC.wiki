# Postgres Database Schema

### **`users`**

| column name       | data type | detail                     |
|-------------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `username`        | string    | not null, indexed, unique  |
| `email`           | string    | not null, indexed, unique  |
| `password_digest` | string    | not null                   |
| `session_token`   | string    | not null, indexed, unique  |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datetime  | not null                   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### **`houses`**

| column name   | data type | detail                |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `owner_id`    | integer   | not null, foreign key |
| `location`    | string    | not null, unique      |
| `price`       | integer   | not null              |
| `description` | text      | not null              |
| `rate`        | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `owner_id` references `users`
* index on `owner_id`

### **`rental_info`**

| column name    | data type | detail                |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `user_id`      | integer   | not null, foreign key |
| `house_id`     | integer   | not null, foreign key |
| `check in`     | datetime  | not null              |
| `check out`    | datetime  | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `house_id`
* `house_id`, reference `houses`
* `user_id`, reference `users`

### **`reviews`**

| column name       | data type | detail                     |
|-------------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `user_id`         | integer   | not null, foreign key      |
| `house_id`        | integer   | not null, foreign key      |
| `score`           | integer   | not null                   |
| `description`     | text      | not null                   |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datetime  | not null                   |

* index on `house_id`
* `house_id`, reference `houses`
* `user_id`, reference `users`

