## `users`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| username                       | string    | not null,                 |
| password                       | string    | not null,                 |
| email                          | string    | not null, unique |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |

## `photo post`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| image_url                      | text      | not null   |
| username.id                    | integer   | not null, foreign key     |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |

## `albums - collection of photos`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| image_url                      | text      | not null   |
| username.id                    | integer   | not null, foreign key     |
| albumName                      | string    | not null, foreign key     |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |

## `comments - for photos within albums`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| image_url                      | text      | not null   |
| username.id                    | integer   | not null, foreign key     |
| textfield                      | text      | not null     |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |