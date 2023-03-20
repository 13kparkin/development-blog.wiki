
# MVP Feature List

## User Authentication
1. New account creation, log in, log out, and guest/demo login
   - Users can sign up, log in, and log out.
   - Users can use a demo login to try the site.
   - Certain features are restricted without logging in (like posting and drafts).
   - Logged in users are directed to their home feed where their posts and drafts are.
   - Logged out users are directed to a splash page asking them to login again.

## Posts
1. Create Posts
   - Logged in users can create a new post.
   - On the /posts/new page, users can submit a new post.
   - Users can share their thoughts and ideas with their followers.
2. Viewing Posts
   - Users (logged in or logged out) can view a selection of the most recent posts.
   - On the /posts page, users can view the ten most recently posted posts.
   - Users can view a specific post on the /posts/:id page.
   - Users can search through the article and ask specific questions based on the article.
3. Updating Posts
   - Logged in users can edit their posts by clicking an Edit button associated with the post anywhere that post
appears.
   - On the /posts, /posts/:id, or /users/:id/posts pages, users can click "Edit" to make permanent changes to posts they have created.
   - Users can fix any errors or update the content of their posts.
4. Deleting Posts
   - Logged in users can delete their posts by clicking a Delete button associated with the post anywhere that post appears.
   - On the /posts, /posts/:id, or /users/:id/posts pages, users can click "Delete" to permanently delete a post they have created.
   - Users can easily remove content that is no longer relevant or that they no longer wish to share.

## Drafts
1. Create Drafts
   - Unpublished posts become drafts
2. View Drafts
   - a logged in user can view their Drafts and publish them just like you would with posts if they created it
3. Edit Draft
   - logged in user can delete a draft just like a post if they created it
4. Delete Draft
   - Logged in users can delete there created drafts


## Future Features

1. Search
  - Searching the blog and finding articles
  - Searches can be filtered by date title description and tags.
  1. Create
    - User creates a search each time they search
  2. View
    - user can view their search history
  3. Delete
    - user can delete their individual searches

2. Tags
  - A logged in user and owner of post can tag their posts.

## Bonus Features
1. AWS Implementation
   - When submitting a post, logged in users can upload image files of
approved file extensions.
2. Searching articles 
   - A user can search specific articles and ask questions on those articles and get responses back in natural language
     - Created a micro service api to handle this feature.
   

