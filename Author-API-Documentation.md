API used to manage all aspects of an author account LinkedSpace. It offers endpoints so authors can view another author's account, or manage their own account.

## View another Author's profile
## Retrieve Author profile
### Endpoint
**POST** `/api/profile/`

View the LinkedSpace logged in Author profile.

### Request Header
| Parameter  | Required / optional | Description | Type |
|:---:|:---:|---|---|
|-|- |-|- |


### Sample Response
The following is a sample response from the `/api/profile/` endpoint:

```
{
    "author": {
        "displayName": "Sample User",
        "email": "sample@email.com",
        "github": "sampleGit",
    },
}
```

#### Important Response definitions/codes
The following table describes each item in the response.

`200 OK` The logged in Author's profile is returned successfully.

## Edit Author profile