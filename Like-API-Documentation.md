API used to manage the likes on posts and comments. It offers endpoints to get all the public things an author has liked and to get the likes on a post or comments.

## Get all the public things the user has liked  
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/liked/`

Retrieve all the public things the user has liked 

### Sample Request
```
http --auth socialdistribution_t14:c404t14 "https://linkedspace-staging.herokuapp.com/api/author/f1cd3b694712417995202adc4f802994/liked/"
```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/liked/` endpoint:

```
{
    "items": [
        {
            "@context": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/cfecd0a4ded64126874e2398fea0a4b9/comments/833cdde10da54089b16147f8ce911689",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/cfecd0a4ded64126874e2398fea0a4b9/comments/833cdde10da54089b16147f8ce911689",
            "summary": "Manu liked Manu's comment",
            "type": "like"
        },
        {
            "@context": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
            "summary": "Manu liked mehr's post",
            "type": "like"
        },
        {
            "@context": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/cfecd0a4ded64126874e2398fea0a4b9/",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/cfecd0a4ded64126874e2398fea0a4b9/",
            "summary": "Manu liked Manu's post",
            "type": "like"
        },
        {
            "@context": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/058f63c7258c4f878eae17ea3508715e/",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994/posts/058f63c7258c4f878eae17ea3508715e/",
            "summary": "Manu liked Manu's post",
            "type": "like"
        },
        {
            "@context": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/",
            "summary": "Manu liked poulomi-g's post",
            "type": "like"
        }
    ],
    "type": "liked"
}
```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Get likes from other users on user's post
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/posts/{POST_ID}/likes/`

Retrieve likes from other users on author's post

### Sample Request
```
http --auth socialdistribution_t14:c404t14 "https://linkedspace-staging.herokuapp.com/api/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/likes/"
```


### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/likes/` endpoint:

```
HTTP/1.1 200 OK
Allow: GET, OPTIONS
Connection: keep-alive
Content-Length: 667
Content-Type: application/json
Date: Thu, 02 Dec 2021 00:00:10 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "items": [
        {
            "@context": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/",
            "author": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/",
            "summary": "Manu liked poulomi-g's post",
            "type": "like"
        }
    ],
    "type": "likes"
}
```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Get likes on user's comment 
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}/likes/`

Retrieve likes from other users on author's comment

### Sample Request
```
http "https://linkedspace-staging.herokuapp.com/api/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/comments/052add513a6d4ae6a392c2bbac24f953/likes/"
```


### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/comments/{COMMENT_ID}/likes/` endpoint:

```
HTTP/1.1 200 OK
Allow: GET, OPTIONS
Connection: keep-alive
Content-Length: 698
Content-Type: application/json
Date: Thu, 02 Dec 2021 00:10:56 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept, Cookie
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

[
    {
        "@context": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/comments/052add513a6d4ae6a392c2bbac24f953",
        "author": {
            "displayName": "admin",
            "github": "",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "type": "author",
            "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da"
        },
        "object": "https://linkedspace-staging.herokuapp.com/author/c15560022f414b7ca964ae0b5c24bcce/posts/c58a5d89edcf439486ad5186d44ac71c/comments/052add513a6d4ae6a392c2bbac24f953",
        "summary": "admin liked Manu's comment",
        "type": "like"
    }
]
```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.