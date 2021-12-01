API used to manage the author's inbox. It offers endpoints so authors can  get, post to and/or  clear their inbox.

## Get all items sent to the user's inbox 
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/inbox/`

Retrieve an Author's inbox.

### Sample Request
```
http --auth socialdistribution_t14:c404t14 "https://linkedspace-staging.herokuapp.com/api/author/bcfbca48a80b410fbb09eb19f1db24c1/inbox/
```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```
{
    "author": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1",
    "items": [
        {
            "actor": {
                "displayName": "admin",
                "github": "",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da"
            },
            "object": {
                "displayName": "newuser",
                "github": "http://github.com/newgithub",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1"
            },
            "summary": "admin wants to follow newuser",
            "type": "follow"
        },
        {
            "actor": {
                "displayName": "examplepearson",
                "github": "http://github.com/examgh",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/661df8cb8b2b4a729deed9bbaa140454",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/661df8cb8b2b4a729deed9bbaa140454"
            },
            "object": {
                "displayName": "newuser",
                "github": "http://github.com/newgithub",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1"
            },
            "summary": "examplepearson wants to follow newuser",
            "type": "follow"
        }
    ],
    "type": "inbox"
}
```

#### Important Response definitions/codes
`200 OK` The Inbox object is successfully returned.

`404 Not Found` The Inbox object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Send a post, like or follow to the user's inbox
### Endpoint
**POST** `/api/author/{AUTHOR_ID}/inbox/`

Send a post to the user's inbox

### Sample Request
```
'{
     "type": "post",
     "title": "test create post",
     "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
     "source": "https://social-dis.herokuapp.com/",
     "origin": "https://social-dis.herokuapp.com/",
     "description": "this is the descr",
     "contentType": "text/plain",
     "content": "this is the content",
     "author_id": "ab092c4b4d644954b2aaa80f698efa0c",
     "published": "2021-11-29T23:18:42.943502Z",
     "visibility": "PUBLIC",
     "unlisted": false,
     "author": {
         "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c",
         "type": "author",
         "host": "http://social-dis.herokuapp.com/",
         "url": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c",
         "displayName": "mehr",
         "github": "https://www.github.com/",
         "profileImage": ""
     },
     "categories": "Web",
     "comments": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7/comments",
     "count": 0,
     "commentsSrc": {}
 }'| http --auth socialdistribution_t14:c404t14 POST https://linkedspace-staging.herokuapp.com/api/author/f1cd3b694712417995202adc4f802994/inbox/


```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```
HTTP/1.1 200 OK
Allow: POST, DELETE, GET, OPTIONS
Connection: keep-alive
Content-Length: 1395
Content-Type: application/json
Date: Wed, 01 Dec 2021 22:59:58 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "author": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
    "items": [
        {
            "author": {
                "github": "https://www.github.com",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c"
            },
            "categories": "Web",
            "comments": "",
            "content": "this is the content",
            "contentType": "text/plain",
            "count": 0,
            "description": "this is the descr",
            "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
            "origin": "https://social-dis.herokuapp.com/",
            "published": "2021-12-01T04:21:04.617504Z",
            "size": 10,
            "source": "https://social-dis.herokuapp.com/",
            "title": "test create post",
            "type": "post",
            "unlisted": false,
            "visibility": "PUBLIC"
        }
    ],
    "type": "inbox"
}

```

Send a like to the user's inbox

### Sample Request
```
'{
    "type": "like",
     "author": {
         "id": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925",
         "type": "author",
         "host": "http://social-dis.herokuapp.com/",
         "url": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925",
         "displayName": "testUser111",
         "github": "https://github.com/Jxiang2",
         "profileImage": ""
     },
      "object": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1/posts/9d01191e093e46ffa35473400c516ebc",
     "@context": "https://www.w3.org/ns/activitystreams"
 }'| http --auth socialdistribution_t14:c404t14 POST "https://linkedspace-staging.herokuapp.com/api/author/f1cd3b694712417995202adc4f802994/inbox/"

```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```
HTTP/1.1 200 OK
Allow: POST, DELETE, GET, OPTIONS
Connection: keep-alive
Content-Length: 1395
Content-Type: application/json
Date: Wed, 01 Dec 2021 22:59:58 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "author": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
    "items": [
        {
            "author": {
                "github": "https://www.github.com",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c"
            },
            "categories": "Web",
            "comments": "",
            "content": "this is the content",
            "contentType": "text/plain",
            "count": 0,
            "description": "this is the descr",
            "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
            "origin": "https://social-dis.herokuapp.com/",
            "published": "2021-12-01T04:21:04.617504Z",
            "size": 10,
            "source": "https://social-dis.herokuapp.com/",
            "title": "test create post",
            "type": "post",
            "unlisted": false,
            "visibility": "PUBLIC"
        },
        {
            "@context": "https://www.w3.org/ns/activitystreams",
            "author": {
                "displayName": "testUser111",
                "github": "https://github.com/Jxiang2",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1/posts/9d01191e093e46ffa35473400c516ebc",
            "summary": "testUser111 liked newuser's post",
            "type": "like"
        }
    ],
    "type": "inbox"
}

