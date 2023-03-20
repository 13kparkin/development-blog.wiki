
# Schema

![Screenshot 2023-03-20 at 11 28 34 PM](https://user-images.githubusercontent.com/105998439/226487782-dad98bff-0772-442a-ba9a-41487671ea19.jpg)




## Routes

### Posts

``` GET /posts ```
- Returns the ten most recent posts.

``` GET /posts/:id ```
- Returns the information for a specific post.

``` GET /posts/search ```
- Searches for posts based on keywords and filters.

``` POST /posts/new ```
- Creates a new post.

``` PUT /posts/:id/edit ```
- Updates a post.

``` DELETE /posts/:id/delete ```
- Deletes a post.

### Drafts

``` GET /drafts ```
- Returns all drafts created by the logged in user.

``` GET /drafts/:id ```
- Returns the information for a specific draft.

``` POST /drafts/new ```
- Creates a new draft.

``` PUT /drafts/:id/edit ```
- Updates a draft.

``` DELETE /drafts/:id/delete ```
- Deletes a draft.

## Future Features

### Search

``` GET /search/user/:id ```
- Searches for articles based on keywords and filters.
- Gets user search history

``` POST /search/user/:id ```
- Creates a search history listing

``` DELETE /search/:id/user/:id ```
- Deletes a specific listing 


### Tags

``` GET /tags ```
- Returns all available tags.

``` GET /tags/:id/posts ```
- Returns all posts associated with a specific tag.

## Bonus Features

### AWS Implementation

``` POST /posts/new/upload ```
- Upload photos to aws.



