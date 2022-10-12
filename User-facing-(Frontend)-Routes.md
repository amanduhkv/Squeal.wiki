## `/`
#### Homepage
The page renders a navigation bar with login and sign up buttons and a search bar if no user is logged in. If logged in, the login and sign up buttons become a profile button that leads to the user's information.

Whether logged in or not, the page displays the most recent activity on Squeal as well as different types of food that users are able to search for.

#### List Business Button
This page renders a button that leads logged in users to a form where they can input information to list a new business.

#### Log in Modal
Within the homepage, the login button opens a modal that renders the log in form.

#### Sign up Modal
Within the homepage, the sign up button opens a modal that renders the sign up form.

- `GET /`
- `POST /`


## `/biz/:biz_id`
This page displays the individual business information.
A logged in user is able to edit or delete their business.

- `GET /biz/:biz_id`
- `PUT /biz/:biz_id`
- `DELETE /biz/:biz_id`

## `/biz/current`
This page shows all of the current businesses owned by the current logged in user.

- `GET /biz/current`

## `/reviews/current`
This page displays the reviews made by the current logged in user.

- `GET /reviews/current`
