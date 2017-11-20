## Frontend Routes
*  `/`
*  `/login`
*  `/signup`
*  `/feed` - main home/feed
*  `/photo` - show photo
*  `/users/userId` - show profile
*  `/upload` - upload photo


## API Routes
### users
*  `POST /api/users` - create a user
### photos
*  `GET /api/photos` - returns photos, can be filtered
*  `GET /api/photos/:id` - returns a single photo
*  `POST /api/photos` - creates a photo
*  `PATCH /api/photos/:id` - edit a photo
*  `DELETE /api/photos/:id` - delete a photo
### session
*  `POST /api/session` - create(login) a session
*  `DELETE /api/session` - destroy(logout) a session