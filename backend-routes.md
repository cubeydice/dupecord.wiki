# Backend Routes

# HTML
* ```GET /``` - ```StaticPagesController#FrontendIndex```

# API Endpoints
## ```users```
* ```GET /api/users/:id``` - return user information by ID ```#show```
* ```POST /api/users/``` - user sign-up/creation ```#create```
* ```PATCH /api/users/:id``` - update user profile information ```#update```
* ```DELETE /api/users/:id``` - delete user account ```#destroy```

## ```session```
* ```GET /api/session``` - returns CSRF token and current user to populate front-end store ```#show```
* ```POST /api/session``` - signs user in ```#create```
* ```DELETE /api/session``` - logs current user out ```#destroy```

## ```server```
* ```GET /api/servers``` - returns list of servers current user is part of ```#index```
* ```GET /api/servers/:id``` - returns details (including channels) of a specific server ```#show```
* ```POST /api/servers``` - create a new server ```#create```
* ```PATCH /api/servers/:id``` - update server details (if user is owner) ```#update```
* ```DELETE /api/servers/:id``` - delete server (if user is the owner) ```#destroy```

## ```user_server```
* ```GET /api/user_server/:id/``` - returns list of members in a server ```#index```
* ```POST /api/user_server/:id/users/:user_id/invite``` - invite a user to a server ```#create```
* ```POST /api/user_server/:id/users/:user_id/join``` - join a server using an invite ```#update```
* ```DELETE /api/user_server/:id/users/:user_id/```- delete a server member ```#destroy```

## ```channels```
* ```GET /api/channels/:id``` - returns details and messages of a specific channel ```#show```
* ```POST /api/channels``` - create a new channel (if user has permission) ```#create```
* ```PATCH /api/channels/:id``` update channel details (if user has permission) ```#update```
* ```DELETE /api/channels/:id``` delete a channel (if user has permission) ```#destroy```

## ```messages```
* ```POST /api/messages``` - create a new message in a channel ```#create```
* ```PATCH /api/messages/:id``` - edit a message in a channel ```#update```
* ```DELETE /api/messages/:id``` - delete a message in a channel  ```#destroy```

## ```friends```
* ```GET /api/friends``` - return list of friends ```#index```
* ```POST /api/friends/:id``` - send a friend request ```#create```
* ```PATCH /api/friends/:id``` - accept or decline a friend request ```#update```
* ```DELETE /api/friends/:id``` - remove a friend ```#destroy```
