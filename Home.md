# Database Schema
## Users
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary key   |
| username       | string        | null false, indexed, unique        |
| email          | string        | null false, indexed, unique        |
| user_pic_url   | string        | allow null                         |
| current_State  | string        | null false, indexed                |
| passwor_digest | string        | null false                         |
| session_token  | string        | null false, indexed, unique        |
| created_at     | date time     | null false                         |
| updated_at     | date time     | null false                         |
***
## States
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary_key   |
| name           | string        | null false, indexed, unique        |
| created_at     | date time     | null false                         |
| updated_at     | date time     | null false                         |

***
## Cities
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary key   |
| name           | string        | null false, indexed, unique(within the scope of the state)|
| state_id       | string        | null false, indexed, unique        |
| local_event_id | integer       | null false, indexed, foreign key   |
| created_at     | date time     | null false                         |
| updated_at     | date time     | null false                         |

***
## Events
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary key   |
| name           | string        | null false, indexed, unique        |
| description    | string        | null false                         |
| creator_id     | integer       | null false, foreign_key            |
| hosted_city_id | integer       | null false, foreign_key            |
| (bonus) location | nav points  | allow null                         |
| created_at     | date time     | null false                         |
| updated_at     | date time     | null false                         |
