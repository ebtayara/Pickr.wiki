## `users`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| username                       | string    | not null,                 |
| email                          | string    | not null, unique |
| hashedPassword                 | binary string    | not null,                 |
| created_at                     | datetime  | not null                  |
| updated_at                     | datetime  | not null                  |

##### `associations`
* User.hasMany(models.Photo, {foreignKey: 'userId'})
* User.hasMany(models.Album, {foreignKey: 'userId'})
* User.hasMany(models.Comment, {foreignKey: 'userId'})

## `photos - linked or uploaded`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| image_url                      | text      | not null   |
| userId                         | integer   | not null, foreign key     |
| created_at                     | datetime  | not null                  |
| updated_at                     | datetime  | not null                  |

##### `associations`
* Photo.belongsTo(models.User, {foreignKey: 'userId'})

## `albums - collection of photos`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| photoId                        | integer      | not null, foreign key     | 
| userId                         | integer   | not null, foreign key     |
| albumName                      | string    | not null     |
| created_at                     | datetime  | not null                  |
| updated_at                     | datetime  | not null                  |

##### `associations`
* Album.belongsTo(models.User, {foreignKey: 'userId'})

## `comments - for photos within albums`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| photoId                        | integer      | not null, foreign key     |
| userId                         | integer   | not null, foreign key     |
| textfield                      | text      | not null     |
| created_at                     | datetime  | not null                  |
| updated_at                     | datetime  | not null                  |

##### `associations`
* Comment.belongsTo(models.User, {foreignKey: 'userId'})