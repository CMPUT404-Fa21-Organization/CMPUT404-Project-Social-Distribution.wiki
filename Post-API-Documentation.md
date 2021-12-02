API used to manage all aspects of a Post on LinkedSpace. It offers endpoints so an author can view another author's post, or manage their own posts.

## Get all public posts
### Endpoint
**GET** `/api/posts/`

Get all public posts on LinkedSpace.

### Sample Request
```
http GET 'linkedspace-staging.herokuapp.com/api/posts/' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0' \
```


### Sample Response
The following is a sample response from the `/api/posts/` endpoint:

```
[
    {
        "type": "post",
        "title": "sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/dc65dcab16b644d1a8777e7cbabaf14f/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "",
            "displayName": "admin"
        },
        "categories": [
            "Web",
            "Tutorial"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/dc65dcab16b644d1a8777e7cbabaf14f/comments/",
        "published": "2021-12-01T20:14:29.804134Z",
        "visibility": "PUBLIC",
        "unlisted": false
    },
    {
        "type": "post",
        "title": "SECOND sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/54162f714f1f4d1189e96e459c8c0fd1/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "",
            "displayName": "admin"
        },
        "categories": [
            "Cooking",
            "Web"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/54162f714f1f4d1189e96e459c8c0fd1/comments/",
        "published": "2021-12-01T20:15:43.410512Z",
        "visibility": "PUBLIC",
        "unlisted": false
    },
    {
        "type": "post",
        "title": "SECOND sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458/posts/d32c8f3e6cce4da49b4ca3c02b21eac2/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458",
            "url": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "http://github.com/kricha7ds",
            "displayName": "kath"
        },
        "categories": [
            "Cooking",
            "Web"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458/posts/d32c8f3e6cce4da49b4ca3c02b21eac2/comments/",
        "published": "2021-12-01T21:22:10.773335Z",
        "visibility": "PUBLIC",
        "unlisted": false
    }
]
```

#### Important Response definitions/codes

`200 OK` Returned list of all public posts successfully.

`401 Unauthorized` The user does not have permission to perform this action.

## Create a post
### Endpoint
**POST** `/api/posts/add_post/`

Create and submit a post on LinkedSpace.

### Sample Request
```
http POST 'https://linkedspace-staging.herokuapp.com/api/posts/' \
 'auth_pk'='7d0e8cc734a947b4a27efd231ba76621' \
 'title'='Sample Post' \
 'description'='Sample description' \
 'contentType'='image/markdown' \
 'text'='Sample post body content' \
 'categories'='WEB' \
 'visibility'='PUBLIC' \
 'unlisted'='False'
```

### Sample Request Body
```
{
    "auth_pk": "7d0e8cc734a947b4a27efd231ba76621",
    "title": "Sample Post",
    "description": "Sample description",
    "categories": "WEB",
    "visibility": "PUBLIC",
    "unlisted": False,
    "contentType": "text/markdown",
    "text": "Sample post body content",
    "file": "(binary)"
}
```

### Request Body Parameters
| Parameter  | Required / optional | Description | Type | Default |
|:---:|---|---|---|---|
|Auth_pk| required | The pk of the author. | String |  |
|Title| required | The Post's title. | String |  |
|Description| optional | The Post's description. | String |  |
|Categories| optional | The Post's categories. | String |  |
|Visibility| optional | The Post's visibility in My Stream. | String |  |
|Unlisted| optional | Post's visibility, dependent on knowing the Post's ID. | Boolean | false |
|Content Type| optional | The Post's content type. | String |  |
|Text| optional | The Post's body content. | String |  |
|File| optional | The uploaded file | base64 |  |

### Sample Response
The following is a sample response from the `/api/posts/add_post/` endpoint:

