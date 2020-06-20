
## PostGres Database Schema
### `Users`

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

gender: inclusion (male, female, other)
birthday format: YYYY-MM-DD

### `Comments`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null, indexed |
| `post_id` |  integer   |   not null, indexed |
| `body` |  string   |   not null |
| `parent_comment_id` |  integer   |  allow null; optional |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* belongs_to :user (author)
* has_many :comments
* belongs_to :parent_comment
* `user_id` references to `user`

### `Posts`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `body` |  text   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* belongs_to :user (author)
* `user_id` references to `user`
* will be able to add picture

### `Friends`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `friend_id` |  integer   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* indexed, `[user_id, friend_id]` unique
* create two at a time

### `FriendRequests`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `requestor_id` |  integer   |   not null  |
| `requestee_id` |  integer   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* indexed, `[requestor_id, requestee_id]` unique

### `Likes`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `likable_id` |  integer   |   not null  |
| `likable_type` |  string   |   not null |
| `user_id` |  integer   |   not null, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* polymorphic as likable

### `ActiveStorage Table`
* associate with posts