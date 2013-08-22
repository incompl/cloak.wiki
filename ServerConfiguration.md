These are passed to `cloak.configure()` before calling `cloak.run()` See [[ServerAPI]] for more details on running the server.

* `port` to run on
* `gameLoopSpeed` how frequently do game loop "pulses" happen in ms. default 100
* `defaultRoomSize` 1+ (set to "1" if you don't really want "rooms")
* `autoJoinRoom` true/false
* `autoCreateRooms` true/false create rooms as needed, otherwise server must manually create rooms before anyone can connect
* `reconnectWait` how long the server waits for a user to reconnect before removing them from any rooms they're in
* `roomLife` how long in ms a room is open before it automatically closes. set to 0 for infinite. default 0
* `messages`
  * custom events to handle messages from client
* `room`
  * `init` callback on new room
  * `pulse` called periodically for rooms
  * `newMember` called when a new member joins the room. `this` is the room, function arg is the user
  * `memberLeaves` called when a member leaves the room. `this` is the room, function arg is the user
  * `close` callback on closing of room
* `lobby`
  * has the same events as `room` (see above) but they only apply to the lobby