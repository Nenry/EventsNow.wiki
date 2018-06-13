
## `users`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| `id`        | integer       | not null, primary key |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null |
| `last_name`      | string        | not null |
| `password_digest` | string        | not null |
| `session_token`   | string        | not null, indexed, unique |
| `host_event_ids`  | integer        |  |
| `attend_event_ids` | integer      |  |
| `bookmark_ids`     | integer      |  |
| `img_url` | string        | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `events`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| `id`              | integer       | not null, primary key |
| `title`           | string        | not null, indexed, unique |
| `body`            | text          | not null |
| `date`            | string        | not null |
| `time`            | string        | not null |
| `address`        | string        | not null |
| `city`            | string        | not null, indexed |
| `state`            | string        | not null, indexed |
| `host_id`         | integer       | indexed, foreign key |
| `category_id`     | integer       | indexed, foreign key |
| `tickets_total`   | integer       | indexed, not null |
| `img_url`         | string        | not null |
| `price`           | integer       | not null|

* index on `title, unique: true `
* `host_id` belongs to a user
* index on city for quick searching
* `category_id` belongs to a category



## `tickets`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| `id`              | integer       | not null, primary key |
| `event_id`        | integer       | not null, indexed, foreign_key |
| `buyer_id`        | integer       | not null, indexed, foreign_key |

* indexed on `event_id` and is a foreign key an event
* indexed on `buyer_id` and is a foreign key for a user

## `categories`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| `id`              | integer       | not null, primary key |
| `title`           | string        | not null, indexed, unique |
| event_id .       | integer  | not null, index |
* indexed on `title, unique: true`
* Belongs to an event

## `bookmarks`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| `id`              | integer       | not null, primary key |
| `event_id`        | integer       | not null, indexed, foreign key |
| `user_id`         | integer       | not null, indexed, foreign key |

* indexed `event_id`, foreign key for an event
* indexed `user_id`, foreign key for a user
