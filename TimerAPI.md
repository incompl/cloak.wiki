Timers are created on the server with `cloak.createTimer`. See [[ServerAPI]].

### timer.sync(user)

If the user's client has a timer event handler with the same name as this timer, that event handler is called. Timer event handlers are declared in the `timerEvents` section of the [[ClientConfiguration]]. The argument to the event handler is the current milliseconds value of the timer. The `timer.sync` method attempts to compensate for network latency.

### timer.start()

Start the timer. Timers are initially stopped.

### timer.stop()

Stop the timer.

### timer.getValue()

Get the current milliseconds value of the timer.

### timer.reset(millis)

Stop the timer and set its value to `millis`. If `millis` is omitted, sets the timer to the last value it was reset with or the value it was created with.