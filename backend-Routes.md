# Backend Routes

# HTML
* ```GET /``` - ```StaticPagesController#FrontendIndex```

# API Endpoints
## ```users```
### User Routes:
* ```GET /api/users/:userId``` - return user information by ID ```#show```
* ```POST /api/users/:userId``` - user sign-up/creation ```#create```
* ```PATCH /api/users/:userId``` - update user profile information ```#update```
* ```DELETE /api/users/:userId``` - delete user account ```#destroy```

## ```session```
### Authentication Routes
* ```GET /api/session``` - returns CSRF token and current user to populate front-end store ```#show```
* ```POST /api/session``` - signs user in ```#create```
* ```DELETE /api/session``` - logs current user out ```#destroy```

## ```server```
### Server Routes:
* ```GET /api/servers``` - returns list of servers current user is part of ```#index```
* ```GET /api/servers/:serverId``` - returns details of specific server ```#show```
* ```POST /api/servers``` - create a new server ```#create```
* ```PATCH /api/servers/:serverId``` - update server details (if user is owner) ```#update```
* ```DELETE /api/servers/:serverId``` - delete server (if user is the owner) ```#destroy```
### Server Membership and Roles Routes:
* ```GET /api/servers/:serverId/members``` - returns list of members in a server ```#index```
* ```POST /api/servers/:serverId/members/:memberId/invite``` - invite a user to a server ```#create```
* ```POST /api/servers/:serverId/members/:memberId/join``` - join a server using an invite ```#update```
* ```PATCH /api/servers/:serverId/members/:memberId```- manage member roles and permissions (if have permission) ```#update```

## ```channels```
### Channel Routes:
* ```GET /api/channels/``` - returns index of channels ```#index```
* ```POST /api/channels``` - create a new channel (if user has permission) ```#create```
* ```PATCH /api/channels/:channelId``` update channel details (if user has permission) ```#update```
* ```DELETE /api/channels/:channelId``` delete a channel (if user has permission) ```#destroy```

## ```messages```
### Channel Message Routes:
* ```GET /api/channels/:channelId/messages``` - returns messages in a channel ```#index```
* ```POST /api/channels/:channelId/messages``` - create a new message in a channel ```#create```
* ```PATCH /api/channels/:channelId/messages/:messageId``` - edit a message in a channel ```#update```
* ```DELETE /api/channels/:channelId/messages/:messageId``` - delete a message in a channel (if user has permission) ```#destroy```
## ```direct_messages```
### Direct Message Routes:
* ```GET /api/friends/:friendId/messages``` - returns direct messages with a specific user ```#index```
* ```POST /api/friends/:friendId/messages``` - create new direct message ```#create```
* ```PATCH /api/friends/:friendId/messages/:messageId``` - edit a direct message ```#update```
* ```DELETE /api/friends/:friendId/messages/:messageId``` - delete a direct message ```#destroy```

## ```friends```
### Friendship Routes:
* ```GET /api/friends``` - return list of friends ```#index```
* ```POST /api/friends/:friendId``` - send a friend request ```#create```
* ```PATCH /api/friends/:friendId``` - accept or decline a friend request ```#update```
* ```DELETE /api/friends/:friendId``` - remove a friend ```#destroy```