```

Send a follow to the user's inbox

### Sample Request
```
'{
     "type": "follow",
     "summary":"Greg wants to follow Lara",
     "actor": {
         "id": "http://social-dis.herokuapp.com/author/a6981693517c4a4787056d17ddf053af",
         "type": "author",
         "host": "http://social-dis.herokuapp.com/",
         "url": "http://social-dis.herokuapp.com/author/a6981693517c4a4787056d17ddf053af",
         "displayName": "steven",
         "github": "",
         "profileImage": ""
     },
     "object": {
             "displayName": "Manu",
             "github": "http://github.com/mparasha",
             "host": "https://linkedspace-staging.herokuapp.com/",
             "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
             "type": "author",
             "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
         }
 }'| http --auth socialdistribution_t14:c404t14 POST https://linkedspace-staging.herokuapp.com/api/author/f1cd3b694712417995202adc4f802994/inbox/

```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```
HTTP/1.1 200 OK
Allow: POST, DELETE, GET, OPTIONS
Connection: keep-alive
Content-Length: 2029
Content-Type: application/json
Date: Wed, 01 Dec 2021 23:04:30 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "author": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
    "items": [
        {
            "author": {
                "github": "https://www.github.com",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c"
            },
            "categories": "Web",
            "comments": "",
            "content": "this is the content",
            "contentType": "text/plain",
            "count": 0,
            "description": "this is the descr",
            "id": "http://social-dis.herokuapp.com/author/ab092c4b4d644954b2aaa80f698efa0c/posts/97e6507da0454aa8af6368420e9d86c7",
            "origin": "https://social-dis.herokuapp.com/",
            "published": "2021-12-01T04:21:04.617504Z",
            "size": 10,
            "source": "https://social-dis.herokuapp.com/",
            "title": "test create post",
            "type": "post",
            "unlisted": false,
            "visibility": "PUBLIC"
        },
        {
            "@context": "https://www.w3.org/ns/activitystreams",
            "author": {
                "displayName": "testUser111",
                "github": "https://github.com/Jxiang2",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/d509e4fa65c14d7898bad147a283b925"
            },
            "object": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1/posts/9d01191e093e46ffa35473400c516ebc",
            "summary": "testUser111 liked newuser's post",
            "type": "like"
        },
        {
            "actor": {
                "displayName": "steven",
                "github": "",
                "host": "http://social-dis.herokuapp.com",
                "id": "http://social-dis.herokuapp.com/author/a6981693517c4a4787056d17ddf053af",
                "type": "author",
                "url": "http://social-dis.herokuapp.com/author/a6981693517c4a4787056d17ddf053af"
            },
            "object": {
                "displayName": "Manu",
                "github": "http://github.com/mparasha",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/f1cd3b694712417995202adc4f802994"
            },
            "summary": "Greg wants to follow Lara",
            "type": "follow"
        }
    ],
    "type": "inbox"
}

```

#### Important Response definitions/codes
`200 OK` The Inbox object was successfully updated.

`404 Bad Request` The Inbox object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.


## Clear the user's inbox 
### Endpoint
**DELETE** `/api/author/{AUTHOR_ID}/inbox/`

Clear an Author's inbox.

### Sample Request
```
http --auth socialdistribution_t14:c404t14 DELETE "https://linkedspace-staging.herokuapp.com/api/author/bcfbca48a80b410fbb09eb19f1db24c1/inbox/"
```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```
HTTP/1.1 200 OK
Allow: POST, DELETE, GET, OPTIONS
Connection: keep-alive
Content-Length: 120
Content-Type: application/json
Date: Wed, 01 Dec 2021 23:07:04 GMT
Referrer-Policy: same-origin
Server: gunicorn
Vary: Accept
Via: 1.1 vegur
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "author": "https://linkedspace-staging.herokuapp.com/author/bcfbca48a80b410fbb09eb19f1db24c1",
    "items": [],
    "type": "inbox"
}
```

#### Important Response definitions/codes
`200 OK` The Inbox object is successfully cleared.

`404 Not Found` The Inbox object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.


