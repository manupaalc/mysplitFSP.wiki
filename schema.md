# Postgres Database Schema

### users

| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| id               | bigint        | not null, primary key     |
| username         | string        | not null, indexed, unique |
| email            | string        | not null, indexed, unique |
| password_diggest | string        | not null                  |
| session_token    | string        | not null, indexed, unique |
| created_at       | datetime      | not null                  |
| updated_at       | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `belongs_to: :friend`
* `has_many: :friends`
* `has_many: :bills`
* `has_many: comments`

### friends
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| id              | bigint        | not null, primary key |
| user1_id        | string        | not null              |
| user2_id        | string        | not null              |
| created_at      | datetime      | not null              |
| updated_at      | datetime      | not null              |





