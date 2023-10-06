# Frontend Routes

## Splash
* `/`

## Authentication Routes
* `/login`
    - SessionForm
* `/register`
    - SessionForm

## Main Application Routes (logged-in)
* `/`
    - SidebarComponent
* `/channels/@me`
    - ProfileComponent
    - FriendIndex
    - FriendShow
    - DirectMessageComponent
    - MessageShow
* `/channels/@me/:userId`
    - ProfileComponent
* `/channels/:serverId/:channelId`
    - ChannelShow
    - ChannelForm
    - MessageShow
    - ServerForm