```
{
    "type": "post",
    "title": "Sample Post",
    "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/",
    "source": "https://linkedspace-staging.herokuapp.com/",
    "origin": "https://linkedspace-staging.herokuapp.com/",
    "description": "Sample description",
    "contentType": "text/markdown",
    "content": "Sample post body content",
    "author": {
        "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "url": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "host": "https://linkedspace-staging.herokuapp.com/",
        "type": "author",
        "github": "http://github.com/kingfxj",
        "displayName": "team14"
    },
    "categories": [
        "WEB"
    ],
    "count": 0,
    "size": 10,
    "comments": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/comments/",
    "published": "2021-12-01T22:40:44.011869Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

#### Important Response definitions/codes

`201 Created` Post object created successfully.

`400 Bad Request` The post is not created.

`401 Unauthorized` The user does not have permission to perform this action.

## Get all Author posts
### Endpoint
**POST** `/api/author/{AUTHOR_ID}/posts/`

Create and submit a post on LinkedSpace.

### Sample Request
```
http GET 'linkedspace-staging.herokuapp.com/api/author/7d0e8cc734a947b4a27efd231ba76621/posts/' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0'
```

### Sample Response
The following is a sample response from the `/api/posts/add_post/` endpoint:

```
[
    {
        "type": "post",
        "title": "postman",
        "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/79fb4fa413de401e8ba669cbea0faabd/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "postman",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
            "url": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "http://github.com/kingfxj",
            "displayName": "team14"
        },
        "categories": "Tutorial",
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/79fb4fa413de401e8ba669cbea0faabd/comments/",
        "published": "2021-12-01T17:13:17.160637Z",
        "visibility": "Public",
        "unlisted": false
    },
    {
        "type": "post",
        "title": "Sample Post",
        "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "Sample description",
        "contentType": "text/markdown",
        "content": "Sample post body content",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
            "url": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "http://github.com/kingfxj",
            "displayName": "team14"
        },
        "categories": [
            "WEB"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/comments/",
        "published": "2021-12-01T22:40:44.011869Z",
        "visibility": "PUBLIC",
        "unlisted": false
    }
]
```

#### Important Response definitions/codes

`200 OK` Returned list of all public posts successfully.

`401 Unauthorized` The user does not have permission to perform this action.

`404  Not Found` The Author object does not exist.

## Get a specific Post
### Endpoint
**GET** `/api/author/{AUTHOR_ID}/posts/{POST_ID}/` or **GET** `/api/posts/{POST_ID}/`

Create and submit a post on LinkedSpace.

### Sample Request
```
http GET 'linkedspace-staging.herokuapp.com/api/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0'
```

### Sample Response
The following is a sample response from the `/api/posts/add_post/` endpoint:

```
{
    "type": "post",
    "title": "Sample Post",
    "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/",
    "source": "https://linkedspace-staging.herokuapp.com/",
    "origin": "https://linkedspace-staging.herokuapp.com/",
    "description": "Sample description",
    "contentType": "text/markdown",
    "content": "Sample post body content",
    "author": {
        "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "url": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "host": "https://linkedspace-staging.herokuapp.com/",
        "type": "author",
        "github": "http://github.com/kingfxj",
        "displayName": "team14"
    },
    "categories": [
        "WEB"
    ],
    "count": 0,
    "size": 10,
    "comments": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/comments/",
    "published": "2021-12-01T22:40:44.011869Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

#### Important Response definitions/codes

`200 OK` Returned specific post successfully.

`401 Unauthorized` The user does not have permission to perform this action.

`404  Not Found` The Post object does not exist.


## Update a Post
### Endpoint
**POST** `/api/posts/{POST_ID}/` or **POST** `/api/author/{AUTHOR_ID}/posts/{POST_ID}/`

Create and submit a post on LinkedSpace.

### Sample Request
```
http POST 'https://linkedspace-staging.herokuapp.com/api/posts/9fbb46d7bb05493d807c537992e9b0d4/' \
 'title'='Sample Post' \
 'description'='Sample description' \
 'contentType'='image/markdown' \
 'text'='Sample post body content' \
 'categories'='WEB' \
 'visibility'='PUBLIC' \
 'unlisted'='False'
```

### Sample Request Body
```
{
    "title": "Sample Post",
    "description": "Sample description",
    "categories": "WEB",
    "visibility": "PUBLIC",
    "unlisted": False,
    "contentType": "text/markdown",
    "text": "Sample post body content",
    "file": "(binary)"
}
```

### Request Body Parameters
| Parameter  | Required / optional | Description | Type | Default |
|:---:|---|---|---|---|
|Title| optional | The Post's title. | String |  |
|Description| optional | The Post's description. | String |  |
|Categories| optional | The Post's categories. | String |  |
|Visibility| optional | The Post's visibility in My Stream. | String |  |
|Unlisted| optional | Post's visibility, dependent on knowing the Post's ID. | Boolean | false |
|Content Type| optional | The Post's content type. | String |  |
|Text| optional | The Post's body content. | String |  |
|File| optional | The uploaded file | base64 |  |

### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/` endpoint:

```
{
    "type": "post",
    "title": "Sample Post",
    "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/",
    "source": "https://linkedspace-staging.herokuapp.com/",
    "origin": "https://linkedspace-staging.herokuapp.com/",
    "description": "Sample description",
    "contentType": "text/markdown",
    "content": "Sample post body content",
    "author": {
        "id": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "url": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621",
        "host": "https://linkedspace-staging.herokuapp.com/",
        "type": "author",
        "github": "http://github.com/kingfxj",
        "displayName": "team14"
    },
    "categories": [
        "WEB"
    ],
    "count": 0,
    "size": 10,
    "comments": "https://linkedspace-staging.herokuapp.com/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/comments/",
    "published": "2021-12-01T22:40:44.011869Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

#### Important Response definitions/codes

`200 Ok` Post object updated successfully.

`400 Bad Request` The post is not created.

`401 Unauthorized` The user does not have permission to perform this action.

`404  Not Found` The Post object does not exist.

## Delete a Post
### Endpoint
**DELETE** `/api/author/{AUTHOR_ID}/posts/{POST_ID}/` or **DELETE** `/api/posts/{POST_ID}/`

Delete a post on LinkedSpace.

### Sample Request
```
http DELETE 'linkedspace-staging.herokuapp.com/api/author/7d0e8cc734a947b4a27efd231ba76621/posts/9fbb46d7bb05493d807c537992e9b0d4/' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0'
```

### Sample Response
The following is a sample response from the `/api/posts/add_post/` endpoint:

```
[
    {
        "type": "post",
        "title": "sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/dc65dcab16b644d1a8777e7cbabaf14f/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "",
            "displayName": "admin"
        },
        "categories": [
            "Web",
            "Tutorial"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/dc65dcab16b644d1a8777e7cbabaf14f/comments/",
        "published": "2021-12-01T20:14:29.804134Z",
        "visibility": "PUBLIC",
        "unlisted": false
    },
    {
        "type": "post",
        "title": "SECOND sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/54162f714f1f4d1189e96e459c8c0fd1/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "url": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "",
            "displayName": "admin"
        },
        "categories": [
            "Cooking",
            "Web"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/1dc01b3c22aa48d1a856885b1dbf51da/posts/54162f714f1f4d1189e96e459c8c0fd1/comments/",
        "published": "2021-12-01T20:15:43.410512Z",
        "visibility": "PUBLIC",
        "unlisted": false
    },
    {
        "type": "post",
        "title": "SECOND sample post",
        "id": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458/posts/d32c8f3e6cce4da49b4ca3c02b21eac2/",
        "source": "https://linkedspace-staging.herokuapp.com/",
        "origin": "https://linkedspace-staging.herokuapp.com/",
        "description": "postman",
        "contentType": "text/plain",
        "content": "sample postman post",
        "author": {
            "id": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458",
            "url": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "type": "author",
            "github": "http://github.com/kricha7ds",
            "displayName": "kath"
        },
        "categories": [
            "Cooking",
            "Web"
        ],
        "count": 0,
        "size": 10,
        "comments": "https://linkedspace-staging.herokuapp.com/author/7d75c24f52c947c8addd442b8d5c6458/posts/d32c8f3e6cce4da49b4ca3c02b21eac2/comments/",
        "published": "2021-12-01T21:22:10.773335Z",
        "visibility": "PUBLIC",
        "unlisted": false
    }
]
```

#### Important Response definitions/codes

`200 OK` Post deleted successfully.

`401 Unauthorized` The user does not have permission to perform this action.

`404  Not Found` The Post object does not exist.