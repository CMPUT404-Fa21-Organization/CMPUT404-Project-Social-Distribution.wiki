API used to manage the likes on posts and comments. It offers endpoints to get all the public things an author has liked and to get the likes on a post or comments.

## Get all the public things the user has liked  
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/liked/`

Retrieve all the public things the user has liked 

### Sample Request
```

```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}/liked/` endpoint:

```

```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Get likes from other users on user's post
### Endpoint
**GET** `/api/posts/{POST_ID}/likes/`

Retrieve likes from other users on author's post

### Sample Request
```

```


### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/likes/` endpoint:

```

```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Get likes on user's comment 
### Endpoint
**GET** `/api/posts/{POST_ID}/comments/{COMMENT_ID}/likes/`

Retrieve likes from other users on author's comment

### Sample Request
```

```


### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/comments/{COMMENT_ID}/likes/` endpoint:

```

```

#### Important Response definitions/codes
`200 OK` The like objects are successfully returned.

`404 Not Found` The post or author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.