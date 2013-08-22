* `messages`
  * custom events to handle messages from server
* `serverEvents`
  * `connect` (socket.io connect)
  * `disconnect` (socket.io connect)
  * `begin` (cloak begin, after connect)
  * `resume` (cloak resume, after connect)
  * `end` (cloak end, after disconnect)
  * `error` (cloak error message)
  * `roomMemberJoined` (someone joined the room/lobby you're in)
  * `roomMemberLeft` (someone left the room/lobby you're in)