# Flickr Schema
## Users
| column name | data type | details |
| ----------- | --------- | ---------- |
|      id     | integer   | not null, primary key |
| username    | string    | not null, indexed |
| password_digest | string | not null|
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
## Photos 
| column name | data type | details |
| ----------- | --------- | ---------- |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key|
| image_url | string | not null |
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
## Albums
| column name | data type | details |
| ----------- | --------- | ---------- |
| id | integer | not null, primary key |
| title | string | not null |
| user_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
## Comments 
| column name | data type | details |
| ----------- | --------- | ---------- |
| id | integer | not null, primary key |
| body | text | not null |
| photo_id | integer | not null, indexed, foreign key |
|author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
## Tags
| column name | data type | details |
| ----------- | --------- | ---------- |
| id | integer | not null, primary key |
| name | string | not null |
| photo_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |