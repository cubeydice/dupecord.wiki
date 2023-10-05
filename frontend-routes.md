# Frontend Routes

## Splash
* /

## Authentication Routes
* /login
    - SessionForm
* /register
    - SessionForm

## Main Application Routes
* /channels/@me
    - ProfileComponent
    - ServerForm
    - ServerIndex
    - FriendIndex
    - FriendShow
    - DirectMessageComponent
    - MessageShow
* /channels/@me/:userId
    - ProfileComponent
* /channels/:serverId/:channelId
    - ChannelShow
    - MessageShow
    - ServerForm
    - ChannelForm