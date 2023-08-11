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
* `has_many: :relationships`
* `has_many: :expenses`
* `has_many: :expenses_splits`
* `has_many: :comments`
* `has_many: :friends`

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
| relationship_id | bigint        | not null, indexed, foreign key | 
| user_id         | bigint        | not null, indexed, foreign key | 
| created_at      | datetime      | not null                       | 
| updated_at      | datetime      | not null                       |  
* index on `[:relationship_id, :user_id], unique: true`
* `relationship_id` references `relationships`
* `user_id` references `users`
* `belongs_to: :relationship`
* `belongs_to: :user`



### expenses
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| payer_id        | bigint        | not null, indexed, foreign key |
| relationship_id | bigint        | not null, indexed, foreign key |
| name            | string        |                                |
| amount          | float         | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `payer_id` references `users`
* `relationship_id` references `relationships`
* `belongs_to: :relationship`
* `belongs_to: :payer`
* `has_many: :expense_splits`
* `has_many: :comments`




### expense_split
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| bill_id         | bigint        | not null, indexed, foreign key |
| debtor_id       | bigint        | not null, indexed, foreign key |
| amount          | float         | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `debtor_id` references `users`
* `bill_id` references `expenses`
* `belongs_to: :expense`
* `belongs_to: :debtor`
* index on `[:bill_id, :debtor_id], unique: true`

### comments
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| bill_id         | bigint        | not null, indexed, foreign key |
| user_id         | bigint        | not null, indexed, foreign key |
| body            | string        | not null                       |
| updated_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `bill_id` references `bills`
* `user_id` references `users`
* `belongs_to: :bill`
* `belongs_to: :debtor`
* index on `[:bill_id, :user_id], unique: true`
### friends
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| user_id         | bigint        | not null, indexed, foreign key |
| friend_id       | bigint        | not null, indexed, foreign key |
| pending         | boolean       | not null                       |
| updated_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `friend_id` references `bills`
* `user_id` references `users`
* `belongs_to: :user`
* index on `[:friend_id, :user_id], unique: true`


