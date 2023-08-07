# Postgres Database Schema

### users

| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| id               | bigint        | not null, primary key     |
| username         | string        | not null, indexed, unique |
| email            | string        | not null, indexed, unique |
| image_url        | string        | not null                  |
| password_diggest | string        | not null                  |
| session_token    | string        | not null, indexed, unique |
| created_at       | datetime      | not null                  |
| updated_at       | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many: :relationships`
* `has_many: :bills`
* `has_many: comments`

### relationships
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| name            | string        | not null, indexed              |
| description     | string        |                                |           
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `has_many: :bills`
* `has_many: :users`

### relationship_users
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          | 
| relationship_id | string        | not null, indexed, foreign key | 
| user_id         | string        | not null, indexed, foreign key | 
| created_at      | datetime      | not null                       | 
| updated_at      | datetime      | not null                       |  
* index on `[:relationship_id, :user_id], unique: true`
* `relationship_id` references `relationships`
* `user_id` references `users`
* `belongs_to: :relationship`
* `belongs_to: :user`



### bills
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| payer_id        | string        | not null, indexed, foreign key |
| relationship_id | string        | not null, indexed, foreign key |
| image_url       | string        |                                |
| name            | string        |                                |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `payer_id` references `users`
* `relationship_id` references `relationships`
* `belongs_to: :relationship`
* `belongs_to: :payer`
* `has_many: :created_debts`
* `has_many: :comments`




### created_debts
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| bill_id         | string        | not null, indexed, foreign key |
| debtor_id       | string        | not null, indexed, foreign key |
| amount          | integer       | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `debtor_id` references `users`
* `bill_id` references `bills`
* `belongs_to: :bill`
* `belongs_to: :debtor`
* index on `[:bill_id, :debtor_id], unique: true`

### comments
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| bill_id         | string        | not null, indexed, foreign key |
| user_id         | string        | not null, indexed, foreign key |
| body            | string        | not null                       |
| updated_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `bill_id` references `bills`
* `user_id` references `users`
* `belongs_to: :bill`
* `belongs_to: :debtor`
* index on `[:bill_id, :user_id], unique: true`


