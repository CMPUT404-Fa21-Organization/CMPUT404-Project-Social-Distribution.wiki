API used to retrieve the list of all authors registered on the LinkedSpace server.
## Get all Authors
### Endpoint
**POST** `/api/authors/`

Get all authors registered on LinkedSpace.

### Request Header
| Parameter  | Required / optional | Description | Type |
|:---:|:---:|---|---|
|-|- |-|- |


### Sample Response
The following is a sample response from the `/api/authors/` endpoint:

```
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/8ec6ba681541488cab771c668d0e8c8b",
            "host": "http://127.0.0.1:8000/",
            "url": "http://127.0.0.1:8000/author/8ec6ba681541488cab771c668d0e8c8b",
            "displayName": "Sample User",
            "github": "http://github.com/sampleGit"
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/18e7c603dfcc4c1582ead2c27ae145ca",
            "host": "http://127.0.0.1:8000/",
            "url": "http://127.0.0.1:8000/author/18e7c603dfcc4c1582ead2c27ae145ca",
            "displayName": "Some User",
            "github": "http://github.com/somegithub"
        },
        ...
    ]
}
```

#### Important Response definitions/codes

`200 OK` Returned list of all registered authors successfully.

## Edit Author profile