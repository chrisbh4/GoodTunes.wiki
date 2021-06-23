# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| Hashed Password | string     | not null     |
* Username: Unique : true 

# Shelfs // joins table
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null , PK |
| user_id     | integer    | not null, FK  |
| album_id    | integer    | not null ,FK  |
| listened_to | boolean    | not null      |
* user_id references Users , album_id references Albums , listened_to default to false

# Albums
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            | not null ,PK |
|     title    |             string            |   not null   |
|    artist    |             string            |   not null   |
|     songs    | string (optional: new table ) |   not null   |
|     genre    |             string            |   not null   |
|  owner_count |            integer            |   not null   |
* Owner_count default value is zero ( 0 ), 

# Reviews
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
|      id      |   integer  | not null, PK |
|    comment   |   string   |   not null   |
|   album_id   |   integer  | not null ,FK |
|   user_id    |   integer  | not null, FK |
* album_id references Albums , user_id references Users

