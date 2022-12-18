![Holler - Yelp Clone](https://user-images.githubusercontent.com/66697456/208325132-78749c38-f9ce-4e7a-a5af-f844ce6e93c6.png)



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

