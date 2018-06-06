## HTML
* `GET / StaticPagesController#root`

## Frontend Routes
* `/` - Homepage
* `/login`
* `/signup`
* `/events` -events index
* `/events/new` -Creates new event
* `/events/:id` -events show page
* `/events/:id/edit` -event edit page
* `/users/:id` -self profile view 

## API Endpoints

### Users 
* `GET /api/users` -returns userinfo for edit profile
* `POST /api/users` -sign up users 

### Events
* `GET /api/events` -returns all events
* `GET /api/events/:id` -shows particular event
* `POST /api/events` -creates an event
* `DELETE /api/events/:id` -deletes an event
* `PATCH /api/events/:id` -updates an event

### Tickets
* `POST /api/tickets/:ticketid` -creates new ticket
* `DELETE /api/tickets/:ticketid` -deletes ticket 


### Bookmarks
* `DELETE /api/bookmarks/:bookmarkid`
* `POST /api/bookmarks`