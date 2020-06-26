## `if` function
The `if` function takes a Boolean as the first argument, for the second argument you put the if true case lambda. After that you put the else if and else cases which are decided on if there was a condition first.
```
fn 'f [['i int uint float]] {
    if $(i = 0) { # the first case, the condition is always evaluated
        println "i = 0"
    } ${i = 1} { # the second case condition and lambda
        println "i = 1"
    } ${i = 2} { # the third case condition and lambda
        println "i = 2"
    } { # the else case lambda (not required)
        println "i is special and equals to" i
    }
}
f 2
f 0
f 6


Output:
i = 2
i = 0
i is special and equals to 6
```

## `while` function
The `while` function takes two arguments, the condition lambda and the true case lambda.
```
let 'i 0
while ${i < 10} {
    print i '
    set 'i $(i + 1)
}
println
println "Done" i


Output:
0 1 2 3 4 5 6 7 8 9 
Done 10
```