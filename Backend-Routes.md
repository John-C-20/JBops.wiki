# StaticPages

* GET / StaticPagesController#root


# Api Routes 

## users
* GET /api/users all users
* GET /api/users/:id show a user
* POST /api/users create a user
* DELETE /api/users/:id delete a user

## session
* POST /api/session log in
* DELETE /api/session log out


## search
* GET /api/search search route


## albums
* GET /api/albums/:id album show page

## artists
* GET /api/artists/:id artist show page

## liked songs
* PATCH /api/likedsongs/:id add/remove songs from liked songs

## playlists
* GET /api/playlists display all playlists
* GET /api/playlists/:id playlist show page
* POST /api/playlists/ create a playlist
* PATCH /api/playlists/:id edit a playlist
* DELETE /api/playlists/:id delete playlist

## playlistings 
* DELETE /api/playlistings delete song from playlist 