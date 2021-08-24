<br />
<br />

<p align='center'>
  <img src='https://safemedia-capstone.s3.us-east-2.amazonaws.com/Public/safemedia-db.png?response-content-disposition=inline&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMSJIMEYCIQCveKMyYN3s34vFrEMxywd4YdWAXaDyuTdg5C4an%2BaIhQIhAPtopbrQBcxuGNRdsUO9hJCDEzWXfFjN3l6%2FwlztnFkaKtACCBkQABoMNjQzNzY1OTYxODY4IgyPP2Tsr90tjZvn7f4qrQIdusxO0Lud6TPa6MLO4CVOZgcVJTdn%2BMrQysEXxaAbJPoPjjL00oGGpWl87Lalt48pShxt6pGeDDi8Nr9ugeEehCoyDrpslDmgvIOwiatFKXL9kGePfDGIca%2FOuRgfrzrRJ%2FLESh9C%2BEXg0F7mwjWHU5aCBxtERL5iHWSC2pf38hC9XSyKOEhcnJDazvFky0oVfPLvwdR2eo18mhL6HubgsptGtA4xRrv3og9ZWc%2FuGwL0r9qfPje6voZts9jXmg5q%2BvmBGM8TewtlbTtnmBIpXMi8E2ji907BS7Yf1nB1StZPIJLfR%2Fn942L5Q9aaXS5G%2Bn%2F4Cjn7%2FcfGkBXJtgu7oVhnywvm%2ByS9M%2Byd7d%2FBglehns%2BTa2e0c5td%2Ff8YQEgqUsVB7BjEMQ52yFxOMNeCj4kGOrQCKmXo4vmBmGfvUoM4UHQ3rXIyRz6jguJ3J2Q2lOlJ9aFTja4l2jZambXJEYLo2xL5oovV22kV6yY7S0PBH%2BOG81hTZA%2B4CXK5ms3UeVy9SzTgBb2B6pF5rrqPemmhYErArCqcH9ppqbU%2FxnWT2pzHFt6TNcmflTMGQPm76eONXJgEdGzgatpb3ctUS6xZNb9i5as7Y4LgKYhq%2BlACYOn4ySqrXZ5LTbPin%2B0WziAQ%2BIprG%2BGMU83Cf%2B5ZjKnDsoczfwgvBy47p5KsAa6mop784shoVivNrWD09HNxkWvly7bWt96P3EYDEX3JBQv%2FMn47U3MQSrIs3SeAhP%2FjADMOeSj5JlrjCjhFFtdkAnGfmQqx6Ee3A976I%2BsI%2Fok6EFvZALhWevytGv0ZYvXEuoPyFUvu92M%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20210824T033915Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAZLY3RASGPRYRIO4M%2F20210824%2Fus-east-2%2Fs3%2Faws4_request&X-Amz-Signature=0aa8a977aa70c97f46aead8f94b298607c6dee2404f2e8edf39b14b31c445e72' width='500px' >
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