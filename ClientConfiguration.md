* `messages`
  * custom events to handle messages from server
* `serverEvents`
  * `connect` (socket.io connect)
  * `disconnect` (socket.io disconnect)
  * `begin` (cloak begin, after connect)
  * `resume` (cloak resume, after connect)
  * `end` (cloak end, after disconnect)
  * `error` (cloak error message)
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