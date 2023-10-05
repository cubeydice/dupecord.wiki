# Frontend Routes

## Splash
* /

## Authentication Routes
* /login
    - SessionForm
* /register
    - SessionForm
* /channels/@me
    - ProfileComponent
    - ServerForm
    - ServerIndex
    - FriendIndex
    - DirectMessageComponent
    - MessageShow
* /channels/@me/:userId
    - ProfileComponent
* /channels/:serverId/:channelId
    - ChannelShow
    - MessageShow
    - ServerForm
    - ChannelForm