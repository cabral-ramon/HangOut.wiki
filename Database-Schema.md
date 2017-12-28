# users
***
| Column Name     | data type     | details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, unique          |
| location        | string        | not null                  |
| password_digest | string        | not null                  |
| session_token   | string        | not null, unique          |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# groups
***
| Column Name     | data type     | details                   |
| --------------- | ------------- | ------------------------- |
| id              | integer       | not null, primary key     |
| groupname       | string        | not null                  |
| location        | string        | not null                  |
| description     | string        | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

# group memberships
***
| Column Name     | data type     | details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| group_id        | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

# events
***
| Column Name     | data type     | details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| eventname       | string        | not null                       |
| location        | string        | not null                       |
| description     | string        | not null                       |
| eventdate       | date          | not null                       |
| group_id        | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

#event RSVP
***
| Column Name     | data type     | details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| event_id        | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

