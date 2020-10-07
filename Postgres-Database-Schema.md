## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## burgers

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| rating      | integer   | not null                       |
| description | string    |                                |
| picture     | string    |                                |
| location    | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |

* index on `author_id`
* `author_id` references `users`
* rating inclusion is between 0 - 5
* _have to figure out how to store optional picture_

## comments

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| comment      | string    | not null                       |
| burger_id    | integer   | not null, indexed, foreign_key |
| commenter_id | integer   | not null, indexed, foreign_key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* `burger_id` references `burgers`
* `commenter_id` references `users`
* index on `burger_id`
* index on `commenter_id`

## likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| liker_id    | integer   | not null, indexed, foreign key |
| burger_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `liker_id` references `users`
* `burger_id` references `burger`
* index on `[:burger_id, user_id], unique: true`

## friends

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| friender_id | integer   | not null, indexed, foreign key |
| friendee_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `friender_id` references `users`
* `friendee_id` references `users`
* index on `[:friender_id, friendee_id], unique: true`