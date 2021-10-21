# users table

|   column name   	| data type 	|          details          	|
|:---------------	|:---------	|:-------------------------	|
| id              	| integer   	| not null, primary key     	|
| name            	| string    	| not null                  	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| location_id     	| integer   	| not null                  	|
| biography       	| string    	|                           	|

# projects table

| column name 	| data type 	|             details            	|
|:-----------	|:---------	|:------------------------------	|
| id          	| integer   	| not null, primary key          	|
| author_id   	| integer   	| not null, indexed, foreign key 	|
| title       	| string    	| not null, indexed, unique      	|
| description 	| string    	| not null                       	|
| body        	| string    	| not null                       	|
| category_id 	| integer   	| not null                       	|
| location_id 	| integer   	| not null                       	|
| start_date  	| datetime  	| not null, indexed, unique      	|
| end_date    	| datetime  	| not null                       	|
| goal        	| integer   	| not null                       	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|


# Location

| column name | data type | details                |
|:-------------|:-----------|:------------------------|
| id          | integer   | not null,  primary key |
| name        | string    | not null, indexed      |
| created_at  | datetime  | not null               |
| updated_at  | datetime  | not null               |

# Categories

