## DB Schema
### Users
| Col Name      | data type | details |
| ------------- |:--------:| :----------|
| id | int | not null, primary key |
| username      | string   | not null, indexed, unique | 
| password_digest |string  | not null |
| session_token | string   | not null, indexed, unique |
| img_url       | string   | not null, defaults to placeholder|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `:username, :session_token, unique: true`

### Photos
| Col Name   | data type   | details |
| ---------- |:-------:|:----------|
| id | int | not null, primary key |
| user_id    | int     | not null, indexed, foreign key | 
| img_url    | string  | not null   | 
| title      | string  | not null   |
| subtitle   | string  |     | 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `:user_id`

### Follows
| Col Name   | data type   | details |
| ---------- |:-------:|:----------|
| id | int | not null, primary key |
| followed_user_id | int | not null, indexed, foreign key |
| follower_id | int | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* both foreign keys reference users
* index on `[:followed_user_id, :follower_id], unique: true`
