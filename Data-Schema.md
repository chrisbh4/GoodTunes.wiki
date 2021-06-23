# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| Hashed Password | string     | not null     |

# Shelfs // joins table
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null , PK |
| user_id     | integer    | not null, FK  |
| album_id    | integer    | not null ,FK  |
| listened_to | boolean    | not null      |

# Albums
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
|      id      |   integer  | not null, PK |
|    comment   |   string   |   not null   |
|   album_id   |   integer  | not null ,FK |
|   user_id    |   integer  | not null, FK |

# Reviews
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
|      id      |   integer  | not null, PK |
|    comment   |   string   |   not null   |
|   album_id   |   integer  | not null ,FK |
|   user_id    |   integer  | not null, FK |

