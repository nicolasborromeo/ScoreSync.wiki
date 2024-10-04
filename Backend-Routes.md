# API-Routes
* This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
* Backend uses the following api routes, each route should be proceeded with '/api'

## Users

### Get Basic/Safe Current User Info:

* Method: GET
* URL: /api/session
* Returns information about the current logged-in user or null if no user is logged in.

### Log In User:

* Method: POST
* URL: /api/session
* Requires credential (email or username) and password in the request body.
* Returns user information upon successful login.

### Logout a User
* Method: DELETE
* URL: /api/session
* Logouts the current User 

### Sign Up User:

* Method: POST
* URL: /api/users
* Creates a new user and logs them in.
* Requires firstName, lastName, email, username, and password in the request body.

### Get user's info + associated tables data:

* Method: GET
* URL: /api/users/current
* Gets current user's Safe Info + Display Info + External Links


## Display Info
User must be logged in

### Create User's Display Info:

* Method: POST
* URL: /api/displayinfo/current
* Creates the display information for the user's reels.
* Optional attributes: bio, name, phone, email, jobTitle.

### Updates User's Display Info:

* Method: PUT
* URL: /api/displayinfo/current
* Updates the display information for the user's reels.
* Optional attributes: bio, name, phone, email, jobTitle.

## External Links
User must be logged in

### Add User's External Links:

* Method: POST
* URL: /api/links/current
* Adds URLs to users profile.
* Required: URL
* Optional: Company (as in company name or description)

### Delete User's External Links:

* Method: DELETE
* URL: /api/links/:linkId
* Delete the specific External Link associated to the User.



## Tracks
User must be logged in

### Get User's Avatar:
* Method: GET
* URL: /api/tracks/current
* Returns the current user's tracks

### Uploads new tracks to user's library
* Method: POST
* URL: /api/tracks
* Requires title and a file path to the stored track through AWS

### Updates User's Tracks
* Method: PUT
* URL: /api/tracks/:trackId
* Edits the specific track title or file path

### Deletes User's Tracks
* Method: Deletes
* URL: /api/tracks/:trackId
* Deletes the specific track from the User's library



## Reels
### Get All User's Reels:
User must be logged in

* Method: GET
* URL: /api/reels/current
* Returns all the reels of the current user.


### Create New Reel:
User must be logged in

* Method: POST
* URL: /api/reels
* Creates a new reel for the current user. 
* Requires a title


### Edit a Reel:
User must be logged in

* Method: PUT
* URL: /api/reels/:reelId
* Edits a reel for the current user. 
* Requires a title


### Delete a Habit:
User must be logged in

* Method: DELETE
* URL: /api/reel/:reelId
* Deletes a reel for the current user. 



## Images

### Get All User's Images:
User must be logged in

* Method: GET
* URL: /api/images/current
* Returns all the images of the current user.


### Create New Image:
User must be logged in

* Method: POST
* URL: /api/images
* Uploads a new image for the current user. 
* Requires a URL path to the stored image (currently using AWS)


### Delete an Image:
User must be logged in

* Method: DELETE
* URL: /api/images/:imageId
* Deletes an image from the current user image library. 





