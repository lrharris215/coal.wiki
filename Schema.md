# Project Schema

## Users Table
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true

## Games Table

| Column Name     | Data Type | Details           |
|-----------------|-----------|-------------------|
| id              | integer   | not null          |
| title           | string    | not null, indexed |
| description     | text      |                   |
| developer       | string    | not null          |
| publisher       | string    | not null          |
| price(in cents) | integer   | not null          |
| created_at      | datetime  | not null          |
| updated_at      | datetime  | not null          |

-index on title

## Purchases Table

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| buyer_id    | integer   | not null, indexed, foreign key |
| game_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- joins table between users and games

## Reviews Table

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| game_id     | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Reactions Table

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null                       |
| reacter_id    | integer   | not null, indexed, foreign key |
| review_id     | integer   | not null, indexed, foreign key |
| reaction_type | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |