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
| group_cetegory  | string     | not null     |
| group_title     | string     | not null     |
| icon_img        | text       | nullable     |
| user_id         | integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users 

# Albums
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| album_category  | string     | not null     |
| album_name      | string     | not null     |
| icon_img        | text       | nullable     |
| group_id        | Integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* group_id references Groups 

# Media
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