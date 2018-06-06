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
* `GET /api/tickets` -gets ticket info to see how many can be remaining/sold
* `POST /api/order_id` -creates new ticket with event id

### Bookmarks
* `GET /api/users/:userid/bookmarks`
* `POST /api/users/:userid/bookmarks`