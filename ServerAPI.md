## cloak

Global `cloak` object.

### cloak.configure(config)

Configuration options are given in [[ServerConfiguration]].

Example:

    cloak.configure({
      roomLife: 5000,
      messages: {
        foo: function(arg, user) {
          console.log('foo from ' + user.id);
        }
      }
    });

### cloak.run()

Runs the server. Call `cloak.configure` first!

Example:

    cloak.run();

### cloak.userCount()

Returns the number of users on the server. Includes users that are disconnected but have not been pruned per the `reconnectWait` setting.

### cloak.getUser(id)

Get a user by id.

### cloak.getUsers(json)

Returns an array of all [[users|UserAPI]]. If optional `json` argument is true, return array of `{id: str, name: str}` objects.

### cloak.messageAll(name, arg)

The same as doing `user.message(name, arg)` for every connected user.

### cloak.createRoom(name, size)

Create a room. Size is the maximum number of allowed members. If size is omitted, uses the server's `defaultRoomSize` setting.

### cloak.listRooms()

Return an array of simplified room objects that is safe to send to the client.

    [{id: ..., name: ..., userCount: ..., users: [{id: ..., username: ...}...], size: ...} ...]

### cloak.getRoom(id)

Get a room by its ID.

### cloak.getLobby()

Get the one and only lobby room.

### cloak.deleteRoom(room)

Delete a room. All members are kicked out. If the server is configured to `autoJoinLobby` (as by default) the users are added to the lobby.

### cloak.deleteUser(user)

Delete a user. They are immediately disconnected.

### cloak.createTimer(name, millis, descending)

Creates and returns a [[Timer|TimerAPI]] object. `name` is required. `millis` defaults to `0`, `descending` defaults to `false`.

### cloak.stop()

Stop the game loop, stop accepting new connections, disconnect all users.