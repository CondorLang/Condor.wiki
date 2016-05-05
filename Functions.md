# Syntax
Functions are declared using the following syntax:

```go
func getName(int a, double b, string c, var d){

}
```

Functions may be overloaded:

```go
func getValue(int b){
   return b;
}

func getValue(double b){
   return b;
}
```

If the parameter uses the ```var``` type, then this will be the last overloaded function.

```go
func getValue(var b){
   return b;
}
```

# Nesting
Functions may be nested inside of functions. Where a body of code is, a function may be declared. For example:

```go
func test(){
   func test1(){
       func test2(){
           return 1;
       }
       return test2();
   }
   return test1();
}
```

# Default Arguments
Functions may have default arguments.
```go
func defaultArgs(int a = 10){
   println(a);
}
defaultArgs();
```