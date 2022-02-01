The API is accessible via /api/.
[arg] are arguments that must be replaced in the url.

# /user

## /signin 
### POST

Use to log in
|Post body arg|Description|
|-|-|
|username|The username of the user|
|password|The password of the user|

Return:
```json
{
  "status": "success/fail"
  "data": { "user": "USER_OBJECT" }
}
```

## /signup 
### POST

Use to create a new account
|Post body arg|Description|
|-|-|
|username|The username of the user|
|password|The password of the user|

Return:
```json
{
  "status": "success/fail"
  "data": { "user": "USER_OBJECT" }
}
```

# /song

## /
### GET

Get the list of all songs info

Return:
```json
{
  "status": "success/fail"
  "data": { "songs" : [ "SONG_OBJECT" ]  }
}
```

## /[id]
### GET

Get the info for the song with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "song": "SONG_OBJECT" }
}
```

## /[id]/stream
### GET

Get the stream for the song with a specified id

## /[id]/like
### PATCH

Update the like field of a song with a specified id

|Patch body arg|Description|
|-|-|
|like|-1 for dislike 0 for nothing 1 for like|

Return:
```json
{
  "status": "success/fail"
}
```

# /image

## /
### GET

Get the list of all images info

Return:
```json
{
  "status": "success/fail"
  "data": { "images" : [ "IMAGE_OBJECT" ]  }
}
```

## /[id]
### GET

Get the info for the image with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "image": "IMAGE_OBJECT" }
}
```

## /[id]/file
### GET

Get the file for the image with a specified id

# /artist

## /
### GET

Get the list of all artists info

Return:
```json
{
  "status": "success/fail"
  "data": { "artists" : [ "ARTIST_OBJECT" ]  }
}
```

## /[id]
### GET

Get the info for the artist with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "artist": "ARTIST_OBJECT" }
}
```

## /[id]/songs
### GET

Get the list of all songs info for the artist with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "songs": [ "SONG_OBJECT" ] }
}
```

## /[id]/albums
### GET

Get the list of all albums info for the artist with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "albums": [ "ALBUM_OBJECT" ] }
}
```

# /album

## /
### GET

Get the list of all albums info

Return:
```json
{
  "status": "success/fail"
  "data": { "albums" : [ "ALBUM_OBJECT" ]  }
}
```

## /[id]
### GET

Get the info for the album with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "album": "ALBUM_OBJECT" }
}
```

## /[id]/songs
### GET

Get the list of all songs info for the album with a specified id

Return:
```json
{
  "status": "success/fail"
  "data": { "songs": [ "SONG_OBJECT" ] }
}
```