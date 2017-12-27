# HTML
***
* GET / StaticPagesController#root

# API Endpoints
***
## users
  * POST /api/users - sign up
## session
  * POST /api/session - log in
  * DELETE /api/session - log out
## groups
  * GET /api/groups/:id - group's show page
  * POST /api/groups - create a new group
  * PUT /api/groups/:id - edit a group
  * DELETE /api/groups/:id - delete a group
## events
  * GET /api/events/id - event's show page
  * POST /api/events - create an event
  * PUT /api/events/:id - edit an event
  * DELETE /api/events/:id - delete an event

# Frontend Routes
***
* /login
* /signup
* /feed - group/event feed, homepage
* /groups/new - create a group
* /groups/:groupId - group show page
* /groups/:groupId/edit - update a group
* /events/:eventId - event show page