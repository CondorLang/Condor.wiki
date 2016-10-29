# Helpful Information
CondorLang uses the LazyParsing ([JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation)) method. A body scope "{}" won't be compiled and analyzed until it is used.

# Basic Syntax
```go
object Fruit{
	private string name;
	static string NAME = "Fruit";
	func Fruit(string name){
		this.name = name;
	}

	func getName(){
		return this.name;
	}
}

```

# Extending an Object
Extending an object is quite simple, prepend a ```$``` to the object name.
```go
object $Fruit{
   string property;
}
```