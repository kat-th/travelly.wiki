## User Authentication

| Method | Endpoint                             | Description                                           |
|--------|--------------------------------------|-------------------------------------------------------|
| GET    | `/api/session`                       | Get the current user                                  |
| POST   | `/api/session`                       | Log in a user                                         |
| POST   | `/api/users`                         | Sign up a user                                        |

### Spots

| Method | Endpoint                             | Description                                           |
|--------|--------------------------------------|-------------------------------------------------------|
| GET    | `/api/spots`                         | Get all spots                                         |
| GET    | `/api/spots/current`                 | Get all spots owned by the current user              |
| GET    | `/api/spots/:id`                     | Get details of a spot from an ID                     |
| POST   | `/api/spots`                         | Create a spot                                        |
| PUT    | `/api/spots/:spotId`                 | Edit a spot                                          |
| DELETE | `/api/spots/:spotId`                 | Delete a spot                                        |
| POST   | `/api/spots/:spotId/images`          | Add an image to a spot based on the spot's ID        |

### Reviews

| Method | Endpoint                             | Description                                           |
|--------|--------------------------------------|-------------------------------------------------------|
| GET    | `/api/reviews/current`               | Get all reviews of the current user                  |
| GET    | `/api/spots/:spotId/reviews`         | Get all reviews for a spot                           |
| POST   | `/api/spots/:spotId/reviews`         | Create a review for a spot                           |
| PUT    | `/api/reviews/:reviewId`             | Edit a review                                        |
| DELETE | `/api/reviews/:reviewId`             | Delete a review                                      |
| POST   | `/api/reviews/:reviewId/images`      | Add an image to a review based on the review's ID    |
