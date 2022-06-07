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
  "status": "success DEPRECIATED",
  "statusCode": 0,
  "data": { "songs" : [ "SONG_OBJECT" ]  }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|


## /[id]
### GET

Get the info for the song with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0,
  "data": { "song": "SONG_OBJECT" }
}
```
Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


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
  "status": "success DEPRECIATED",
  "statusCode": "Status Code"
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


# /image

## /
### GET

Get the list of all images info

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0,
  "data": { "images" : [ "IMAGE_OBJECT" ]  }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|


## /[id]
### GET

Get the info for the image with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "image": "IMAGE_OBJECT" }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


## /[id]/file
### GET

Get the file for the image with a specified id

## /[id]/file/[size]
### GET

Get the file for the image with a specified id and with a specified size

|Size|Max image size|
|-|-|
|veryLarge|2560|
|large|1080|
|medium|540|
|small|220|
|tiny|110|

# /artist

## /
### GET

Get the list of all artists info

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "artists" : [ "ARTIST_OBJECT" ]  }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|


## /[id]
### GET

Get the info for the artist with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0,
  "data": { "artist": "ARTIST_OBJECT" }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


## /[id]/songs
### GET

Get the list of all songs info for the artist with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0,
  "data": { "songs": [ "SONG_OBJECT" ] }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


## /[id]/albums
### GET

Get the list of all albums info for the artist with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "albums": [ "ALBUM_OBJECT" ] }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


# /album

## /
### GET

Get the list of all albums info

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "albums" : [ "ALBUM_OBJECT" ]  }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


## /[id]
### GET

Get the info for the album with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "album": "ALBUM_OBJECT" }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|


## /[id]/songs
### GET

Get the list of all songs info for the album with a specified id

Return:
```json
{
  "status": "success DEPRECIATED",
  "statusCode": 0
  "data": { "songs": [ "SONG_OBJECT" ] }
}
```

Error:
```json
{
  "status": "fail DEPRECIATED",
  "statusCode": "Status Code",
  "errorMessage": "Error Message"
}
```
|Status Code|Error|
|-|-|
|1|Server error|
|2|Invalid request|