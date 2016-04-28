# Purpose
Clock is used to track the time it took to complete operations.

# Supported Operations
 - [Clock](#Clock)
   - [Start [Function]](#Start)
   - [Stop [Function]](#Stop)
   - [GetDuration [Function]](#getDuration)

<a name="Clock" />
### Console
The base object for tracking track the time it took to complete operations.

<a name="Start" />
#### Start [Function]
Starting the internal clock
##### Example
```go
Clock clock = new Clock();
clock.Start();
```

<a name="Stop" />
#### Stop [Function]
Stopping the internal clock
##### Example
```go
Clock clock = new Clock();
clock.Start();
clock.Stop();
```

<a name="getDuration" />
### getDuration [Function]
Get the duration of the time between the start and the stop. Return type is a double
##### Example
```go
Clock clock = new Clock();
clock.Start();
clock.Stop();
double duration = clock.GetDuration();
```