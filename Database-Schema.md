
## users
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null |
| session_token   | string        | not null, indexed, unique |

## events
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| title           | string        | not null, indexed    |
| body            | text          | not null |
| date            | string        | not null |
| time            | string        | not null |
| location        | string        | not null |
| city            | string        | not null, indexed |
| author_id       | integer       | indexed, foreign key |
| category_id     | integer       | indexed, foreign keT |

## tickets
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| event_id        | integer       | not null, indexed, foreign_key |
| seller_id       | integer       | not null, indexed, foreign_key |
| buyer_id        | integer       | not null, indexed, foreign_key |
| order_id        | integer       | not null, indexed, foreign_keC |

## categories
| Column Name     |  Data Type    |  Details   |
| -------------   | ------------- | ---------- |
| id              | integer       | not null, primary key |
| title           | string        | not null, indexed |