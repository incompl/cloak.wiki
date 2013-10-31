* `messages`
  * custom events to handle messages from server
* `serverEvents`
  * `connecting` (trying to connect, will be followed by `begin`, `resume`, or `error`)
  * `begin` (the first time you connect only)
  * `resume` (after reconnection only)
  * `disconnect` (any disconnection)
  * `end` (cloak shut down, either due to unrecoverable error or `cloak.end()`)
  * `error` (cloak error such as connection timeout. argument will have error information)
  * `joinedRoom` (you join a room)
  * `leftRoom` (you leave a room)
  * `roomMemberJoined` (someone joined the room you're in)
  * `roomMemberLeft` (someone left the room you're in)
  * `lobbyMemberJoined` (someone joined the lobby you're in)
  * `lobbyMemberLeft` (someone left the lobby you're in)
  * `roomCreated` (sent to lobby members if server is configured to notifyRoomChanges)
  * `roomDeleted ` (sent to lobby members if server is configured to notifyRoomChanges)
* `timerEvents`
  * See [[TimerAPI]]