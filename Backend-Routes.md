## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

- `GET /api/users/:id` - returns user's information
- `POST /api/users` - creates user
- `PATCH /api/users/:id` - edits the user's information when the user is the current user

### `sessions`
- `POST /api/session` - log in
- `DELETE /api/session` - log out


### `servers`
- `GET /api/servers` - returns all servers
- `GET /api/servers/:id` - returns server
- `POST /api/servers` - creates server
- `PATCH /api/servers/:id` - edits server
- `DELETE /api/servers/:id` - delete server


### `channels`
- `POST /api/channels` creates a new channel
- `GET /api/channels/:id` returns the channel, its messages
- `UPDATE /api/channels/:id` edits the channel's name
- `DELETE /api/channels/:id` deletes the channel and all of its messages



### `direct_messages`
- `POST /api/direct_messages` creates a new direct_messages
- `GET /api/direct_messages/:id` returns the direct_messages, its messages
- `DELETE /api/direct_messages/:id` deletes the direct_messages and all of its messages


### `messages`
- `POST /api/messages` - creates message
- `PATCH /api/messages/:id` - edits message
- `DELETE /api/messages/:id` - deletes message


### `memberships`
- `POST /api/memberships` - creates membership
- `DELETE /api/memberships/:id` - deletes membership