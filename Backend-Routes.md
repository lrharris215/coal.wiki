# HTML </br>
- GET /staticpage #root

# API Endpoints
## Users
- GET api/users/:userID
    - The users show page. Shows their username and a list of games in their library, as well as any reviews they have left. (This is a little different from real Steam. Maybe unnecessary for the scope of the project?)
- POST api/users
    - For creating a new user account. 

## Session
- POST api/session
    - Log-in, creating a new session.
- DELETE api/session
    - Log-out, ending the session. 

## Games
- GET api/games
    - Index of all the games.
- GET api/games/:gameID
    - Show page of an individual game.

## Purchases
- GET api/user/:userId/purchases
    - Retrieves the list of games a user has purchased. (Library?)
- POST api/user/:userId/purchases
    - Adds a new purchase. 

## Reviews
- GET api/games/:gameId/reviews
    - Index. Only need reviews for a specific game at a time. Should be nested. 
- POST api/games/:gameId/reviews
    - Creates a new review tied to a specific game. 

## Reactions
- POST api/reactions
    - Creates a new reaction on a review.
- DELETE api/reactions/:reactionId
    - Undoes a reaction. 
