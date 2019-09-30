<h1>Database Schema</h1>


## ```users```

| column name     | data type     | details                   |
| ----------------|:-------------:|--------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, unique, indexed |
| password_digest | string        | not null,                 |
| session_token   | string        | not null, unique, indexed |
| email           | string        | not null, unique, indexed |
| muted           | boolean       | not null,                 |

## ```servers```

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null, unique, indexed      	|
| admin_id    	| integer   	| not null, foreign key, indexed 	|
| icon_url      | string        | not null,                             |
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|


