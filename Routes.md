## Frontend Routes
*  `/`
*  `/login`
*  `/signup`
*  `/feed`
*  `/users/userId`
*  `/upload`

## API Routes
### users
*  `GET /api/user/:id` - get an individual users data
*  `POST /api/users` - create a user
### photos
*  `GET /api/photos` - returns photos, can be filtered
*  `GET /api/photo/:id` - returns a single photo
*  `POST /api/photos` - creates a photo
*  `PATCH /api/photos/:id` - edit a photo
*  `DELETE /api/photos/:id` - delete a photo
### session
*  `POST /api/session` - create(login) a session
*  `DELETE /api/session` - destroy(logout) a session