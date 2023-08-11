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


### bills


### comments
* `POST /api/comments` - comment a bill
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment