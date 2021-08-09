![paper](https://live.staticflickr.com/65535/51338619215_e28e7dd29c_c.jpg)
## Search

### GET /api/search/title/:query 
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
### POST /api/pref/
   * associate preferences to user in database

### GET /api/pref/
   * get preferences to associated with user

### DELETE /api/pref/:followId
   * delete topics to associated with user

## Followed Topics
### POST /api/follows/
   * associate topic to user in database

### GET /api/follows/
   * get topics to associated with user

### GET /api/follows/:followId/
   * get specific topic associated with user

### DELETE /api/follows/:followId/
   * delete topics to associated with user

## Saved Articles
### POST /api/saved/
   * associate article to user in database

### GET /api/saved/
   * get article to associated with user

### GET /api/saved/:savedId
   * get specific article associated with user

### DELETE /api/saved/:savedId
   * delete articles to associated with user