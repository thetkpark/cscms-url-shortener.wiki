# API Documentation
> To use the API to create a shorten URL or retrieve the original URL from the shorten one.
## Create new shorten URL
Route: `/api/newUrl`

Method: `POST`

Request ContentType: `application/json`

Request Body: 
```json
{ 
   "url": <String>
}
```

Respond Status: 200

Respond Body: 
```json
{ 
   "shortUrl": <6 letter of shorten url>
}
```