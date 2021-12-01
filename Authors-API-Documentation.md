API used to retrieve the list of all authors registered on the LinkedSpace server.
## Get all local Authors
### Endpoint
**GET** `/api/authors/`

Get all authors registered on LinkedSpace.

### Sample (paginated) Request
```
http --follow --timeout 3600 GET 'http://127.0.0.1:8000/api/authors/?page=1&size=2' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0'
```

Note: the request can be sent without pagination.

### Sample Response
The following is a sample response from the `/api/authors/` endpoint:

```
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "https://linkedspace-staging.herokuapp.com/author/1e0fc8c363f24c67a1b3d21cc913f8e4",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "url": "https://linkedspace-staging.herokuapp.com/author/1e0fc8c363f24c67a1b3d21cc913f8e4",
            "displayName": "Sample User",
            "github": "sampleGit"
        },
        {
            "type": "author",
            "id": "https://linkedspace-staging.herokuapp.com/author/7238a0b6c4504e688f6cab39738137ec",
            "host": "https://linkedspace-staging.herokuapp.com/",
            "url": "https://linkedspace-staging.herokuapp.com/author/7238a0b6c4504e688f6cab39738137ec",
            "displayName": "test",
            "github": "testgithub"
        }
    ]
}
```

#### Important Response definitions/codes

`200 OK` Returned list of all registered authors successfully.

`401 Unauthorized` The user does not have permission to perform this action.

## Edit Author profile