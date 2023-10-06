# PostgreSQL Schema
## users
| column name       | data type | constraints               |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `avatar_url`      | string    |                           |
| `status`          | string    |                           |
| `bio`             | string    |                           |
| `pronouns`        | string    |                           |
| `created_at`      | datetime  | not null                  |
- index on `username, unique: true`
- index on `email, unique: true`
- `has_many :servers_joined, through :server, source :user_servers`
- `has_many :servers`
- `has_many :messages`
- `has_many :frienders, through :friends`
- `has_many :friendees, through :friends`
## servers
| column name   | data type | constraints                   |
|---------------|-----------|-------------------------------|
| `id`          | bigint    | not null, primary key         |
| `name`        | string    | not null                      |
| `owner_id`    | bigint    | not null, indexed, foreign key|
| `icon_url`    | string    |                               |
| `invite_code` | string    |                               |
| `created_at`  | datetime  | not null                      |
- `has_many :users, through: :user_servers`
- `owner_id` references `:users`
- `has_many :channels`
- `belongs_to :owner`
## channels
| column name | data type | constraints             |
|-------------|-----------|-------------------------|
| `id`        | bigint    | not null, primary key   |
| `server_id` | bigint    | not null, foreign key   |
| `name`      | string    | not null                |
| `category`  | bigint    | not null                |
| `type`      | string    | not null                |
| `topic`     | string    | not null                |
| `created_at`| datetime  | not null                |
- `belongs_to :server`
- `server_id` references `:servers`
- `has_many :messages`
## messages
| column name        | data type | constraints           |
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |
| `user_id`          | bigint    | not null, foreign key |
| `messageable_id`   | bigint    | not null              |
| `messageable_type` | text      | not null              |
| `content`          | text      | not null              |
| `created_at`       | datetime  | not null              |
- `belongs_to :user`
- `user_id` references `:users`
- `messages` is polymorphic for `:channels` and `:direct_messages`
- `belongs_to :channels`
- `belongs_to :direct_messages`
## direct_messages
| column name    | data type | constraints             |
|----------------|-----------|-------------------------|
| `id`           | bigint    | not null, primary key   |
| `friendship_id`| bigint    | not null, foreign key   |
| `created_at`   | datetime  | not null                |
- `belongs_to :friendship, class_name: :Friend`
- `friendship_id` references `:friends`
- `has_many :messages`

# Join Tables
## user_server
| column name | data type | constraints                   |
|-------------|-----------|-------------------------------|
| `id`        | bigint    | not null, primary key         |
| `user_id`   | bigint    | not null, indexed, foreign key|
| `server_id` | bigint    | not null, indexed, foreign key|
| `group_id`  | bigint    |                               |
| `created_at`| datetime  | not null                      |
- `belongs_to :user`
- `user_id` references `:users`
- `belongs_to :server`
- `server_id` references `:servers`
- index on `[:user_id, :group_id, :server_id], unique: true`
## friends
| column name    | data type | constraints                     |
|----------------|-----------|---------------------------------|
| `id`           | bigint    | not null, primary key           |
| `friender_id`  | bigint    | not null, indexed, foreign key  |
| `friendee_id`  | bigint    | not null, indexed, foreign key  |
| `status`       | bigint    | not null, indexed               |
| `created_at`   | datetime  | not null                        |
- index on `[:friender_id, :friendee_id], unique: true`
- `has_one :direct_message, class_name :direct_messages`
- `belongs_to :friender, class_name: :User`
- `:friender_id` references `:users`
- `belongs_to :friendee, class_name: :User`
- `:friendee_id` references `:users`