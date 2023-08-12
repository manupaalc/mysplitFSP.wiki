# Backend Routes

## HTML
* `GET /` - ` StaticPagesController#FrontendIndex`

## API Endpoints
### users
* `GET /api/users` for the User Search feature
* `POST /api/users` sign up

### session
* `GET /api/session` -restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out




### expenses
* `GET /api/expenses` -get all the expenses
* `POST /api/expenses` - create new expense
* `PATCH /api/expenses/:id`- edit an existing expense
* `DELETE /api/expenses/id` - delete an existing expense

### expenseSplits
* `POST /api/expenseSplit` - create new expense
* `PATCH /api/expenseSplit/:id`- edit an existing expense
* `DELETE /api/expenseSplit/:id` - delete an existing expense


### comments
* `POST /api/comments` - comment a bill
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment