# users table

|   column name   	| data type 	|          details          	|
|:---------------:	|:---------:	|:-------------------------:	|
| id              	| integer   	| not null, primary key     	|
| name            	|           	| not null                  	|
| email           	|           	| not null, indexed, unique 	|
| password_digest 	|           	| not null                  	|
| created_at      	|           	| not null                  	|
| updated_at      	|           	| not null                  	|
| session_token   	|           	| not null, indexed, unique 	|
| location_id     	|           	| not null                  	|
| biography       	|           	|                           	|