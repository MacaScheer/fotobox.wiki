#  *Database Schema*

## **Users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| bio             | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **PhotoPosts**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    |                                |
| img_url     | string    | not null                       |
| comments    | array     | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id

## **PhotoLikes**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| photo_post_id | string    | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* user_id references users
* photo_post_id references photo_post
* index on [photo_post_id, user_id], unique: true

## **Messages**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| from_user   | integer   | not null, indexed, foreign key |
| to_user     | string    | not null, indexed, foreign key |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
