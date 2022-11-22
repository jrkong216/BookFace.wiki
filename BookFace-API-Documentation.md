## API DOCUMENTATION
Headers: Content-Type- “application/json”

### USER AUTHORIZATION


* Signup 			POST - “/signup”
* Login 				POST -“/login”
* Logout				POST - “/logout”
* Get User’s details		GET -”/user”
* Homepage			GET- “/”
_______________________________________________________

### POSTS


### Create New Post		POST- “/posts” 
* Eager load: User Info, Post Info
* Require Auth
* ERROR VALIDATIONS: Missing/invalid data
* Status code: 201 created ok, 400 validation error
### View All Posts		GET- “/posts”	
* Eager load: User Info, Post Info
* Status Code: 200 OK, 404 Not found
### View Post Details		GET -”/posts/:postId“
* Eager load: User Info, Post Info
* Status Code: 200 OK, 404 Not found
### Update Post		PUT/PATCH -  ”/posts/:postId“
* Eager load: User Info, Post Info
* Require Auth - Logged In , userId = project.user_id
* ERROR VALIDATIONS: Missing/invalid data
* Status Code: 200 OK, 400 error, 404 Not found
### Delete Project			DELETE -”/posts/:posttId“
1.	Status Code: 200 OK, 404 Not found
2.	Require Auth -  Logged In ,userId = postt.user_id
______________________________________________________

### Comments


### Create a Comment for a Post				POST- “/comments”
* Eager Load: Posts, Users	
2Status code: 201 created ok, 400 error
3Require Auth:  User Logged In 
### View all Comments()					GET - “/comments”
* Eager Load: Users, Posts
* Status Code: 200 OK, 404 Not found
### Delete Comment for a Post			DELETE -”/comment/:commentId”
* Error Validations: User cannot delete a review that they did not post
* Status Code: 200 OK, 404 Not found
* Require Auth:  Logged In Comment.user_id == userId
_____________________________________________________
