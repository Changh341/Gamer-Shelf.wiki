# Games
* GET /games queries all games existing in the database
* GET /games/:id query a single game

# Shelves
* GET /users/:id/shelves grabs all shelves corresponding to the user
* GET /users/:id/shelves/:id queries a specific shelf
* POST /users/:id/shelves creates a shelf for the user
* PUT /users/:id/shelves/:id allows the user to edit a shelf
* DELETE /users/:id/shelves/:id deletes the corresponding shelf

# Reviews
* GET /games/:id/reviews grabs all reviews to the game
* POST /games/:id/reviews creates a new review
* PUT /games/:id/reviews edits a review
* DELETE /games/:id/reviews deletes a review 