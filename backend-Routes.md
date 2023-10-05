# Backend Routes

# HTML
* ```GET /``` - ```StaticPagesController#FrontendIndex```

# API Endpoints
## ```users```
### User Routes:
* ```GET /api/users/:id``` - return user information by ID ```#show```
* ```POST /api/users/:id``` - user sign-up/creation ```#create```
* ```PATCH /api/users/:id``` - update user profile information ```#update```
* ```DELETE /api/users/:id``` - delete user account ```#destroy```

## ```session```
### Authentication Routes
* ```GET /api/session``` - returns CSRF token and current user to populate front-end store ```#show```
* ```POST /api/session``` - signs user in ```#create```
* ```DELETE /api/session``` - logs current user out ```#destroy```

## ```server```
### Server Routes:
* ```GET /api/servers``` - returns list of servers current user is part of ```#index```
* ```GET /api/servers/:id``` - returns details of specific server ```#show```
* ```POST /api/servers``` - create a new server ```#create```
* ```PATCH /api/servers/:id``` - update server details (if user is owner) ```#update```
* ```DELETE /api/servers/:id``` - delete server (if user is the owner) ```#destroy```

## ```user_server```
### Server Membership and Roles Routes:
* ```GET /api/user_server/:id/``` - returns list of members in a server ```#index```
* ```POST /api/user_server/:id/users/:id/invite``` - invite a user to a server ```#create```
* ```POST /api/user_server/:id/users/:id/join``` - join a server using an invite ```#update```
* ```DELETE /api/user_server/:id/users/:id/```- delete a server member ```#destroy```

## ```channels```
### Channel Routes:
* ```GET /api/channels/``` - returns index of channels ```#index```
* ```POST /api/channels``` - create a new channel (if user has permission) ```#create```
* ```PATCH /api/channels/:channelId``` update channel details (if user has permission) ```#update```
* ```DELETE /api/channels/:channelId``` delete a channel (if user has permission) ```#destroy```

## ```messages```
### Channel Message Routes:
* ```GET /api/channels/:id/messages``` - returns messages in a channel ```#index```
* ```POST /api/channels/:id/messages``` - create a new message in a channel ```#create```
* ```PATCH /api/channels/:id/messages/:messageId``` - edit a message in a channel ```#update```
* ```DELETE /api/channels/:id/messages/:messageId``` - delete a message in a channel  ```#destroy```

### Direct Message Routes:
* ```GET /api/direct_message/:id/messages``` - returns messages in a channel ```#index```
* ```POST /api/direct_message/:id/messages``` - create a new message in a channel ```#create```
* ```PATCH /api/direct_message/:id/messages/:messageId``` - edit a message in a channel ```#update```
* ```DELETE /api/direct_message/:id/messages/:messageId``` - delete a message in a channel  ```#destroy```

## ```friends```
### Friendship Routes:
* ```GET /api/friends``` - return list of friends ```#index```
* ```POST /api/friends/:friendId``` - send a friend request ```#create```
* ```PATCH /api/friends/:friendId``` - accept or decline a friend request ```#update```
* ```DELETE /api/friends/:friendId``` - remove a friend ```#destroy```
