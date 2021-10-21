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