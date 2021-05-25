### `Users`

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| first_name    | string        | not null, indexed, unique |
| last_name     | string        | not null, indexed, unique |
| email         | string        | nut null, indexed, unique |
|password_digest| string        | not null
| session_token | string        | nut null, indexed, unique  |
* index on `[:username, :email, :session_token], unique: true`

### `Listings`

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| address       | string        | not null                |
| city          | string        | not null 
| price         | integer       | not null              |
| description   | text          | not null              |
|status         | string        | not null, in: [:for sale, :pending, :sold] |
|user_id        | integer       | not null, indexed, foreign key|
* `user_id` references `users` 


### `Saves`
| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
|user_id        | integer       | not null, indexed, foreign key|
| listing_id    | integer       | not null, indexed, foreign key|
* `user_id` references `users`
* `listing_id` references `listings`
* index on `[:user_id, :listing_id], unique: true`