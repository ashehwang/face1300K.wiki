
## PostGres Database Schema
### `Users`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `email` |  string   |   not null, unique |
| `first_name` |  string   |   not null |
| `last_name` |  string   |   not null |
| `password_digest` | string |    not null |
| `session_token` | string |    not null, unique, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |

### `Comments`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null, unique |
| `body` |  string   |   not null |
| `parent_comment_id` |  integer   |   optional |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* belongs_to :user (author)
* has_many :comments
* belongs_to :parent_comment
* `user_id` references to `user`

### `Postings`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `body` |  string   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* belongs_to :user (author)
* `user_id` references to `user`

### `Friends`

| column name |  data type  | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `user_id` |  integer   |   not null  |
| `friend_id` |  integer   |   not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime|    not null |
* indexed, `[user_id, friend_id]` unique
