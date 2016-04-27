# Supported Operations
 - [App](#App)
   - [platform [string]](#platform)
   - [quit [Function]](#appQuit)
 - [quit](#quit)

<a name="App" />
### fs
The base object for all current application related items.

<a name="platform" />
#### platform [string]
Returns the platform the code is being executed on.
##### Example
```go
string platform = App.platform;
```

<a name="appQuit" />
#### quit [Function] \(int exitNumber)
Terminates the program immediately. An optional exitNumber may be passed through.
##### Example
```go
App.quit();
```

<a name="quit" />
#### quit [Function] \(int exitNumber)
Terminates the program immediately. An optional exitNumber may be passed through.
##### Example
```go
quit();
```