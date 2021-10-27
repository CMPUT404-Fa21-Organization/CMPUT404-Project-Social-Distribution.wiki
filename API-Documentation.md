Welcome to the LinkedSpace API Documentation home page! Listed below are quick links to access the documentation to all of the API endpoints used throughout the LinkedSpace platform. 

## Authentication API
API endpoints used to handle author accounts on LinkedSpace site.

* [[Create an account | Authentication API Documentation#Sign-up-Author]] : **`POST`**`/register/` <br>
* [[Log in to your account | Authentication API Documentation#Log-in-Author]] : **`POST`**`/login/`<br>
* [[Log out of your account | Authentication API Documentation#Log-out-Author]] : **`POST`**`/logout/`<br>

## Author API
API endpoints used to handle an author's account on the LinkedSpace site.
* [[Retrieve author profile | Author API Documentation#Retrieve-Author-profile]] : **`GET`**`/author/{AUTHOR_ID}/`<br>
* [[Retrieve authenticated author's profile | Author API Documentation#Retrieve-Author-profile]] : **`GET`**`/profile/`<br>
* [[Edit authenticated Author profile | Author API Documentation#Edit-Author-profile]] : **`POST`**`/profile/`<br>

## Authors API
API endpoint used to list all authors registered on the LinkedSpace server.
* [[Retrieve all authors| Authors API Documentation#Get-all-authors]] : **`GET`**`/authors/` <br>

## Post API
API endpoints used to handle posts on the LinkedSpace site. * indicates authentication is required.

* [[Get all public posts | Post API Documentation#get-all-public-posts]] : **`GET`**`/posts/` <br>
* [[Create a post | Post API Documentation#create-a-post]] * : **`PUT`**`/author/{AUTHOR_ID}/posts/` <br>
* [[Get all recent posts of an author | Post API Documentation#get-all-author-posts]] : **`GET`**`/author/{AUTHOR_ID}/posts/` <br>
* [[Retrieve an author's public post | Post API Documentation#get-a-specific-author-post]] : **`GET`**`/author/{AUTHOR_ID}/posts/{POST_ID}` <br>
* [[Update an author's post | Post API Documentation#update-an-author-post]] * : **`POST`**`/author/{AUTHOR_ID}/posts/{POST_ID}` <br>
* [[Delete an author's post | Post API Documentation#delete-an-author-post]] * : **`DELETE`**`/author/{AUTHOR_ID}/posts/{POST_ID}`<br>
