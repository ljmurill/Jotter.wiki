
## Likes

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| user_id | integer | not null, foreign key references Users |
| post_id | integer | not null, foreign key references Posts |
| comment_id | integer | not null, foreign key references Comments |