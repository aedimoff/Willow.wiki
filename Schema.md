### `users`

|`column_name`  |  `data_type`   |  `details`         |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
| email         | string        | nut null, indexed, unique |
|password_digest| string        | not null
| session_token | string        | nut null, indexed, unique  |
* index on `[:email, :session_token], unique: true`

### `listings`

| `column_name` | `data_type`   | `details`             |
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


### `saves`
| `column_name` | `data_type`   | `details`             |
| ------------- | ------------- | --------------------- |
| id            | integer       | not null, primary key |
|saver_id        | integer       | not null, indexed, foreign key|
| listing_id    | integer       | not null, indexed, foreign key|
* `saver_id` references `users`
* `listing_id` references `listings`
* index on `[:user_id, :listing_id], unique: true`