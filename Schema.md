# Postgres Database Schema

### **Users**

| column name     | data type | detail                     |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| username        | string    | not null, indexed, unique  |
| email           | string    | not null, indexed, unique  |
| password_digest | string    | not null                   |
| session_token   | string    | not null, indexed, unique  |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### **Houses**

| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| location    | string    | not null, unique      |
| price       | integer   | not null              |
| description | text      | not null              |
| rate        | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on location, unique: true

### **Rental Info**

| column name  | data type | detail                |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| house_id     | integer   | not null, foreign key |
| check in     | datetime  | not null              |
| check out    | datetime  | not null              |
| user_id      | integer   | foreign key           |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* index on date, unique: true
* house_id, reference Houses
* user_id, reference Users
