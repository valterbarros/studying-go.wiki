### Using interfaces on functions

```go
anima1 := dog{}
trigger(anima1) // Au!
anima2 := cat{}
trigger(anima2) // Meow!
```

### Type Assert   
> Interfaces are used to create generic code and overcome strictness go types system

> is possible to do this   
`any` is same as `interface{}`   
`any` is a very "dynamic type"

```go
var whatIsType2 any = func() {}
var a int = 1
fmt.Println(a)
// it is a type switch
switch whatIsType2.(type) {
case func():
	fmt.Println("is a function")
case int:
	fmt.Println("is an int")
case string:
	fmt.Println("is a string")
default:
	fmt.Println("is not a function")
}
```

It is possible to run type assertion like that...
```go
var newSt any = "Olá, Go!"
```

Or
```go
strVar, ok := newSt.(string)
fmt.Println("valor of check: ", strVar, ok)
fmt.Printf("type of strVar: %T\n", strVar+"123")
```

Peharps go supports any it is mandatory to run a type assert to use values like:
```go
var newSt2 any = "Olá, Go!"
```

it goes wrong because go wants you to **check if** newSt2 is string 😬

```go   
string(newSt2) 🫥   
```

The correct use
```go
strVarToPrint, ok := newSt2.(string)
if ok {
	fmt.Println(string(strVarToPrint) + " another string")
}
```

Dynamic method kind it

dynamic receives any type that implements the animal interface and call the talk method of that type
```go
var dynamic = func(el animal) {
	fmt.Println("dynamic: ", el.talk())
}
```

```go
dynamic(cat{}) // Meow!
dynamic(dog{}) // Au!
```

### Array with any

It is possible to have a array with multi types values 🫠
```go
arr1 := [...]any{1, float32(2), "string", true, false}
fmt.Println(arr1)
```
