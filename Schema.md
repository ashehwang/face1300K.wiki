
## PostGres Database Schema
### `users`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `email` |  string   |   not null, unique |
| `first_name` |  string   |   not null |
| `last_name` |  string   |   not null |
| `birthday` |  date   |   not null |
| `gender` |  string   |   not null |
| `bio` |  text   |   (optional) |
| `home_town` |  string   |   (optional) |
| `current_city` |  string   |   (optional) |
| `password_digest` | string |    not null |
| `session_token` | string |    not null, unique, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* index on `email, session_token, unique: true`

### `comments`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null, indexed |
| `post_id` |  integer   |   not null, indexed |
| `body` |  string   |   not null |
| `parent_comment_id` |  integer   |  allow null; optional |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* `user_id` references to `user`
* `post_id` references to `post`
* index on `user_id, post_id`

### `posts`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `reference_id` |  integer   |   not null  |
| `body` |  text   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* `user_id` references to `user`
* `reference_id` will indicate if it's on news feed or on another user's profile page
* will be able to add picture
* index on `user_id`

### `friends`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `friend_id` |  integer   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* indexed, `[user_id, friend_id]` unique
* create two at a time

### `friendRequests`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `requestor_id` |  integer   |   not null  |
| `requestee_id` |  integer   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* indexed, `[requestor_id, requestee_id]` unique

### `likes`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `likable_id` |  integer   |   not null  |
| `likable_type` |  string   |   not null |
| `user_id` |  integer   |   not null, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* polymorphic as likable
* `likable_type` can reference to comments or posts
* index on `[likeable_id, likable_type, user_id] unique: true`

### `ActiveStorage Table`
* associate with posts