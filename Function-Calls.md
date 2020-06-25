The language is made almost entirely of function calls. The first value in a function call is the function itself, all of the arguments are separated by space. The newline, semicolon or a scope closing signifies the end of the function call.
```
println "Hello" "World!"
# ^     ^---    ^       ^-- end of function
# function |    second argument
#          first argument


Output:
Hello World!
```