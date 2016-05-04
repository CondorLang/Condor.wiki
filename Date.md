# Purpose
Date is use to get the current date as well as any date passed through.

# Supported Operations
 - [Date [Function]](#Date)
   - [getYear [Function]](#getYear)
   - [getMonth [Function]](#getMonth)
   - [getDay [Function]](#getDay)
   - [getHours [Function]](#getHours)
   - [getMinutes [Function]](#getMinutes)
   - [getSeconds [Function]](#getSeconds)

<a name="Date" />
### Date [Function]
The base Date object.
```go
Date date = new Date();
var date = new Date(epochTime);
```

<a name="getYear" />
#### getYear [Function]
Get the numeric year from the date object.
##### Example
```go
Date date = new Date();
int year = date.getYear();
```

<a name="getMonth" />
#### getMonth [Function]
Get the numeric month from the date object.
##### Example
```go
Date date = new Date();
int month = date.getMonth();
```

<a name="getDay" />
#### getDay [Function]
Get the numeric day from the date object.
##### Example
```go
Date date = new Date();
int day = date.getDay();
```

<a name="getHours" />
#### getHours [Function]
Get the numeric hour from the date object.
##### Example
```go
Date date = new Date();
int hour = date.getHours();
```

<a name="getMinutes" />
#### getMinutes [Function]
Get the numeric minutes from the date object.
##### Example
```go
Date date = new Date();
int minutes = date.getMinutes();
```

<a name="getSeconds" />
#### getSeconds [Function]
Get the numeric seconds from the date object.
##### Example
```go
Date date = new Date();
int seconds = date.getSeconds();
```