API used to manage all aspects of a Comments on LinkedSpace. It offers endpoints so an author can view another author's comments for a specific post.

## Get all comments of a Post
### Endpoint
** GET ** '/api/posts/{POST_ID}/comments/'

Get all Comments of a Post on LinkedSpace.

### Request Header
| Parameter  | Required / optional | Description | Type |
|:---:|:---:|---|---|
|-|- |-|- |


### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/comments` endpoint:

```
{
    "comments": [
        {
            "author": {
                "displayName": "belton",
                "github": "",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3"
            },
            "content": "hi",
            "contentType": "",
            "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/comments/3582bef7995c447fb398f8630c995959",
            "published": "2021-11-28T21:27:41.195925Z",
            "size": 10,
            "type": "comment"
        },
        {
            "author": {
                "displayName": "belton",
                "github": "",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3"
            },
            "content": "second?",
            "contentType": "",
            "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/comments/c67f93d4ef464472bbd5b01e38b6b0e8",
            "published": "2021-11-28T22:05:29.499886Z",
            "size": 10,
            "type": "comment"
        },
        {
            "author": {
                "displayName": "belton",
                "github": "",
                "host": "https://linkedspace-staging.herokuapp.com/",
                "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3",
                "type": "author",
                "url": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3"
            },
            "content": "testing UI",
            "contentType": "",
            "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/comments/726b8586ad384f968e39869081e8ffdf",
            "published": "2021-11-28T23:28:35.087694Z",
            "size": 10,
            "type": "comment"
        }
    ],
    "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/comments/",
    "page": null,
    "post": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/",
    "size": 5,
    "type": "comments"
}

```

#### Important Response definitions/codes

`200 OK` Returned list of all public posts successfully.
`401 Unauthorized` The user does not have permission to perform this action.

## Get specific comments of a Post
### Endpoint
** GET** '/api/posts/{POST_ID}/comments/{COMMENT_ID}/`

### Request Header
| Parameter  | Required / optional | Description | Type |
|:---:|:---:|---|---|
|-|- |-|- |

### Sample Response
The following is a sample response from the `/api/posts/{POST_ID}/comments/{COMMENT_ID}` endpoint:

```
{
    "author": {
        "displayName": "belton",
        "github": "",
        "host": "https://linkedspace-staging.herokuapp.com/",
        "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3",
        "type": "author",
        "url": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3"
    },
    "content": "testing UI",
    "contentType": "",
    "id": "https://linkedspace-staging.herokuapp.com/author/74af0ac637d448d0b0b85337f06afdb3/posts/3a518c35946c412ca0b9563a3d1f8d8d/comments/726b8586ad384f968e39869081e8ffdf",
    "published": "2021-11-28T23:28:35.087694Z",
    "size": 10,
    "type": "comment"
}

```

#### Important Response definitions/codes

`200 OK` Comment object created successfully.
`401 Unauthorized` The user does not have permission to perform this action.

## POST a comment on a post
### Endpoint
** POST ** '/api/posts/{POST_ID}/comments/`

### Request Body Parameters
| Parameter  | Required / optional | Description | Type | Default |
|:---:|---|---|---|---|
|Post_pk| required | The POST_ID of the post that you want to comment on | String |  |
|auth_pk| required | The author's url, ex.http://yoursite/author/{auth_ID} | String |  |
|Content Type| required | The Post's content type. | String |  |
|text| optional | The comment's body content. | String |  |
|file| optional | The uploaded file | base64 |  |
###
** ContentType as follows:
-text/plain
-image/png
-imge/jpeg
-text/markdown
** Chose either text or file

### Sample Request Body
```
{
    "contentType": "text/markdown",
    "text": "sample post body content",
    "file": "(binary)",
}
```

#### Important Response definitions/codes

`202 Accepted` Post object created successfully.

`400 Bad Request` The post is not created.

`401 Unauthorized` The user does not have permission to perform this action.