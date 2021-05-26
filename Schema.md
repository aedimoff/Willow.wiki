### `Users`

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| email         | string        | nut null, indexed, unique |
|password_digest| string        | not null
| session_token | string        | nut null, indexed, unique  |
* index on `[:username, :email, :session_token], unique: true`

### `Listings`

| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| address       | string        | not null              |
| zip code      | string        | not null, indexed     |
| city          | string        | not null 
| price         | integer       | not null              |
| description   | text          | not null              |
| status         | string        | not null, in: [:for sale, :pending, :sold] |
| seller_id        | integer       | not null, indexed, foreign key|
* `seller_id` references `users` 


### `Saves`
| Column Name   | Data Type     | Details               |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
|saver_id        | integer       | not null, indexed, foreign key|
| listing_id    | integer       | not null, indexed, foreign key|
* `saver_id` references `users`
* `listing_id` references `listings`
* index on `[:user_id, :listing_id], unique: true`