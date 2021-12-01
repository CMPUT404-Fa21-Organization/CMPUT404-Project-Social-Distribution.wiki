Welcome to the LinkedSpace API Documentation home page! Listed below are quick links to access the documentation to all of the API endpoints used throughout the LinkedSpace platform. 

## Author API
API endpoints used to handle an author's account on the LinkedSpace site.
* [[Retrieve author profile | Author API Documentation#view-another-authors-profile]] : **`GET`**`/api/author/{AUTHOR_ID}/`<br>
* [[Edit Author profile | Author API Documentation#edit-author-profile]] : **`POST`**`/api/author/{AUTHOR_ID}/`<br>

## Authors API
API endpoint used to list all authors registered on the LinkedSpace server.
* [[Retrieve all authors| Authors API Documentation#Get-all-authors]] : **`GET`**`/api/authors/` <br>

## Post API
API endpoints used to handle posts on the LinkedSpace site. * indicates authentication is required.

* [[Get all public posts | Post API Documentation#get-all-public-posts]] : **`GET`**`/api/posts/` <br>
* [[Create a post | Post API Documentation#create-a-post]] * : **`PUT`**`/api/author/{AUTHOR_ID}/posts/` <br>
* [[Get all recent posts of an author | Post API Documentation#get-all-author-posts]] : **`GET`**`/api/author/{AUTHOR_ID}/posts/` <br>
* [[Retrieve an author's public post | Post API Documentation#get-a-specific-post]] : **`GET`**`/api/author/{AUTHOR_ID}/posts/{POST_ID}` <br>
* [[Update an author's post | Post API Documentation#update-a-post]] * : **`POST`**`/api/author/{AUTHOR_ID}/posts/{POST_ID}` <br>
* [[Delete an author's post | Post API Documentation#delete-a-post]] * : **`DELETE`**`/api/author/{AUTHOR_ID}/posts/{POST_ID}`<br>

## Comments API
API endpoints used to handle posts on the LinkedSpace site. * indicates authentication is required.

* [[Get all comments of a Post | Comment API Documentation#get-all-Post's-comment]] * : **`GET`**`/api/posts/{POST_ID}/comments` <br>
* [[Get specific comments of a Post | Comment API Documentation#get-all-Post's-comment]] * : **`GET`**`/api/posts/{POST_ID}/comments/{COMMENT_ID}` <br>
* [[Post a comment on a Post | Comment API Documentation#get-all-Post's-comment]] * : **`POST`**`/api/posts/{POST_ID}/comments` <br>

## Likes API
API endpoints used to handle posts on the LinkedSpace site. * indicates authentication is required.

## Inbox API
API endpoints used to handle posts on the LinkedSpace site. * indicates authentication is required.