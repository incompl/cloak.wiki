* `port` to run on
* `defaultRoomSize` 1+ (set to "1" if you don't really want "rooms")
* `autoJoinRoom` true/false
* `autoCreateRooms` true/false create rooms as needed, otherwise server must manually create rooms before anyone can connect
* `reconnectWait` how long the server waits for a user to reconnect before removing them from any rooms they're in
* `messages`
  * custom events to handle messages from client
* `room`
  * `init` callback on new room
  * `pulse` called periodically for rooms
  * `newMember` function(user) {//this is the room} called when a new member joins the room
  * `close` callback on closing of room