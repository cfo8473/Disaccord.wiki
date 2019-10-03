# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/` - returns the user information of the specified server
* `POST /api/users` - signup path

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`
* `GET /api/servers` - returns relevant servers of the logged in user
* `GET /api/servers/:id` - return server
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:id` - edits a server
* `DELETE /api/chirps/:id` - remove a server

### `channels`
* `GET /api/servers/:id/:channelId` - returns channels of a specified server
* `POST /api/servers/:id/` - creates a channel
* `PATCH /api/servers/:id/:channelId` - edits a channel
* `DELETE /api/servers/:id/:channelId` - remove a channel

### `messages`
* `GET /api/servers/:id/:channelId/messages/`- returns messages of a specified channel of a server
* `POST /api/servers/:id/:channelId/messages` - creates a message
* `PATCH /api/servers/:id/:channelId/messages/:messageId` - edits a message
* `DELETE /api/servers/:id/:channelId/messages/:messageId` - remove a message
