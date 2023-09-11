## AUTHENTICATION


### GET THE CURRENT USER
* Method: "GET"
* URL: "api/users"

### LOGIN A USER
* Method: "POST"
* URL: "api/session"

### SIGNUP A USER
* Method: "POST"
* URL: "api/session"

### LOG OUT A USER
* Method: ”DELETE”
* URL: “api/session”

## Journals

### GET ALL JOURNALS OF A USER

Returns all journals of session user

* Method: “GET”
* URL: “api/journals/session”

### GET DETAILS OF A JOURNAL SPECIFIED BY ITS ID

Returns the details of a journal by its ID

* Method: “GET”
* URL: “api/journals/<int:id>”

### CREATE A JOURNAL

Creates and returns a new journal

* Method: “POST”
* URL: “api/journals”

### EDIT A JOURNAL

Updates and returns an existing journal

* Method: “PUT”
* URL: “api/journals/<int:id>”

### DELETE A JOURNAL

Deletes an existing journal

* Method: “DELETE”
* URL: “api/journals/<int:id>”

## PLAYLISTS

### GET ALL PLAYLISTS OF A USER

Returns all playlists of session user

* Method: “GET”
* URL: “api/playlists/session”

### GET A PLAYLIST DETAILS BY ITS ID

Returns the details of a playlist by its ID

* Method: “GET”
* URL: “api/playlists/<int:id>”

### CREATE A PLAYLIST

Creates and returns a new playlist

* Method: “POST”
* URL: “api/playlists”

### EDIT A PLAYLIST

Updates and returns an existing playlist

* Method: “PUT”
* URL: “api/playlists/<int:id>”

### DELETE A PLAYLIST

Deletes an existing playlist

* Method: “DELETE”
* URL: “api/playlist/<int:id>”

## FILTERS

### CREATE A FILTER

 Create and returns a new filter.

* Method: “POST”
* URL: “api/filters”
