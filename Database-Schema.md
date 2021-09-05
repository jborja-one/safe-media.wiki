<br />
<br />

<p align='center'>
  <img src='https://safemedia-capstone.s3.us-east-2.amazonaws.com/Public/database-schema.png' width='500px' >
</p>

# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| first_name      | string     | not null     |
| last_name       | string     | not null     |
| password        | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* email : Unique : true 

# Groups
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| group_category  | string     | not null     |
| group_title     | string     | not null     |
| group_icon_id   | text       | nullable     |
| user_id         | integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users 
* group_icon_id references Group Icons

# Group Icons
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| name            | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     | 

# Albums
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| album_category  | string     | not null     |
| album_title     | string     | not null     |
| album_icon_id   | text       | nullable     |
| group_id        | Integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* group_id references Groups 
* album_icon_id references Album Icons 

# Album Icons
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| name            | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     | 

# Media Items
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| item_name       | string     | not null     |
| album_id        | Integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* album_id references Albums 

# Comments
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| comment         | text       | not null     |
| album_id        | integer    | not null     |
| user_id         | integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* album_id references Albums
* user_id references User 