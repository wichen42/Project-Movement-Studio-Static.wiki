## users
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | Integer   | not null, primary key |
| username        | String    | not null, primary key |
| password_digest | String    | not null, primary key |
| session_token   | String    | not null              |
| first_name      | String    | not null              |
| last_name       | String    | not null              |
| email_address   | String    | not null, unique      |
| phone_number    | String    | not null              |

* index on username, unique: true
* index on session_token, unique: true
* has many credits (sessions)
* has many reservations
* has many subscriptions (newsletter)