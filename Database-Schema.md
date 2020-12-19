Schema for PostgresQL using Sequelize ORM

## `Users`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userName | string(255) | not null, unique
email | string(255) | not null, unique
hashedPassword | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* unique on `username`
* unique on `email`
* Sequelize `hasMany` `Bookshelves` association
* Sequelize `hasMany` `FriendsLists` association

## `FriendsLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userId | string(255) | not null, unique
* Sequelize `belongsTo` `Users` association


## `BookShelves`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
shelfName | string(50) | not null
userId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Users` association

## `BookShelfLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
shelfName | string(50) | not null
bookShelfId | integer | not null, foreign key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `BookShelves` association
* Sequelize `belongsToMany` `Fics` association

## `Fics`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
title | string(50) | not null
synopsis | string(50) | not null
authorListsId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `AuthorLists` association
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `GenreLists` association

## `FicLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
bookShelfId | integer | not null, foreign key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `GenreLists` association

## `GenreLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `Genres` association

## `Genres`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
genreName | string(50) | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `GenreLists` association

## `AuthorLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `Genres` association

![Database Schema Diagram](https://i.imgur.com/G1puu2R.png)