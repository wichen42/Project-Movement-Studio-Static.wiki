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
| created_at      | Datetime  | not null              |
| updated_at      | Datetime  | not null              |

* index on username, unique: true
* index on session_token, unique: true
* has_many credits (sessions)
* has_many personal_training
* has_many group_training
* has_many newsletter

<br>

## newsletter
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | not null, primary key |
| user_id     | Integer   | not null              |
| newsletter  | Boolean   | false                 |
| created_at  | Datetime  | not null              |
| updated_at  | Datetime  | not null              |

* belongs_to user

<br>

## personal_training
| Column Name     | Data Type | Details                |
|------------------|-----------|-----------------------|
| id               | Integer   | not null, primary key |
| user_id          | Integer   | not null              |
| reservation_date | Datetime  | not null              |
| created_at       | Datetime  | not null              |
| updated_at       | Datetime  | not null              |

* belongs_to user 

<br>

## group_training
| Column Name     | Data Type | Details                |
|------------------|-----------|-----------------------|
| id               | Integer   | not null, primary key |
| user_id          | Integer   | not null              |
| reservation_date | Datetime  | not null              |
| size             | Integer   | not null, default: 0  |
| created_at       | Datetime  | not null              |
| updated_at       | Datetime  | not null              |

<br>

* belongs_to user


## credits
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | Integer   | not null, primary key |
| user_id         | Integer   | not null              |
| personal_credit | Integer   | not null              |
| group_credit    | Integer   | not null              |
| created_at      | Datetime  | not null              |
| updated_at      | Datetime  | not null              |

* belongs_to user

<br>



