## Named Functions

### Javascript
`const hello = () => console.log("Hello World")`
### Elixir
```
defmodule HelloWorld do 
  def hello do
    IO.puts "Hello World"
  end
end
```
## Anonymous Functions

### Javascript
These are now called arrow Functions in Javascript. Example with Array.Map
```
let numbers = [1 , 2, 3]
let double = numbers.map( number => number * 2 )
console.log(double)
```
### Elixir
```
numbers = [1, 2, 3]
double = Enum.map( numbers , fn(number) -> number * 2 end )
IO.inspect double

## Another way to write Anonymous Functions
numbers = [1, 2, 3]
double = Enum.map( numbers , &(&1 * 2 ))
IO.inspect double
```

## Pattern Matching
Elixir has pretty powerful pattern matching and can be used in Function Signatures and Case Statements


