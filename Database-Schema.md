# Database Schema
## Users
| Column Name     | Data Type     | Details |
| -------------   |:-------------:| ----------------------------------:|
| id              | integer       | null false, indexed, primary key   |
| username        | string        | null false, indexed, unique        |
| email           | string        | null false, indexed, unique        |
| city_id         | string        | null false, foreign_key, indexed   |
| password_digest | string        | null false                         |
| session_token   | string        | null false, indexed, unique        |
| created_at      | date time     | null false                         |
| updated_at      | date time     | null false                         |
***
## City
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary_key   |
| state          | string        | null false                         |
| name           | string        | null false                         |
***
## Events
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary key   |
| game           | string        | null false, indexed, unique        |
| description    | string        | null false                         |
| creator_id     | integer       | null false, foreign_key            |
| location_id    | integer       | null false, foreign_key            |
| openings       | integer       | null false                         |
| created_at     | date time     | null false                         |
| updated_at     | date time     | null false                         |
***
## Joins
| Column Name    | Data Type     | Details |
| -------------  |:-------------:| ----------------------------------:|
| id             | integer       | null false, indexed, primary key   |
| user_id        | integer       | null false, indexed, (unique in regards to each other) |
| event_id       | integer       | null false, indexed  (unique in regards to each other) |