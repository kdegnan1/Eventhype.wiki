# HTML
* GET / StaticPagesController#root 

# API Endpoints
## users
* GET /api/users - returns the user information of events and for the User Search feature
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE api/session - sign up 

## events
* GET /api/events -returns filtered events(location, paid, liked)
* GET /api/events/:id - returns event
* POST /api/events - create event 
* PATCH /api/events/:id - edit an event 
* DELETE /api/events/:id - remove an event 

## likes 
* POST /api/events/:event_id/likes - like an event 
* DELETE /api/events/:event_id/likes - unlike an event 

## register
* POST /api/events/:event_id/register - register to go to event 
