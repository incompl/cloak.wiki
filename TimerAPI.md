## How to use

Timers are created on the server with `cloak.createTimer`. See [[ServerAPI]].

When you call `timer.sync(user)`, if the user's client has a timer event handler with the same name as the timer, that event handler is called. Timer event handlers are declared in the `timerEvents` section of the [[ClientConfiguration]]. The argument to the event handler is the milliseconds value of the timer. The `timer.sync` method attempts to compensate for network latency.

### timer.start()

Start the timer. Timers are initially stopped.