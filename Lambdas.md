To create a lambda with no parameters use curly braces. The lambda will act like a scope, only it has to be
called like a function.
If you want to return early use the ret function.
```
let 'f {
    println "F was called"
    "F output"
}
println (f)
println '
println (f)


Output:
F was called
F output

F was called
F output
```

## Arguments
To customize a lambda you need to create it with either `lam` or `fn` functions. The `fn` function binds the
lambda to a local variable. `fn` and `lam` will require you to put a list with the arguments of the lambda.
A parameter has to be either a list with the name of the parameter and the acceptable types or just the name,
and all types will be allowed. You can put a special argument at the end called `etc`, which will allow you
to use a variable amount of arguments.
```
let 'f (lam ['a 'b] {
    let 'res (add a b)
    println res
    [a b]
})
println (f 1 2)
println (f 4.2 5.8)
println

fn 'multi_arg ['etc] { println etc }
multi_arg 1 2 "Hello"
multi_arg false
println

fn 'print_int_str [['s int str]] { println s }
print_int_str "Hello World!"
print_int_str 2
print_int_str true



Output:
3
[ 1, 2 ]
10.0
[ 4.2, 5.8 ]

[ 1, 2, Hello ]
[ false ]

Hello World!
2
Error: Runtime: Expected one of the types [Int, Str] but found Bool at 18:15.
```

## Return propagation
Lambdas can also propagate their return, that means if a `ret` call occurs within the lambda it will continue the call and pass
it to the lambda that called it. This is used implicitly in the if and if_else functions. To explicitly specify this property
in the lambda creation add as the last element of the list a boolean which specifies if this property will be enabled or not.
```
let 'ret_prop (lam ['a true] {
    ret a
})
let 'lam (lam ['a] {
    ret_prop a
    ret true
})

print (lam 2)
print (lam "Kash")


Output:
2
Kash
```
