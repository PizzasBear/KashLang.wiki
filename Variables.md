To define a variable use the `let` function. `let` takes two arguments, the first one is the string name of the variable (usually a mini string), and the second one is the value of the variable. To get the value of a variable you write its name. For example to create the variable `foo` with value `12` you write:
```
let 'foo 12
println foo


Output:
12
```

To change the value of a variable use the function `set`. It's very similar to `let` but the variable has to be defined before this function is called. For example, to change the value of `foo` to `"hello"` write:
```
let 'foo 12
println foo

set 'foo "hello"
println foo


Output:
12
hello
```