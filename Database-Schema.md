Schema for PostgresQL using Sequelize ORM

## `Users`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userName | varchar(50) | not null, unique
email | varchar(50) | not null, unique
hashedPassword | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* unique on `username`
* unique on `email`
* Sequelize `hasMany` `Bookshelves` association
* Sequelize `belongsTo` `FriendsLists` association

## `FriendsLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userId | integer | not null, foreign key
userFriendsId | integer | not null, foreign key
* Sequelize `hasMany` `Users` association
* Sequelize `hasMany` `UserFriends` association

## `UserFriends`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
userId | integer | not null, foreign key
* Sequelize `belongsTo` `FriendsLists` association


## `FicShelves`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
shelfName | string(50) | not null
userId | integer | not null, foreign key
ficListId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Users` association
* Sequelize `hasOne` `FicLists` association


## `Fics`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
title | varchar(100) | not null
synopsis | string | not null, unique
authorListsId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `AuthorLists` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `GenreLists` association

## `FicLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
privateStatus | boolean | not null
readStatus | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `SeriesLists` association
* Sequelize `hasOne` `FicShelves` association

## `SeriesLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `Genres` association

## `Series`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
seriesName | string(50) | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `GenreLists` association

## `SeriesLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `FicLists` association
* Sequelize `belongsToMany` `Genres` association

## `Reviews`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
ficId | integer | not null, foreign key
rating | integer | not null
review | string | not null, unique
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Fics` association

## `Authors`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
authorName | varchar(50) | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `AuthorLists` association

## `AuthorLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
authorId | integer | not null
ficId | integer | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Authors` association

## `LinkLists`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
websiteId | integer | not null
link | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Websites` association

## `Websites`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
websiteName | varchar(100) | not null, unique
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsToMany` `Websites` association

![Database Schema Diagram](https://i.imgur.com/1GovzaB.png)