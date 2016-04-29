# Purpose
Clock is used to track the time it took to complete operations.

# Supported Operations
 - [Clock](#Clock)
   - [start [Function]](#Start)
   - [stop [Function]](#Stop)
   - [getDuration [Function]](#getDuration)

<a name="Clock" />
### Console
The base object for tracking track the time it took to complete operations.

<a name="Start" />
#### start [Function]
Starting the internal clock
##### Example
```go
Clock clock = new Clock();
clock.start();
```

<a name="Stop" />
#### stop [Function]
Stopping the internal clock
##### Example
```go
Clock clock = new Clock();
clock.start();
clock.stop();
```

<a name="getDuration" />
### getDuration [Function]
Get the duration of the time between the start and the stop. Return type is a double
##### Example
```go
Clock clock = new Clock();
clock.start();
clock.stop();
double duration = clock.getDuration();
```