
## `users`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null |
| session_token   | string        | not null, indexed, unique |

## `events`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| title           | string        | not null, indexed, unique    |
| body            | text          | not null |
| date            | string        | not null |
| time            | string        | not null |
| location        | string        | not null |
| city            | string        | not null, indexed |
| host_id         | integer       | indexed, foreign key |
| category_id     | integer       | indexed, foreign key |
| tickets_total   | integer       | indexed, not null |
| img_url         | string        | not null |
| price           | integer       | not null|

## `tickets`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| event_id        | integer       | not null, indexed, foreign_key |
| type            | string        | not null
| buyer_id        | integer       | not null, indexed, foreign_key |

## `categories`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| title           | string        | not null, indexed, unique |

## `bookmarks`
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| event_id        | integer       | not null, foreign key |
| user_id         | integer       | not null, foreign key |
