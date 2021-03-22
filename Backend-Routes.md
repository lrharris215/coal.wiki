# HTML </br>
- GET /staticpage #root

# API Endpoints
## Users

- POST api/users
    - For creating a new user account. 
- GET api/users/userID
    - User show page(library)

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
- POST api/purchases
    - Adds a new purchase. 

## Reviews
- GET api/games/:gameId/reviews
    - Index. Only need reviews for a specific game at a time. Should be nested. 
- POST api/games/:gameId/reviews
    - Creates a new review tied to a specific game. 

# Bonus
## Reactions
- POST api/reviews/:reviewId/reactions
    - Creates a new reaction on a review.
- DELETE api/reviews/:reviewId/reactions/:reactionId
    - Undoes a reaction. 
