tbd
## `users`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `username`  | string  | not null, indexed  |
| `email`  | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `server`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `owner_id`  | string  | not null, indexed, foreign key  |
| `name`  | string  | not null, indexed  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `channel`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `server_id`  | integer  | not null, indexed, foreign key  |
| `name`  | string  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `friendship`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key  |
| `friend_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `membership`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key  |
| `server_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `messages`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed, foreign key  |
| `chat_id`  | integer  | not null, indexed, foreign key  |
| `chat_type`  | string  | not null  |
| `body`  | string  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

## `messages`

|column name   |  data type |  details |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed, foreign key  |
| `chat_id`  | integer  | not null, indexed, foreign key  |
| `chat_type`  | string  | not null  |
| `body`  | string  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

