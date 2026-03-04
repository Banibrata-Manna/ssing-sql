# Getting Started with MySQL
- **Logging in through MySQL Shell or Command Line** - mysql -u <username> -p
- Listing all the databases - show databases;
- Creating a new database - create database <database_name>;
- Selecting a database - use <database_name>;
- Listing all the tables in a database - show tables;

NOTE - MySQL is case sensitive, but it depends on a setting called "lower_case_table_names". If it is set to 1, then it is case insensitive. If it is set to 0, then it is case sensitive.

## Data Definition Language (DDL)
- Creating a table - create table <table_name> (column_name data_type, column_name data_type, ...);

```
CREATE TABLE `TEST` (
  `id` int NOT NULL,
  `description` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) 
```

- Altering a table - alter table <table_name> add column <column_name> <data_type>;

```
ALTER TABLE test ADD COLUMN description2 VARCHAR(4096);

ALTER TABLE test MODIFY id INT NOT NULL AUTO_INCREMENT;
```

- Dropping a table - drop table <table_name>;

```
DROP TABLE test;
```

- Listing all the tables in a database - show tables;
- Listing all the columns in a table - describe <table_name>;
- Listing all the columns in a table - show columns from <table_name>;