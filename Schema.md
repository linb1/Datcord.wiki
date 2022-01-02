# Postgres Database Schema

## `users`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `username`  | string  | not null, indexed  |
| `email`  | string  | not null, indexed, unique  |
| `date_of_birth`  | date  | not null |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `username`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `username` minimum length: 2 characters
- password (for `password_digest`) minimum length: 6 characters

## `servers`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `owner_id`  | integer  | not null, indexed, foreign key  |
| `name`  | string  | not null, indexed  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `owner_id`
- `owner_id` references `users`
- index on `name`

## `channels`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `server_id`  | integer  | not null, indexed, foreign key  |
| `name`  | string  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `server_id`
- `server_id` references `servers`

## `direct_messages`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key  |
| `friend_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `user_id`
- `user_id` references `users`
- index on `friend_id`
- `friend_id` references `users`
- index on `[:user_id, :friend_id], unique: true`

## `messages`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed, foreign key  |
| `chattable_id`  | integer  | not null, indexed, foreign key  |
| `chattable_type`  | string  | not null  |
| `body`  | string  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `sender_id`
- `sender_id` references `users`
- index on `chat_id`
- `chattable_id` references `channels` or `direct_messages`
- `chattable_type` values will be "channel" or "direct_message" (polymorphic association)

## `membership`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key  |
| `server_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `user_id`
- `user_id` references `users`
- index on `server_id`
- `server_id` references `servers`
- index on `[:user_id, :server_id], unique: true`

## `friendship`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key  |
| `friend_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

- index on `user_id`
- `user_id` references `users`
- index on `friend_id`
- `friend_id` references `users`
- index on `[:user_id, :friend_id], unique: true`



