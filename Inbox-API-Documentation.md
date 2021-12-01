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

## Send a post, like or follow to the user's inbox
### Endpoint
**POST** `/api/author/{AUTHOR_ID}/inbox/`

Send a post to the user's inbox

### Sample Request
```


```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```


```

Send a like to the user's inbox

### Sample Request
```


```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```


```

Send a follow to the user's inbox

### Sample Request
```


```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```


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
http --auth socialdistribution_t14:c404t14 "https://linkedspace-staging.herokuapp.com/api/author/bcfbca48a80b410fbb09eb19f1db24c1/inbox/
```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/inbox/` endpoint:

```

```

#### Important Response definitions/codes
`200 OK` The Inbox object is successfully cleared.

`404 Not Found` The Inbox object does not exist.


