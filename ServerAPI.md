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