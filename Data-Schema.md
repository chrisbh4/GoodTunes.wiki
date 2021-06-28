# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| hashedPassword  | string     | not null     |
* username : Unique : true 

# Shelves
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
|   id        | integer    | not null , PK |
|  name       | string     | not null      |
| userId      | integer    | not null, FK  |
* userId references Users 

# AlbumLists ( joins table )
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
|   id        | integer    | not null , PK |
|  shelfId    | integer    | not null, FK  |
| albumId     | integer    | not null ,FK  |
| listenedTo  | boolean    | not null      |
* albumId references Albums , listenedTo default to false, shelfId references shelfs

# Albums
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            | not null ,PK |
|     title    |            string             |   not null   |
|    artist    |            string             |   not null   |
|   genreId    |            integer            |  not null,FK |
|  ownerCount  |            integer            |   not null   |
|  releaseDate |            integer            |   not null   |
|    imgSrc    |             text              |   not null   |
* ownerCount default value is zero ( 0 ), genreId references Genres

# Reviews ( joins table )
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
|      id      |   integer  | not null, PK |
|    comment   |   string   |   not null   |
|    rating    |   integer  |              |
|    albumId   |   integer  | not null ,FK |
|    userId    |   integer  | not null, FK |
* albumId references Albums , userId references Users
* rating: min = 0, max = 10

# Genres 
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|      id      |   integer   | not null, PK |
|     name     |    string   |   not null   |
* name is Unique

# Songs
| Column Name | Data Type |    Details    |
|:-----------:|:---------:|:-------------:|
|      id     |  integer  | not null , PK |
|   trackNum  |  integer  |   not null    |
|    title    |   string  |    not null   |
|   albumId   | integer   | not null , FK |
* albumId references Albums 