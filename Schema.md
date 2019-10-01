<h1>Database Schema</h1>


## ```users```

| column name     | data type     | details                   |
| ----------------|:-------------:|--------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, unique, indexed |
| password_digest | string        | not null,                 |
| session_token   | string        | not null, unique, indexed |
| profile_picture | string        | not null,
| email           | string        | not null, unique, indexed |
| muted           | boolean       | not null,                 |

* index on ```username, unique: true```
* index on ```session_token, unique: true```
* index on ```email, unique: true```

## ```servers```

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null, unique, indexed      	|
| admin_id    	| integer   	| not null, foreign key, indexed 	|
| icon_url      | string        | not null,                             |
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|
* ```admin_id``` references ```users```
* index on ```admin_id```


## ```channels```
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null,                      	|
| topic       	| string    	| not null,                      	|
| pins        	| string    	| not null, array: true          	|
| server_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```server_id``` references ```servers```
* index on ```server_id```

## ```roles```
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null,                      	|
| permissions 	| integer   	| not null,                      	|
| color       	| string    	| not null,                      	|
| user_id       | integer       | not null, foreign key, indexed        |
| server_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```server_id``` references ```servers```
* ```user_id``` references ```users```
* index on ```server_id```
* index on ```user_id```



## ```direct messages```

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| body        	| string    	| not null,                      	|
| author_id   	| integer   	| not null, foreign key, indexed 	|
| server_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```author_id``` references ```users```
* ```server_id``` references ```servers```
* index on ```author_id```
* index on ```server_id```