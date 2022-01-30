The API is accessible via /api/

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