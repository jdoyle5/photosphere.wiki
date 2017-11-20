# Flickr Routes
## Frontend Routes
 * **/login**
 * **/signup**
 * **/homepage** - photo feed, homepage
 * **/users/:userId** - photos and albums for user
 * **/photos/new** - upload new photo
 * **/photos/:photoId** - show photo
 * **/albums/new** - create new album
 * **/users/:userId/albums** - show user's albums
 * **/tags/:tagsId** - show photos for specific tag
## API Endpoints
 ### Users
  * **POST /api/users** - sign up
 ### Photos
  * **GET /api/photos** - returns relevant photos
  * **GET /api/photos/:photoId** - returns photo
  * **POST /api/photos** - upload a new photo
  * **DELETE /api/photos/:photoId** - delete a photo
 ### Albums
  * **GET /api/users/:userId/albums** - returns user's albums
  * **GET /api/albums/:id** - return specific album
  * **POST /api/albums** - create an album
  * **PATCH /api/albums/:id** - update an album
  * **DELETE /api/albums/:id** - delete an album
### Comments
  * **POST /api/photos/:photoId/comments** - create new comment
  * **PATCH /api/comments/:id** - update a comment
  * **DELETE /api/comments/:id** - delete a comment
### Tags
  * **GET /api/tags/:id** - returns all photos under the tag
  * **POST /api/tags** - create new tag

