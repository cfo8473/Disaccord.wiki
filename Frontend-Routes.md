# Frontend Routes

Components are as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main components)

The following routes, defined in `App`, will render the main components
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/servers/:id/`
  * `ServerIndex`
    * `ServerIndexItem`
    * `ChannelIndex`
      * `ChannelIndexItem`
* `/servers/new`
  * `ServerForm`
* `/servers/:id/:channelId`
  * `ChannelIndex`
    * `ChannelIndexItem`
* `/servers/:id/:channelId/new`
  * `ChannelForm`
* `/servers/:id/:channelId/users/`
  * `UsersIndex`
* `/servers/:id/:channelId/messages/`
  * `MessagesIndex`




