# Database Scheme
![image](https://github.com/anthonym313/GrammyGram/blob/main/Instagrammy%20(1).png?raw=true)

### `users`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| avatar         | string    |                           |
| email          | string    | not null, unique          |
| followers      | string    |                           |
| followings     | string    |                           |
| hashedPassword | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `images`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null, foreign key     |
| image_url      | string    | not null                  |
| description    | string(255)|                           |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `likes`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| image_id       | integer   | not null, foreign key     |
| image_url      | string    | not null                  |
| like_count     | integer   |                           |
| dislike_count  | integer   |                           |

### `comments`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null, foreign key     |
| image_id       | integer   | not null, foreign key     |
| comment        | string(255)|                           |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

