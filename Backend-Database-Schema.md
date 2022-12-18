![Holler - Yelp Clone](https://user-images.githubusercontent.com/66697456/208325031-c35317aa-182f-4e7a-82d0-5f7e62ba59bb.png)



### User
|column name  | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| profile_name | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| hashed_password | varbinary   |   not null |
| biography    | varchar(256)    |   |
| location | varchar (256) | |
| location | varchar (256) | |
| profile_image | varchar(256)| not null |
| created_at| datetime| now(), not null|
| updated_at| datetime| now(), not null|

### Business
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
| created_at| datetime| now(), not null|
| updated_at| datetime| now(), not null|

### Review
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### Review
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### Business Attribute
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### Business Category
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### Review
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

