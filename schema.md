# PostgreSQL Schema
## users
| column name       | data type | constraints               |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `phone_num`       | string    |                            |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `avatar_url`      | string    |                           |
| `status`          | string    |                           |
| `bio`             | string    |                           |
| `pronouns`        | string    |                           |
| `created_at`      | datetime  | not null                  |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `phone_num, unique: true`
- `has_many :servers, through :server, class_name :user_server`
- `belongs_to :server, through :server, class_name :user_server`
- `has_many :messages`
- `has_many :frienders, through :friends`
- `has_many :friendees, through :friends`
## servers
| column name   | data type | constraints                |
|---------------|-----------|----------------------------|
| `id`          | bigint    | not null, primary key      |
| `name`        | string    | not null                   |
| `moderator_id`| bigint    | not null, indexed          |
| `icon_url`    | string    |                            |
| `invite_code` | string    |                            |
| `created_at`  | datetime  | not null                   |
- `has_many :users`
- `has_many :channels`
- `belongs_to :moderator, through :moderator, class_name :user_server`
## channels
| column name | data type | constraints             |
|-------------|-----------|-------------------------|
| `id`        | bigint    | not null, primary key   |
| `server_id` | bigint    | not null                |
| `name`      | string    | not null                |
| `category`  | bigint    | not null                |
| `type`      | string    | not null                |
| `topic`     | string    | not null                |
| `created_at`| datetime  | not null                |
- `belongs_to :server`
- `has_many :messages`
## messages
| column name  | data type | constraints             |
|--------------|-----------|-------------------------|
| `id`         | bigint    | not null, primary key   |
| `user_id`    | bigint    | not null                |
| `channel_id` | bigint    | not null                |
| `content`    | text      | not null                |
| `type`       | text      | not null                |
| `created_at` | datetime  | not null                |
- `belongs_to :user`
- `belongs_to :channel`
## direct_messages
| column name  | data type | constraints             |
|--------------|-----------|-------------------------|
| `id`         | bigint    | not null, primary key   |
| `user_id`    | bigint    | not null                |
| `created_at` | datetime  | not null                |
- `belongs_to :user`
- `belongs_to :friendship, class_name: friends`
- `has_many :messages`

# Join Tables
## user_server
| column name | data type | constraints           |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, indexed     |
| `server_id` | bigint    | not null, indexed     |
| `group_id`  | bigint    |                       |
| `created_at`| datetime  | not null              |
- `belongs_to :server`
- `belongs_to :moderator`
- index on `[:server_id, :user_id], unique: true`
## friends
| column name    | data type | constraints           |
|----------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `friender_id`  | bigint    | not null, indexed     |
| `friendee_id`  | bigint    | not null, indexed     |
| `status`       | bigint    | not null, indexed     |
| `created_at`   | datetime  | not null              |
- index on `[:friender_id, :friendee_id], unique: true`
- `has_one :direct_message, class_name :direct_messages`
- `belongs_to :friender, class_name :users`
- `belongs_to :friendee, class_name :users`