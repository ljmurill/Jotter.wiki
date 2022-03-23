# Likes
## Create Likes
* As a registered and authorized user, I can like tweets on my feed.
### Acceptance Criteria
* When seeing a tweet or comment there will be a like button.
* When I click the like button the color will change to show that I have liked it.

## Delete Likes
* As a registered and authorized user, I want to be able to remove my likes from any tweets that I've liked in the past, so I can remove the like if I realize I do not like the tweet.
### Acceptance Criteria 
* Inside the tweet modal comment section there will be a button that will indicate whether I have liked the tweet or not.
* When I click the button, the heart icon goes from red to no color and will be unliked if I return to the tweet.

## Likes

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| user_id | integer | not null, foreign key references Users |
| post_id | integer | not null, foreign key references Posts |
| comment_id | integer | not null, foreign key references Comments |