## Frontend Routes
* /login
* /signup
* /events -events index/homepage
* /events/#id -events show page
* /users/#id -particular profile view 

## API Endpoints

### Users 
* GET /api/users -returns userinfo for edit profile
* POST /api/users -sign up users 

### Events
* GET /api/events -returns all events
* GET /api/events/#id -returns particular event
* POST /api/events -creates an event
* DELETE/api/events/#id -deletes an event

### Tickets (To be determined...)
* GET /api/tickets -gets ticket info to see how many can be remaining/sold
* POST /api/order_id -