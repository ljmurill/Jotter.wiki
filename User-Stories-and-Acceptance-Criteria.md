# Signing up
## Create User
* As a non authorized user I should be able to create an account so that I can have create my own tweets, and engage with other tweets.
### Acceptance Criteria
* When I navigate to the site, I am directed to a login page with a clear sign up button.
* When I click the sign up button, I am directed to a sign up form to create an account.
* When signing up I should be prompted to enter a username, email address, password, confirm password and a button to submit and redirect to a home page. 
* If I unsuccessfully try to sign up, the page should refresh with the info I have already input filled in.
* I want to feel like my account is safe. My account should not be able to be logged into with false information.

## Log in
* As a registered and authorized user, I want to be able to log into Thoughts website, so I can tweet, like, and comment. 
### Acceptance Criteria
* When I'm on the log in page
    * I would like to be able to log in with an email and password.
    * I would like to be logged in once I submit the log in form.
* If email or password are invalid I will receive an invalid message and prompt with the login form again.

## Log out
* As a registered and authorized user, I want to be able to log out from the Thoughts website, so I can insure my accounts safety.
### Acceptance Criteria
* When I'm logged in a log out button will appear in the navigation.
* If I click the log out button I will be redirected to the home page and my session will end.

## Tweets
## Create Tweet
* As a registered user, I want to be able to create my own tweet on the website, so I can share my interests with others.
### Acceptance Criteria 
* When I'm logged in there will be a "Tweet" button.
* When I click the button I am directed to a tweet form with body field, and a submit button.
* Once I click the submit button I will be directed to my home page.

## Read Tweet
* As a registered user, I want to be able to click on a tweet, so I can view the selected tweet.
### Acceptance Criteria 
* When clicking on the image or text of the tweet I will get directed to the specific tweet page.
* The page will show the title and body of the tweets.
* The tweet page will have a like and comment button.

## Update Tweet
* As a registered user, I want to be able to click the edit button, so I can change my selected tweet.
### Acceptance Criteria 
* In the tweet page there will be an edit button.
* Once I click the edit button I will be directed to the tweet form with the tweet already filled.
* I will be able to edit the input in the form.
* Once the changes are made there will be a confirm update button.
* When clicking the update button the changes will be saved and will see my changes on the tweet.

## Delete Tweet
* As a registered user, I want to be able to click a delete button, so I can delete any of my tweets.
### Acceptance Criteria
* On the tweet page there will be a delete button.
* When I click the delete button I will be directed to a confirmation page.
* In the confirmation page there will be a delete and cancel button.
* If I click the delete button the tweet will be deleted and I will be directed to my profile page with all my tweets.
* If I click the cancel button I will be directed to the original page I was on.

# Comments
## Read Comments
* As a registered user, I want to be able to read comments on tweets, so I can see the opinions of other users.
### Acceptance Criteria
* When I'm on a tweet page, I will see an icon for comments.
* When I click on the tweet, I will be able to see a thread of all the comments on the tweet.
* The comments will be ordered.

## Create Comment
* As a registered user, I want to be able to comment on tweets, so I can share my opinions.
### Acceptance Criteria
* There will be an icon for comments.
* When clicking the icon a modal will pop up where I can tweet a comment.
* My new comment will be added to the list of tweeted comments for the tweet.

## Update Comment
* As a registered user, I want to be able to edit my comments, so that I can fix mistakes and rephrase if necessary.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing my own comments.
* When I click the edit button, the modal will re-appear, pre-populated with the text from my original comment.
* I can make changes, and click a submit button on the form to update my comment.

## Delete Comment
* As a registered user, I want to be able to delete my comments, so that I can remove the comment from the tweet.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing comments that I wrote on tweets.
* When I click the delete button, my comment will be removed from the comments section.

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

# Follows
## Create Follow
* As a registered and authorized user, I want to be able follow other users, so I can read their tweets on my feed.
### Acceptance Criteria
* When I'm on a profile user page, there will be a "follow" button next to there name.
* When I click the button, the "follow" button will change to "unfollow" to ease the unfollowing process.
* The author's tweets will then appear on my main feed.

## Delete Follow
* As a registered and authorized user, I want to be able to unfollow anyone I have followed, so I can no longer see their tweets on my feed.
### Acceptance Criteria
* When I'm on there profile, there will be a "unfollow" button next to the author's name.
* When I click the button, the "unfollow" button will change to "follow" and vice versa for unfollowing.
* The author's tweets will then no longer appear on my feed.