| Path | HTTP Verb | Meaning| 
|------|-----------|--------|
| /api/auth/ | GET | Authenticate user |
| /api/auth/login | POST | Login user |
| /api/auth/logout | GET | Logout user |
| /api/auth/signup | POST | Signup new user |
| | | |
| | | |
| /api/users/ | GET | Send back data for all users |
| /api/users/:id | GET | Send back data for one user |
| /api/users/reviews/ | GET | Get all reviews for all users |
| /api/users/:userId/reviews/ | GET | Get all reviews for one user |
| /api/users/:userId/reviews/ | POST | Create a review for one user |
| /api/users/:userId/reviews/ | PATCH | Edit a review for one user |
| /api/users/:userId/reviews/:reviewId | GET | Get one review for one users |
| /api/users/:userId/watchlist/ | GET | Get watchlist for one user |
| /api/users/:userId/watchlist/ | POST | Add movie to user's watchlist |
| /api/users/:userId/watchlist/:watchlistId | PATCH | Edit movie in user's watchlist |
| /api/users/:userId/watchlist/:watchlistId | DELETE | Delete movie in user's watchlist |
| /api/users/:userId/follows/followed | GET | Get list of people user is following |
| /api/users/:userId/follows/followers | GET | Get list of people following user |