<h1>Database Schema</h1>


## ```users```

| column name     | data type     | details                   |
| ----------------|:-------------:|--------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, unique, indexed |
| password_digest | string        | not null,                 |
| session_token   | string        | not null, unique, indexed |
| email           | string        | not null, unique, indexed |
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* index on ```username, unique: true```
* index on ```session_token, unique: true```
* index on ```email, unique: true```

## ```servers```

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null, unique, indexed      	|
| admin_id    	| integer   	| not null, foreign key, indexed 	|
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
| server_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```server_id``` references ```servers```
* index on ```server_id```

## ```userRoles```
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| user_id      	| integer 	| not null, foreign key, indexed        |
| role_id   	| integer   	| not null, foreign key, indexed 	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```user_id``` references ```users```
* ```role_id``` references ```roles```
* index on ```user_id```
* index on ```role_id```

## ```memberships```
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| user_id      	| integer 	| not null, foreign key, indexed        |
| membership_type      	| string 	| not null, foreign key, indexed, polymorphic: true        |
| membership_id | integer   	| not null, foreign key, indexed, polymorphic: true	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```memberships``` is a polymorphic relationship allowing ```users``` to join both ```servers``` and ```channels```
* index on ```user_id```
* index on ```membership_id```

## ```roleChannels```
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| role_id      	| integer 	| not null, foreign key, indexed        |
| channel_id    | integer   	| not null, foreign key, indexed	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```role_id``` references ```roles```
* ```channel_id``` references ```channels```
* index on ```role_id```
* index on ```channel_id```

## ```messages```

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| body        	| string    	| not null,                      	|
| author_id   	| integer   	| not null, foreign key, indexed 	|
| channel_id   	| integer   	| not null, foreign key, indexed 	|
| pinned  	| boolean  	| not null,                      	|
| created_at  	| datetime  	| not null,                      	|
| updated_at  	| datetime  	| not null,                      	|

* ```author_id``` references ```users```
* ```channel_id``` references ```channels```
* index on ```author_id```
* index on ```channel_id```