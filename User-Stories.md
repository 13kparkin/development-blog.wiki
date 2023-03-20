# User Stories


## Posts

### Create Posts

* As a logged in user, I want to be able to create a new post.
  * When I'm on the `/posts/new` page:
    * I can write and submit a new post.
      * So that I can share my thoughts and ideas with my readers.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent posts.
  * When I'm on the `/posts` page:
    * I can view the ten most recently posted posts.
    

* As a logged in _or_ logged out user, I want to be able to view a specific post.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the post.
    * So that I search through the article and ask specific questions based on the article.

### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to posts I have created.
      * So that I can fix any errors or update the content of my posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a post I have created.
      * So that I can easily remove content that is no longer relevant or that I no longer wish to share.

## Drafts

### Create Drafts

* As a logged in user, I want to be able to create a new draft.
  * When I'm on the `/posts/new` page:
    * I can write and save a new draft.
      * So that I can work on my posts before publishing them.

### Viewing Drafts

* As a logged in user, I want to be able to view a list of my saved drafts.
  * When I'm on the `/posts` page:
    * I can view a list of all of my saved drafts.
      * So that I can easily access and work on my drafts.

* As a logged in user, I want to be able to view a specific draft and edit it.
  * When I'm on the `/posts/:id/edit` page:
    * I can view the content of the draft and make changes to it.
      * So that I can continue working on my draft and make any necessary updates.

### Publishing Drafts

* As a logged in user, I want to be able to publish a draft as a post.
  * When I'm on the `/posts/:id/new` page:
    * I can submit the draft as a new post.
      * So that I can share my completed work with my readers.

### Deleting Drafts

* As a logged in user, I want to be able to delete my drafts by clicking a Delete button associated with the draft anywhere that draft appears.
  * When I'm on the `/posts`, `/posts/:id/edit`, or `/users/:id/drafts` pages:
    * I can click "Delete" to permanently delete a draft I have created.
      * So that I can easily remove drafts that are no longer relevant or that I no longer wish to work on.
