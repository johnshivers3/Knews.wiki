![paper](https://live.staticflickr.com/65535/51338619215_e28e7dd29c_c.jpg)
## Search

### GET /api/search/:query 
   * returns results of query input from news api

### GET /search/top-headlines
   * return top headlines

### POST /api/users 
   * sign up user

## Users

### GET /api/users/:userId 
   * return specific user

### GET /api/users 
   * returns a list of users

### POST /api/users 
   * sign up user

## Session
### POST /api/session 
   * login

### DELETE /api/session 
   * logout

## User Preferences
### POST /api/pref/:userId
   * associate topic to user in database

### GET /api/pref/:userId/
   * get topics to associated with user

### GET /api/pref/:userId/:followId
   * get specific topic associated with user

### DELETE /api/pref/:userId/:followId
   * delete topics to associated with user

## Followed Topics
### POST /api/follows/:userId
   * associate topic to user in database

### GET /api/follows/:userId/
   * get topics to associated with user

### GET /api/follows/:userId/:followId
   * get specific topic associated with user

### DELETE /api/follows/:userId/:followId
   * delete topics to associated with user

## Saved Articles
### POST /api/saved/:userId
   * associate article to user in database

### GET /api/saved/:userId/
   * get article to associated with user

### GET /api/saved/:userId/:savedId
   * get specific article associated with user

### DELETE /api/saved/:userId/:savedId
   * delete articles to associated with user