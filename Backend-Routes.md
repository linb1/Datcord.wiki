## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

- `GET /api/users/:id` - returns user's information, friends, server, direct messages
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/:id` - edits the user's information when the user is the current user

### `sessions`
- `POST /api/session` - signs a user in
- `DELETE /api/session` - signs a user out


### `servers`
- `GET /api/servers` - returns all servers
- `GET /api/servers/:id` - returns server information, its channels, and members
- `POST /api/servers` - creates a new server
- `PATCH /api/servers/:id` - edits server information
- `DELETE /api/servers/:id` - delete server and all its channels and members


### `channels`
- `POST /api/channels` creates a new channel
- `GET /api/channels/:id` returns the channel and its messages
- `PATCH /api/channels/:id` edits the channel's name
- `DELETE /api/channels/:id` deletes the channel and its messages



### `direct_messages`
- `POST /api/direct_messages` creates a new direct_messages
- `GET /api/direct_messages/:id` returns the direct_messages and its messages
- `DELETE /api/direct_messages/:id` deletes the direct_messages and its messages


### `messages`
- `POST /api/messages` - sends message to either a channel or direct message
- `PATCH /api/messages/:id` - edits message
- `DELETE /api/messages/:id` - deletes message


### `memberships`
- `POST /api/memberships` - adds a new member to the server
- `DELETE /api/memberships/:id` - removes a member from the server

### `friendships`
- `GET /api/friendships/:id` - returns a friend of the user
- `POST /api/friendships` - adds a new friend to the user
- `DELETE /api/friendships/:id` - removes a friend from the user