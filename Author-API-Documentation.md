API used to manage all aspects of an author account LinkedSpace. It offers endpoints so authors can view another author's account, or manage their own account.

## View another Author's profile
## Retrieve Author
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
    "github": "testgithub"
}
```

#### Important Response definitions/codes
`200 OK` The Author object is successfully returned.

`404 Not Found` The Author object does not exist.

## Edit Author profile