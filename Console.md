# Purpose
Console is used to access the command line.

# Supported Operations
 - [Console](#Console)
   - [write [Function]](#write)
   - [get [Function]](#get)
 - [print [Function]](#print)
 - [println [Function]](#println)
 - [readln [Function]](#readln)

<a name="Console" />
### Console
The base object for accessing console operations

<a name="write" />
#### write [Function]
Outputting text to the command line.
##### Example
```go
Console.write("This is a test");
```

<a name="get" />
#### get [Function]
Receiving input from the command line. Return type ```string```
##### Example
```go
Console.get("What is your name ?");
```

<a name="print" />
### print [Function]
Outputting text to the command line.
##### Example
```go
print("This is a test");
```

<a name="println" />
### println [Function]
Outputting text to the command line and appending a ```\n``` to the end of the string.
##### Example
```go
println("This is a test");
```

<a name="readln" />
### readln [Function]
Receiving input from the command line. Return type ```string```
##### Example
```go
readln(">> ");
```