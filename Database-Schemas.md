# Users
| column type     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| image_url       | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
|                 |           |                           |

# Videos
| column type | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| description | string    | not null, indexed,             |
| user_id     | integer   | not null, indexed, foreign key |
| #_of_views  | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |
|             |           |                                |


# VideoLikes

| column type | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| video_id    | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |
|             |           |                                |


# VideoComments

| column type | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| video_id    | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |
|             |           |                                |

Should be the same as likes since both are tied to the video and the user that created either the like or the comment.

# VideoReplyToComments


| column type | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| video_id    | integer   | not null, indexed, foreign_key |
| comment_id  | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |
|             |           |                                |