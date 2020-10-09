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

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| name           | string    | not null                       |
| rating         | integer   | not null                       |
| description    | string    |                                |
| picture        | string    |                                |
| restaurant_id  | string    | not null                       |
| author_id      | integer   | not null, indexed, foreign key |

* index on `author_id`
* `author_id` references `users`
* `burger_id` references `restaurants`
* rating `inclusion: {1,2,3,4,5}`
* _have to figure out how to store optional picture_


## restaurant

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `follower_id` references `users`
* `followee_id` references `users`


## followers

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, indexed, foreign key |
| followee_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `follower_id` references `users`
* `followee_id` references `users`
* index on `[:follower_id, followee_id], unique: true`





### BONUS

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