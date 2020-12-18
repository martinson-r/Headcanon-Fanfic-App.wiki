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

![Database Schema Diagram](https://i.imgur.com/XYlrNd4.png)