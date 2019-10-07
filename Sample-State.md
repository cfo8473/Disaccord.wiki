```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Moo",
        profile_picture: "images/users/1.png",
        joinedServerIds: [1, 2],
      },
      2: {
        id: 2,
        username: "Woof",
        profile_picture: "images/users/2.png",
        joinedServerIds: [2],
      },
    servers: {
      1: {
        id: 1,
        title: "General",
        admin_id: 1,
        joinedChannelIds: [1],
        icon_url: "images/servers/test.png"
      },
      2: {
        id: 2,
        title: "Games",
        admin_id: 2,
        joinedChannelIds: [2],
        icon_url: "images/servers/nba.png"
      },
    channels: {
      1: {
        id: 1,
        title: "Main",
        topic: "This is the main channel of the general server, please read the pinned rules!",
        pins: ["Test rules"],
        server_id: 1,
      },
      2: {
        id: 2,
        title: "Main",
        topic: "This is the main channel of the game server, please read the pinned rules!",
        pins: ["Game test rules"],
        server_id: 2,
      },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Failure to log in (Invalid username/password combination)"],
      messageForm: ["Enter a message containing 1 or more character(s)"]
    },
    session: { currentUserId: 1 }
}

```