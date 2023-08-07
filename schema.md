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
* `has_many: :bills`
* `has_many: comments`

### relationships
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| user1_id        | string        | not null, indexed, foreign key |
| user2_id        | string        | not null, indexed, foreign key |
| user3_id        | boolean       | indexed, foreign key           |
| user4_id        | string        | indexed, foreign key           |
| user5_id        | datetime      | indexed, foreign key           |
| user6_id        | updated_at    | indexed, foreign key           |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### bills

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| payer_id        | string        | not null, indexed, foreign key |
| image_url       | string        | not null                       |
| relationship_id | string        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### created_debts
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| bill_id         | string        | not null, indexed, foreign key |
| payer_id        | string        | not null, indexed, foreign key |
| debtor_id       | string        | not null, indexed, foreign key |
| amount          | integer       | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |


