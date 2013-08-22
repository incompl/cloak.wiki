### room.addMember(user)

Add a user to this room.

### room.data

An object for you to store custom data for each room. Initially it is `{}` and no data is added automatically by cloak.

### room.age()

Age of this room in milliseconds

### room.messageMembers(name, arg)

The same as doing `user.message(name, arg)` for each user in the room.