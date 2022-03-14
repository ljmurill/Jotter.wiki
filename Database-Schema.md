## Users

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| email | string | not null, unique |
| hashPassword| string | not null|
| profile_pic | text | nullable |
| background_image | text | nullable |



## Posts

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| image | text | nullable |
| thoughts | text | not null |
| user_id | integer | not null, foreign key references Users |
| username | string(50)  | not null |
| profile_pic | text | not null |
| createdAt | datetime | not null |

## Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| image | text | nullable |
| comment | text | not null |
| post_id | integer | not null, foreign key references Posts |
| user_id | integer | not null, foreign key references Users |
| username | string(50)  | not null |
| profile_pic | text | not null |
| createdAt | datetime | not null |


## Likes

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| user_id | integer | not null, foreign key references Users |
| post_id | integer | not null, foreign key references Posts |
| comment_id | integer | not null, foreign key references Comments |


## Followers

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| followed_id | integer | not null, foreign key references Users |
| follower_id | integer | not null, foreign key references Users |