API used to manage all aspects of author creation and authentication on LinkedSpace. It offers endpoints so users can sign up, log in and log out.

## Sign up Author
### Endpoint
**POST** `/api/register/`

Create a LinkedSpace Author account.

### Request Body Parameters
| Parameter  | Required / optional | Description | Type |
|:---:|---|---|---|
|displayName| required | The user's desired display name. | String |
|email| required | A valid email address. | String |
|password1| required | The user's desired password. | String |
|password2| required | Confirmation of the user's desired password. | String |
|github| optional | The user's GitHub username. | String |

### Sample Request
```
curl --location --request POST "http://127.0.0.1:8000/register/" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --form "displayName=sampleuser" \
  --form "email=sample@email.com" \
  --form "password1=samplepwd" \
  --form "password2=samplepwd" \
  --form "github=sampleGit"
```


### Sample Response
The following is a sample response from the `/api/register/` endpoint:

```
{
    "author": {
        "displayName": "Sample User",
        "email": "sample@email.com",
        "password1": "samplepwd",
        "passw0rd2": "samplepwd",
        "github": "sampleGit",
    },
}
```

#### Response definitions
The following table describes each item in the response.

| Response item  | Description  | Data type |
|:---|---|:---:|
|Author| The Author object created. | Object |
|{Author}/**{uid}**| A unique field identifying the user. | String |
|{Author}/**displayName**| A unique display name associated with the author's account. | String |
|{Author}/**email**| A unique email address identifying the author's account. | String |

-------------------------------------

## Log in Author
### Endpoint
**POST** `/api/login/`

Log in to a LinkedSpace Author account.

### Parameters
| Request body parameter  | Required / optional | Description | Type |
|:---:|---|---|---|
|email| required | A valid email address. | String |
|password| required | The user's desired password. | String |


### Sample Request
```
curl --location --request POST "http://127.0.0.1:8000/login/" \
  --header "Content-Type: application/json" \
  --form "email=sample@email.com" \
  --form "password=samplepassword"
```

### Sample Response
The following is a sample response from the `/api/login/` endpoint:

```
```

#### Important Response definitions/codes

`200 OK` Log in successful.

`401 Unauthorized` Invalid login credentials provided.

-------------------------------------

## Log out Author