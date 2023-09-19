## users
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | Integer   | not null, primary key |
| username        | String    | not null              | 
| password_digest | String    | not null              |
| session_token   | String    | not null              |
| first_name      | String    | not null              |
| last_name       | String    | not null              |
| email_address   | String    | not null, unique      |
| phone_number    | String    | not null              |
| created_at      | Datetime  | not null              |
| updated_at      | Datetime  | not null              |

* index on username, unique: true -- going to leave this as optional for now, not sure people will need to have usernames for something like this can always add in later 
* index on session_token, unique: true
* has_many credits
* has_many personal_training 
* has_many group_training_reservations
* has_many group_trainings, through: group_training_reservations
* has_many newsletters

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
| Column Name      | Data Type | Details               |
|------------------|-----------|-----------------------|
| id               | Integer   | not null, primary key |
| user_id          | Integer   | not null              |
| reservation_date | Datetime  | not null              |
| created_at       | Datetime  | not null              |
| updated_at       | Datetime  | not null              |

* belongs_to user 

<br>

## group_training
| Column Name      | Data Type | Details               |
|------------------|-----------|-----------------------|
| id               | Integer   | not null, primary key |
| reservation_date | Datetime  | not null              |
| size             | Integer   | not null, default: 0  |
| created_at       | Datetime  | not null              |
| updated_at       | Datetime  | not null              |

* has_many group_training_reservations
* has_many users, through: group_training_reservations

<br>

## group_training_reservations (Join Table)
| Column Name       | Data Type | Details               |
|-------------------|-----------|-----------------------|
| id                | Integer   | not null, primary key |
| user_id           | Integer   | not null, foreign key |
| group_training_id | Integer   | not null, foreign key |
| created_at        | Datetime  | not null              |
| updated_at        | Datetime  | not null              |

* belongs_to user
* belongs_to group_training

<br>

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

### Descriptions

**users:** This table contains the details of every registered user in the system. It includes both personal and authentication-related information. Each user can have many reservations, both for personal and group training, and may have opted to receive newsletters.

<br>

**newsletter:** Represents user subscriptions to a newsletter. It indicates whether a user has chosen to receive newsletters and keeps a log of such preferences over time.

<br>

**personal_training:** Manages individual training session reservations for users. Each record signifies a scheduled one-on-one training session between a user and a trainer.

<br>

**group_training:** Represents a group training session that can be attended by multiple users. The 'size' indicates how many users can join a particular session, and the reservation date denotes when the session will take place. Users can sign up for these sessions, and the relationship is maintained through the group_training_reservations table.

<br>

**group_training_reservations (Join Table):** A join table that connects users with group training sessions. It facilitates the many-to-many relationship between users and group training sessions, allowing multiple users to sign up for a single group training session and a user to sign up for multiple group training sessions.

<br>

**credits:** Keeps track of the training credits of users. Each user can have a certain number of credits for personal training sessions and group training sessions. As users book sessions, these credits are consumed.

<br>
