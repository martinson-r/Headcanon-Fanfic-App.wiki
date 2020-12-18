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
* Sequelize `belongsToMany` `Bookshelves` association

## `BookShelves`
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
shelfName | string(50) | not null
userId | integer | not null, foreign key
createdAt | datetime | not null
updatedAt | datetime | not null
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsToMany` `Books` association

![Database Schema Diagram](https://i.imgur.com/XYlrNd4.png)