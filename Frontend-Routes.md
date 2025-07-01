## Frontend Routes (React Router)

| **Path**                     | **Component**                      | **Description**                            |
|-----------------------------|------------------------------------|--------------------------------------------|
| `/`                         | `HomePage`                         | Landing page with hero, search, featured trips |
| `/login`                    | `LoginForm`                        | Login form                                 |
| `/signup`                   | `SignupForm`                       | Signup/registration form                   |
| `/spots`                    | `ViewAllProperties`                | List of all spots/destinations             |
| `/spots/:spotsId`           | `SpotDetail`                       | Show detailed info about a single spot     |
| `/create-spot`              | `CreateSpotForm` (User-only)       | Create a spot by filling a form            |
| `/reviews`                  | `Review`                           | List of all reviews (for a spot)           |
| `*`                         | `NotFoundPage`                     | 404 fallback route                         |
