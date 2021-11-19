API used to manage all aspects of a Post on LinkedSpace. It offers endpoints so an author can view another author's post, or manage their own posts.

## Get all public posts
### Endpoint
**GET** `/api/posts/`

Get all public posts on LinkedSpace.

### Request Header
| Parameter  | Required / optional | Description | Type |
|:---:|:---:|---|---|
|-|- |-|- |


### Sample Response
The following is a sample response from the `/api/posts/` endpoint:

```
[
    {
        "type": "post",
        "title": "Test Post",
        "id": "http://127.0.0.1:8000/author/34181c7e71b747cd83bcdb0f998dd6fe/posts/d3fbe640c1b04686b79cc850664314ab",
        "source": "a",
        "origin": "s",
        "description": "some post",
        "contentType": "markdown",
        "content": "this is a test post",
        "author": {
            "id": "http://127.0.0.1:8000/author/34181c7e71b747cd83bcdb0f998dd6fe",
            "url": "http://127.0.0.1:8000/author/34181c7e71b747cd83bcdb0f998dd6fe",
            "host": "http://127.0.0.1:8000/",
            "type": "author",
            "github": "http://github.com/kricha7ds"
        },
        "categories": "",
        "count": 0,
        "size": 10,
        "comments": "http://127.0.0.1:8000/author/34181c7e71b747cd83bcdb0f998dd6fe/posts/d3fbe640c1b04686b79cc850664314ab/comments",
        "published": "2021-10-30T04:38:40.843513Z",
        "visibility": "PUBLIC",
        "unlisted": false
    },
    ...
]
```

#### Important Response definitions/codes

`200 OK` Returned list of all public posts successfully.

## Create a post
## Get all Author posts
## Get a specific Post
## Update a Post
## Delete a Post