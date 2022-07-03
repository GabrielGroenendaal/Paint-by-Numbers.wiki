# Tables
### `users`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `username`   | string        | index, not null, unique |
| `profilePic`   | string        |  not null, default: 'basic_profile.png' |
| `password_digest`   | string        | not null |
| `session_token`   | string        | unique, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* password cannot be the same as your username 
* index on `username`, `session_token`
* `has_many`: 
  * `authored_puzzles`
  * `saved_puzzles`


***

### `puzzles`
`puzzles` are the main object and model we'll be interacting with, and it's possible we may want to decompose it into sub databases if necessary. 
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `title`      | string       | index, not null |
| `creator_id`      | integer       | foreign key, index, not null |
| `original_img_url`      | string       | index, not null |
| `tile_data`      | text | index, not null |
| `size` | string | not null, included in: ['5x5', '10x5', '10x10', '15x10', '15x15', '20x15', '20x20', '25x20', '25x25', '30x25', '30x30'] |
| `difficulty` | string | not null, included in: ['easy', 'moderate', 'difficult', 'insane'] |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* Data
   * `original_img_url` contains a string path to a cloud stored image
   * `tile_data` contains a string that can be parsed to produce a 2D array of the grid, with information on the color and status of each Tile
   * `size` is a string that determines the dimensions of the puzzle
* index on `creator_id`, `title`
* `creator_id` references `users`
* `belongs_to`:
  * `creator`
* `has_many`:
  * `libraries_saved_to`


***

### `user_libraries` 
`user_libraries` are a collection of puzzles that a user has saved to their account to complete later, or to save their progress on that specific puzzle.
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `owner_id`      | integer       | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `owner_id`, `owner_id` references `users`
* `belongs_to`
  * `owner`
* `has_many`
  * `saved_puzzles`

***

### `site_libraries`
These are collections of puzzles maintained by the site that are hidden from the user. Libraries can be extremely broad or they can be specific to a certain genre or theme of puzzle, and users will be able to randomly select a puzzle from a specific library on the Home Page. They will also be able to submit one of the puzzles they create to be added to a public library, pending approval from a site admin. 

| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `name`   | string        | index, min: 3 |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `name`
* `owner_id` references `users`
* `has_many`: 
  * `puzzles`


***


***
# Join Tables
### `progress_on_puzzles`
`progress_on_puzzles` is a piece of data held separately from the puzzle itself that contains data on the current progress of the player on a specific puzzle. It holds references to the user, the puzzle, and then a bunch of data that can be parsed in order to recreate a user's progress between sessions.

| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `puzzle_id`      | integer       | foreign key, index, not null |
| `board_state`   | string        | not null |
| `mistakes`   | integer | |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
* index on `puzzle_id`
* `belongs_to`:
  * `puzzle`
  * `user`

***

### `saved_puzzles`
| Column Name      | Data Type | Details |
| ----------- | ----------- | ----------- |
| `id`      | integer       | primary key, not null |
| `puzzle_id`      | integer       | foreign key, index, not null |
| `library_id`      | integer       | foreign key, index, not null |
| `progress_id`      | integer | foreign key, index, not null |
| `created_at`   | datetime        | not null |
| `updated_at`   | datetime        | not null |
*  index on `user_id`, `library_id`, `progress_id`

***

