API used to manage all aspects of an author account LinkedSpace. It offers endpoints so authors can view another author's account, or manage their own account.

## Retrieve Author profile
### Endpoint
**GET** `/api/author/{AUTHOR_ID}`

Retrieve an Author object.

### Sample Request
```
http --follow --timeout 3600 GET 'https://linkedspace-staging.herokuapp.com/api/author/e2dfce25ec0c4f14b5eb679681a01f5a/' \
 Authorization:'Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0'
```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}` endpoint:

```
{
    "type": "author",
    "id": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "host": "https://linkedspace-staging.herokuapp.com/",
    "url": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "displayName": "test",
    "github": "http://github.com/testgithub"
}
```

#### Important Response definitions/codes
`200 OK` The Author object is successfully returned.

`404 Not Found` The Author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.

## Edit Author profile
### Endpoint
**POST** `/api/author/{AUTHOR_ID}`

Edit an Author's profile.

### Sample Request
```
POST /api/author/e2dfce25ec0c4f14b5eb679681a01f5a/ HTTP/1.1
Host: linkedspace-staging.herokuapp.com
Authorization: Basic c29jaWFsZGlzdHJpYnV0aW9uX3QxNDpjNDA0dDE0
Content-Type: application/json
Content-Length: 271

{
    "type": "author",
    "id": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "host": "https://linkedspace-staging.herokuapp.com/",
    "url": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "displayName": "test123",
    "github": "http://github.com/testgithub"
}

```


### Sample Response
The following is a sample response from the `/api/author/{AUTHOR_ID}` endpoint:

```
{
    "type": "author",
    "id": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "host": "https://linkedspace-staging.herokuapp.com/",
    "url": "https://linkedspace-staging.herokuapp.com/author/e2dfce25ec0c4f14b5eb679681a01f5a",
    "displayName": "test123",
    "github": "http://github.com/testgithub"
}
```

#### Important Response definitions/codes
`200 OK` The Author object has been updated successfully.

`400 Bad Request` The Author object does not exist.

`401 Unauthorized` The user does not have permission to perform this action.