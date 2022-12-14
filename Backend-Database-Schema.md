### Users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| profile_name | varchar(50) | not null, unique |
| email | varchar(50) | not null, unique|
| biography    | varchar(256)    |   |
| location | varchar (256) | |
| hashed_password | varbinary   |   not null |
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