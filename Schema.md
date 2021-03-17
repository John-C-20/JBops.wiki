## users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## songs 

|column name|data type|details| 
|-----------|---------|-------| 
|id|integer|not null, primary key| 
|song_title|string|not null, indexed| 
|album_id|integer|not null, indexed, foreign key|  
|created_at|datetime|not null|
|updated_at|datetime|not null|

## albums

|column name|data type|details| 
|-----------|---------|-------| 
|id|integer|not null, primary key| 
|album_title|string|not null, indexed| 
|artist_id|integer|not null, indexed, foreign key| 
|album_year|integer|not null| 
|created_at|datetime|not null|
|updated_at|datetime|not null|

## artists

|column name|data type|details| 
|-----------|---------|-------| 
|id|integer|not null, primary key| 
|name|string|not null, indexed|  
|bio|text|not null| 
|created_at|datetime|not null|
|updated_at|datetime|not null|

## playlists 

|column name|data type|details| 
|-----------|---------|-------| 
|id|integer|not null, primary key| 
|playlist_name|string|not null, indexed| 
|user_id|integer|not null, indexed, foreign key| 
|created_at|datetime|not null|
|updated_at|datetime|not null|

## playlistings

|column name|data type|details| 
|-----------|---------|-------| 
|id|integer|not null, primary key| 
|playlist_id|string|not null, indexed| 
|song_id|integer|not null, indexed, foreign key| 
|created_at|datetime|not null|
|updated_at|datetime|not null|


