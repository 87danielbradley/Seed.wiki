This is a overview of my Postgres Database Schema

# `users`

|   **column name**  	| **data type** 	|          **details**          	|
|:---------------	|:---------	|:-------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `name`            	| string    	| not null                  	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `location_id`     	| integer   	| not null                  	|
| `biography`       	| string    	|                           	|

  + index on `email`, unique: true
  + index on `session_token`, unique: true

# `projects`

|   **column name**  	| **data type** 	|          **details**          	|
|:-----------	|:---------	|:------------------------------	|
| `id`          	| integer   	| not null, primary key          	|
| `author_id`   	| integer   	| not null, indexed, foreign key 	|
| `title`       	| string    	| not null, indexed, unique      	|
| `description` 	| text    	| not null                       	|
| `body`        	| text    	| not null                       	|
| `category_id` 	| integer   	| not null                       	|
| `location_id` 	| integer   	| not null                       	|
| `start_date`  	| datetime  	| not null, indexed, unique      	|
| `end_date`    	| datetime  	| not null                       	|
| `goal`        	| integer   	| not null                       	|
| `created_at`  	| datetime  	| not null                       	|
| `updated_at`  	| datetime  	| not null                       	|
| `risks`  	| text  	| not null                       	|


  + index on `author_id`
  + index on `title`, unique: true
  + `author_id` references users
  + `location_id` references `location`
  + `category_id` references `categories`

# `locations`

|   **column name**  	| **data type** 	|          **details**          	|
|:-------------|:-----------|:------------------------|
| `id`          | integer   | not null,  primary key |
| `name`        | string    | not null, indexed      |

  + index on `name`

# `categories`

|   **column name**  	| **data type** 	|          **details**          	|
|-------------|-----------|---------------------------|
| `id`          | integer   | not null,  primary key    |
| `name`        | string    | not null, indexed, unique |

  + index on `name`, unique: true

# `rewards`

|   **column name**  	| **data type** 	|          **details**          	|
|:---------------|:-----------|:--------------------------------|
| `id`            | integer   | not null,  primary key         |
| `pledge_amount` | integer   | not null                       |
| `title`         | string    | not null                       |
| `description`   | string    | not null                       |
| `delivery_date` | datetime  | not null                       |
| `limit`         | integer   | not null                       |
| `project_id`    | integer   | not null, indexed, foreign key |
| `shipping_type` | string    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

  + index on `project_id`
  + `project_id` references `projects`

# `pledges`

|   **column name**  	| **data type** 	|          **details**          	|
|----------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `pledge_id`      | integer   | not null, foreign key |
| `pledged_amount` | float     | not null              |
| `reward_id`      | integer   | not null, foreign key |

  + `pledge_id` references `users`
  + `reward_id` references `rewards`

# faq

| **column name** 	| **data type** 	| **details**               	|
|-------------	|-----------	|-----------------------	|
| `id`          	| integer   	| not null, primary key 	|
| `project_id`  	| integer   	| not null, foreign key 	|
| `question`    	| text      	| not null              	|
| `answer`      	| text      	| not null              	|
| `created_at`  	| datetime  	| not null              	|
| `updated_at`  	| datetime  	| not null              	|
  + `project_id` references `project`

